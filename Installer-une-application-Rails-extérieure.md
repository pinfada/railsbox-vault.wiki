# Installer et mettre à jour une application Rails extérieure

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

L'application doit respecter Ruby 3.3.12 avec un `Gemfile.lock` résolu pour la plateforme `ruby`,
SQLite sous `/app/var/db`, ActiveStorage sous `/app/var/storage`, toute écriture durable sous
`/app/var` (ce qui est écrit ailleurs, y compris `tmp/`, vit en RAM pour la session et disparaît au
boot à froid, sans erreur : exigence de compatibilité du paquet, `SECURITY.md`), et au moins une
migration (le schéma du paquet est ce qui décidera d'une mise à jour).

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

Depuis le 19 septembre 2026, les issues de suite sont traitées par lot — voir
[Stratégie de traitement des issues](Stratégie-de-traitement-des-issues). **Lot A** (en cours) :
**#250** (critique, un premier démarrage dont un morceau échoue enferme le coffre, sans geste de
reprise), **#251** (le premier clic dans la coquille après l'affichage de l'application est parfois
perdu), #252, #197. **Lot D** (T3 de #236, après un défi d'architecture avec veille de l'état de
l'art) : **#247** (le disque système, environ 206 Mio, est retéléchargé à chaque démarrage — mise à
jour, reprise ou « Plus tard » compris ; un magasin d'artefacts OPFS adressé par empreinte est à
instruire), #238 (pic mémoire), #151. Le paquet n'est pas signé avant le jalon 6 (`SECURITY.md`).
