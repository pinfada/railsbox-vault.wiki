# Installer et mettre à jour une application Rails extérieure

_Mis à jour le 15 décembre 2026._

Depuis #236 (T1 : PR #237, 18 septembre 2026, ADR 0041 ; T2 : PR #249, 19 septembre 2026, ADR 0042),
une application Rails s'installe dans un coffre depuis un dossier **extérieur au dépôt**, sous la
forme d'un **paquet** : une image immuable du code (montée en lecture-écriture éphémère sur `/app`)
et une **graine** de données (versée dans le volume du coffre au premier démarrage, montée sur
`/app/var`). Le code et les données sont séparés — remplacer l'un ne touche jamais l'autre — et un
coffre garde ses données d'une version de l'application à l'autre, y compris quand la version servie
avance sans que le coffre ait encore été mis à jour. Référence complète :
[`docs/development.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/development.md#fabriquer-un-paquet-applicatif).

## Fabriquer un paquet

```sh
npm run app:paquet                                   # apps/reference, le premier paquet
npm run app:paquet -- --source ../mon-application    # un dossier HORS du dépôt
npm run app:paquet -- --source ../mon-app --id mon-app --version 1.2.0
npm run app:paquet -- --taille-donnees=1024           # taille du disque de données, en Mio
```

Un dossier extérieur n'est **jamais copié dans l'arbre du dépôt** : il entre par un contexte de
construction nommé BuildKit, filtré (historique, dépendances, journaux jamais retenus). La
fabrication **refuse** tout fichier qui ressemble à un secret Rails — clé maîtresse, identifiants
chiffrés, clés et identifiants par environnement, fichiers `.env*`, certificats, clés SSH privées —
avant le premier `docker build`.

L'identité du paquet vient des options `--id` et `--version`, sinon d'un fichier `vault-app.json` à la racine de l'application.

### Ce que l'application doit respecter (état au 15 décembre 2026)

Depuis novembre, l'exigence du mainteneur est que **le coffre s'adapte à l'application, pas l'inverse** (#272). Une application Rails non modifiée démarre dans un coffre (ADR 0055) ; ce qui reste exigé :

- **Ruby 3.3.12.** Si le `Gemfile` porte une directive `ruby`, elle doit accepter cette version (`ruby "~> 3.3"` passe, `ruby "3.3.10"` est refusé). Un `Gemfile.lock` limité à `x86_64-linux` est complété à la construction. Ruby 4.0 n'est pas pris en charge (#359).
- **SQLite ou PostgreSQL**, selon l'adaptateur de la section `production` de `config/database.yml`. Pour PostgreSQL, la fabrication prépare un cluster PostgreSQL 15 dans la graine et le guest fournit `DATABASE_URL` : l'application n'a rien à changer (ADR 0056). MySQL et un mélange de moteurs sont refusés en clair.
- **Une seule base : le coffre est l'hébergeur** (ADR 0057). Les bases `cache`, `queue` et `cable` de Rails 8 sont retirées ; le cache passe en mémoire, les jobs en `:async`, le courrier en fichier, un stockage distant en `Disk`. Une base secondaire qui porte de vraies données est refusée.
- **Toute écriture durable sous `/app/var`.** Ce qui est écrit ailleurs vit en RAM pour la session et disparaît au boot à froid, sans erreur.
- **Aucun secret**, ni dans les noms de fichiers (clé maîtresse, `.env*`, certificats, clés SSH), ni dans le contenu (jetons reconnaissables, mots de passe en clair sous `config/` et dans les graines). Un `credentials.yml.enc` sans sa clé est exclu du paquet. Le `secret_key_base` est fourni par le coffre.
- **Aucun lien symbolique**, **au moins une migration**, et **une taille de données fixe** (512 Mio par défaut).

Un refus rapporte tout ce qui bloque d'un coup, avec pour chaque point ce qui bloque, pourquoi, et quoi changer. Le détail est dans [`docs/development.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/development.md#fabriquer-un-paquet-applicatif).

Non couvert à ce jour : les assets qui exigent une chaîne npm (esbuild, Bun), et les écritures durables hors de SQLite, PostgreSQL et ActiveStorage (#210).

## Distribuer une application, signée, depuis son dépôt

Depuis décembre, un éditeur peut publier son application sans passer par ce dépôt (ADR 0059) :

1. Dans le dépôt **public** de l'application, un workflow `.github/workflows/ouvrir-dans-un-coffre.yml` appelle le workflow réutilisable `distribuer-application.yml` de RailsBox Vault, épinglé par SHA.
2. Pousser une étiquette `vX.Y.Z` fabrique le paquet et son instantané, **signe le descripteur par Sigstore** sans aucune clé à garder, vérifie la signature, puis déploie sur GitHub Pages.
3. Le résumé du workflow affiche le lien à partager : `#ouvrir=github.com/<owner>/<repo>`, à ouvrir sur une coquille. La casse de `owner/repo` doit être exacte.

La coquille vérifie le dépôt, le workflow et l'étiquette avant d'accepter la distribution. L'épinglage de l'éditeur à la création du coffre et son affichage sont en qualification (tranche 4 de l'ADR 0059). Marche à suivre complète : [`docs/development.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/development.md#construire-et-publier-une-distribution-en-ci) et la [politique de publication](https://github.com/pinfada/railsbox-vault/blob/main/docs/release-policy.md).

## Un paquet COURANT, et au plus un PRÉCÉDENT

`paquet.json` est le paquet servi ; `paquet-precedent.json`, facultatif, est une version antérieure
de la MÊME application — celle que « Plus tard » ouvre (rétention 1, ADR 0042). Trois gestes, sans
aucune construction :

**Servir une version seule** (une première version, ou une application extérieure) :

```sh
npm run app:paquet -- --retirer-precedent     # s'il y a un précédent : son contrat et ses images
npm run app:paquet -- --source ../mon-app --id mon-app --version 1.0.0
npm run image:manifest                        # le descripteur sert mon-app 1.0.0, seule
```

**Publier une nouvelle version en gardant la précédente** :

```sh
npm run app:paquet -- --courant-devient-precedent   # le paquet servi devient le précédent
npm run app:paquet -- --source ../mon-app --id mon-app --version 1.1.0
npm run image:manifest                              # le descripteur sert 1.1.0 ET 1.0.0
```

**Retirer le précédent** (servir la version courante seule) :

```sh
npm run app:paquet -- --retirer-precedent
npm run image:manifest
```

Pour revenir à l'application de référence : `npm run image:build`, ou `npm run app:paquet` sans
`--source` puis `npm run image:manifest`.

`image:manifest` **écarte**, en le disant, un précédent d'une autre application ou qui n'est pas
strictement antérieur : le descripteur sert alors le courant seul.

## Publier une mise à jour

1. **augmenter la version** (SemVer 2.0.0) — une version égale ou inférieure à celle d'un coffre y
   est refusée, même à schéma égal (retour arrière) ;
2. **ajouter les migrations** dans `db/migrate/` : le guest les joue au premier démarrage qui suit le
   geste « Mettre à jour l'application », après avoir écrit l'intention `/app/var/.vault-migration` ;
   une coupure entre deux migrations se REPREND, jamais avec l'ancien code ;
3. **garder le paquet servi comme précédent, puis fabriquer le courant** (geste 2 ci-dessus).

Une migration doit être réversible par la SAUVEGARDE (pas par Rails), tenir dans une transaction
SQLite, et ne rien écrire hors de `/app/var`.

## Ce que la personne voit

À l'accueil d'un coffre déjà installé, si une version plus récente est servie :

> « Une nouvelle version de l'application est disponible : *(version)*. Votre coffre utilise la
> version *(version du coffre)*. […] Rien ne se fait sans vous : avant de mettre à jour, faites une
> sauvegarde — si quelque chose se passait mal, elle rouvrira votre coffre tel qu'il est
> aujourd'hui. »

Deux gestes : **« Mettre à jour l'application »** (migration au démarrage si le schéma l'exige) et
**« Plus tard »** (« garde votre version actuelle : « Démarrer l'application » l'ouvre […], et la
mise à jour vous sera proposée à la prochaine ouverture »). Pendant la mise à jour, la progression
nomme l'étape en cours (téléchargement, démarrage, « mise à jour de vos données — surtout, ne fermez
pas l'onglet »). Une fois faite : « L'application est à jour : version *(version)*. Elle s'affiche
ci-dessous. », et la version de l'application reste affichée en permanence, en une ligne discrète.

**Si une mise à jour a été commencée et n'a pas pu se terminer** (coupure), l'accueil ne propose plus
« Plus tard » ni « Démarrer » : « Une mise à jour de votre application a été commencée et n'est pas
terminée. Vos données sont intactes. Pour retrouver votre application, reprenez la mise à jour. »,
avec le bouton **« Reprendre la mise à jour »**. Une sauvegarde reste possible avant de reprendre.

## Les refus, et leurs mots

Avant tout boot, après le déverrouillage, la coquille compare ce que le coffre a constaté à ce que
l'adresse sert :

- **une autre application** : « Ce coffre contient les données d'une autre application que celle
  que cette adresse propose. Rien n'a été démarré ni modifié : vos données sont intactes dans ce
  navigateur. Rouvrez ce coffre depuis l'adresse qui sert son application. »
- **application non servie à cette adresse** (ou plus sa version) : « Vos données sont intactes dans
  ce navigateur, mais cette adresse ne sert pas l'application dont elles ont besoin, ou plus sa
  version. Rouvrez ce coffre depuis une adresse qui la sert, ou, si « Mettre à jour l'application »
  vous est proposé, mettez à jour. »
- **retour arrière** (l'adresse sert une version antérieure à celle du coffre) : « Vos données
  viennent d'une version plus récente de l'application que celle que cette adresse sert. Rien n'a
  été démarré ni modifié. Rouvrez ce coffre plus tard, ou depuis une adresse qui sert la version
  récente. »
- **schéma du coffre inconnu** : « Ce coffre a été créé par une version de l'application que cette
  adresse ne sert plus, et l'état exact de ses données ne peut pas être vérifié ici. […] Rouvrez-le
  depuis une adresse qui sert cette version. »

Chaque refus rappelle qu'une sauvegarde reste possible « sans démarrer l'application », et qu'aucun
octet du volume n'est écrit avant que la décision ne soit prise.

## Ce qui reste ouvert

Relevé du 15 décembre 2026 :

- **#347** — tant que la première distribution signée n'est pas publiée et vérifiée de bout en bout, une application servie reste crue sur la parole de son hébergeur.
- **#366** et **#369** — automatiser la fabrication d'une distribution et importer une application directement depuis Git.
- **#372** — générer et conserver dans le coffre les secrets dont l'application a besoin (ADR 0060, proposé).
- **#359** — Ruby 4.0. **#360** — Rails 8 multi-bases. **#343** — suite de PostgreSQL. **#210** — durabilité hors SQLite et ActiveStorage.
- **#361** — alléger le paquet de ce que le guest n'exécute jamais. **#238** — pic de mémoire au démarrage. **#248** — transfert différentiel des mises à jour.

Les points ouverts en septembre sont réglés : #250, #251, #252 et #197 sont closes, et le disque système n'est plus retéléchargé à chaque démarrage depuis le magasin d'artefacts (ADR 0044).
