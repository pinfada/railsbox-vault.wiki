# État du projet

_Mis à jour le 15 décembre 2026, sur `main` `d02db97a`. La page précédente datait du 19 septembre. Les sources de vérité restent le [README](https://github.com/pinfada/railsbox-vault/blob/main/README.md), [`docs/roadmap.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/roadmap.md), l'[issue d'index #31](https://github.com/pinfada/railsbox-vault/issues/31) et, pour le parcours de bout en bout, l'[issue de suivi #347](https://github.com/pinfada/railsbox-vault/issues/347). Cette page les résume et ne les remplace pas._

## Utilisable ?

**Pas encore, et jamais sur des données réelles.** Le gate « données sensibles » est fermé. Ce qui a changé depuis septembre : le projet ne se mesure plus seulement en tranches de preuve, mais sur **un parcours de bout en bout**, chronométré, qu'une personne non technique doit pouvoir suivre sans commande.

Au 15 décembre, aucune distribution officielle signée n'est encore publiée. L'étiquette `v1.1.0` est posée et le workflow `Publication` est lancé dessus ; la signature attend l'approbation du mainteneur dans l'environnement protégé `distribution-signee`. Une étiquette `v0.1.0` existe aussi : elle ne correspond pas à la version de l'application de référence (`1.1.0`) et ne sert à aucune publication.

## Le parcours de bout en bout

Le scénario suivi par #347 : ouvrir un lien « Ouvrir dans un coffre », créer le coffre avec une phrase, voir l'application Rails répondre, y écrire, fermer l'onglet, rouvrir le lendemain et retrouver ses données. L'objectif est une première réponse de Rails en **moins de 60 secondes**.

| Étape | État | Ce qui manque |
| --- | --- | --- |
| 1. « Ouvrir dans un coffre » et vérification de la signature | vert sur une distribution d'essai | la première distribution officielle signée du dépôt principal |
| 2. Phrase et création du coffre | vert | — |
| 3. Téléchargement, installation, Rails utilisable | **partiel** | vert en réseau rapide, rouge en connexion domestique (voir les temps) |
| 4. Action Rails persistante, rappel du code de récupération | vert | — |
| 5. Fermeture directe de l'onglet, capture au repos | vert sous Chromium | Firefox et WebKit |
| 6. Réouverture avec données intactes | vert | un coffre qui porte des paramètres privés repart à froid |
| 7. Aucune requête hors de l'origine déclarée | vert | — |

### Temps mesurés

Relevé publié par le gestionnaire du projet sur [#347, le 15 décembre](https://github.com/pinfada/railsbox-vault/issues/347#issuecomment-7721506145), sur `main` `4a1aae3d`, contre la distribution d'essai (308,7 Mio à télécharger). Chaque chiffre est **la passe la plus lente**. Ces mesures viennent d'un bac à sable de développement et n'ont pas été rejouées par un tiers.

| Situation | Création → première réponse de Rails | Sous 60 s ? |
| --- | --- | --- |
| Réseau de centre de données, 5 passes | 48,0 s | oui |
| Processeur ralenti ×4, 2 passes | 47,2 s | oui |
| 50 Mbit/s, cache vide, 2 passes | 69,4 s | **non** |
| 10 Mbit/s, cache vide, 1 passe | 284,7 s | **non** |

Réouverture après fermeture directe de l'onglet : **6,8 s** au plus lent sur 5 passes, données vérifiées intactes.

Points de départ, pour mesurer le chemin : 129,8 s à la création et 102,1 s à la réouverture avant les travaux du 14 décembre ; environ deux minutes de boot à froid en septembre (82 à 126 s, [`docs/limites-de-cette-version.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/limites-de-cette-version.md)).

**La promesse ne tient donc pas encore sur une connexion ordinaire.** La cause est la taille du téléchargement. L'allègement de l'image (PR #428, −77,9 Mio sur le disque système et l'initrd) est sur `main` mais ne comptera qu'à la prochaine distribution publiée. À 10 Mbit/s, passer sous 60 s exigerait moins de 70 Mio au total.

### Ce qui a produit ces temps (14 et 15 décembre)

- **#424** — réparation des scénarios de bout en bout « Reprise MVP ».
- **#425** — préchargement et acquisition en parallèle des distributions signées.
- **#427** — capture d'un instantané privé au repos : c'est elle qui ramène la réouverture de 102 s à moins de 7 s.
- **#428** — image de référence allégée.
- **#429** — préchargement de l'instantané distribué et petits artefacts en parallèle.
- **#426** — volume OPFS **v5** à secteurs blancs authentifiés ([ADR 0064](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0064-disque-opfs-rapide.md), [`docs/format-de-volume-v5.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/format-de-volume-v5.md)), fusionné le 15 décembre avec l'accord du mainteneur. Le format v5 est **optionnel** : v4 reste le format par défaut, et les coffres v4 existants ne sont pas touchés.

## Gates

| Gate | État au 15 décembre | Remarque |
| --- | --- | --- |
| Données sensibles | **fermé** | Bloqué notamment par #347 : tant que la coquille n'est pas authentifiée par une signature, un hébergeur ou une CI compromis peut publier une coquille qui reçoit la phrase. |
| Persistance locale, résilience | prouvés | Inchangés depuis septembre (voir l'historique plus bas). |
| Reprise | ouvert | Reprise par instantané de l'ordre de la seconde ; depuis #427, une fermeture directe d'onglet rouvre aussi par instantané. |
| Portabilité | partiel | Sauvegarde et restauration sur une autre origine dans le parcours ; taille de la sauvegarde à réduire (#276). |
| Publication | **en cours** | Chaîne exercée sur un hébergeur réel (#124 clos le 6 décembre) ; distribution signée sans clé par Sigstore en cours de livraison (ADR 0059) ; première publication officielle en attente d'approbation. |
| Navigateurs | Chrome et Edge sur ordinateur | Firefox : l'application ne démarre pas. Safari : jamais mesuré sur un vrai Safari (#40). Mobiles : expérimental. |
| Interface | parcours livré | La séance où une personne extérieure suit le parcours sans aide n'a pas eu lieu (#195, toujours ouverte). |

## Ce qui a changé depuis le 19 septembre

**L'interface.** L'application occupe l'écran sous une barre de coffre (ADR 0043, 3 octobre). Depuis le 27 novembre, la scène est sombre, pétrole et laiton, et le thème clair est retiré (ADR 0051). La révocation d'urgence a un modèle d'état explicite (ADR 0049), sa confirmation liste ce qui sera conservé et retiré (ADR 0062), et l'on peut retirer les codes de récupération que l'on n'a plus sans détruire la passkey (ADR 0061, #218 et #245 clos le 4 décembre). Le code de récupération est rappelé après la première action dans l'application plutôt qu'exigé avant (#421).

**Le téléchargement et le hors connexion.** Un magasin d'artefacts range chaque morceau sous son empreinte dans le stockage local, par tranches de 8 Mio (ADR 0044) : le disque système n'est plus retéléchargé à chaque démarrage. Le dernier descripteur vérifié est scellé sous une clé du coffre (ADR 0046) et un Service Worker de la coquille sert une réserve hors connexion (ADR 0048) : une fois l'application installée, elle redémarre sans réseau. Les étapes 1 à 3 du parcours lancent le téléchargement en avance (ADR 0053).

**Les applications Rails extérieures.** Une application Rails non modifiée démarre dans un coffre : `secret_key_base` fourni par le coffre, assets compilés, base préparée avec ses graines (ADR 0055). PostgreSQL est pris en charge dans le guest avec une configuration durable (ADR 0056). Le coffre se comporte en hébergeur : une seule base, cache en mémoire, jobs en `:async`, courrier en fichier (ADR 0057). Voir [Installer une application Rails extérieure](Installer-une-application-Rails-extérieure).

**La sécurité de la distribution.** Le cadre de l'application ne peut rien envoyer hors de son origine (ADR 0052). La distribution est signée sans clé, par Sigstore, avec une identité d'éditeur épinglée et un plancher de version signé (ADR 0059, tranches 1 à 3 livrées les 4 et 7 décembre, tranche 4 en qualification). Les origines du cadre et de la CSP viennent de la publication (ADR 0063).

**Le premier démarrage.** Un instantané pré-démarré est distribué avec l'application pour éviter le boot à froid de la première ouverture (ADR 0058).

**L'outillage.** Les workflows d'image restent épinglés sur `ubuntu-24.04` à titre provisoire (ADR 0045, #301). Un rejet transitoire du stockage n'est plus pris pour une absence (ADR 0047).

L'index complet est dans [Décisions d'architecture](Décisions-d'architecture). Plusieurs de ces ADR portent encore le statut « proposé » dans le dépôt alors que leur code est fusionné : le statut écrit dans chaque ADR fait foi.

## Jalons

| Jalon | État |
| --- | --- |
| 0 — Fondation vérifiable | clos ; reste #40 (Safari réel) |
| 1 — Persistance locale | clos ; reste #67 (mesure mémoire) |
| 2 — Portabilité | clos |
| 3 — Résilience transactionnelle | clos |
| 4 — Volume chiffré | tranches livrées |
| 5 — Déverrouillage et origine de confiance | clos |
| 5b — Parcours et application extérieure | en cours (épiques #195 et #236 ouvertes) |
| S — Stabilité et outillage | en cours (intermittents de CI, image, WebKit) |
| 6 — Échanges chiffrés optionnels | non commencé (#26, #27, #28) |
| 7 — Applications tierces | en cours d'instruction (#272, #343, #360) |

## Ce qui n'est pas prouvé, et qui est dit comme tel

- **« Moins de 60 secondes » sur une connexion domestique** : mesuré en échec à 50 et à 10 Mbit/s sur la distribution d'essai. À remesurer sur la première distribution officielle.
- **Les temps ci-dessus** viennent d'un seul environnement de développement. Aucun portable modeste, aucun appareil occupé, aucun téléphone n'a été mesuré.
- **Le parcours n'a été suivi par aucune personne extérieure au projet** (#195).
- **La coquille n'est pas encore authentifiée en production** : tant que la distribution signée n'est pas publiée et vérifiée de bout en bout, la limite de #347 reste entière.
- **Firefox, Safari, mobiles** : voir le tableau des gates. La capture au repos de #427 n'est prouvée que sous Chromium.
- **La mémoire** : le pic du navigateur a dépassé 1,5 Gio au démarrage, au-delà de la cible de 1,2 Gio (#238).
- **Les applications tierces** : les écritures hors de SQLite, PostgreSQL et ActiveStorage ne sont pas couvertes (#210) ; Ruby 4.0 n'est pas pris en charge (#359) ; les assets qui exigent une chaîne npm ne sont pas couverts.
- **Les limites de sécurité structurelles** de septembre tiennent toujours : un retour arrière complet et cohérent du stockage local n'est pas détectable sans ancre extérieure ; révoquer un moyen ne rechiffre pas une copie déjà prise ; perdre tous les moyens d'ouverture rend le volume définitivement inaccessible. Détail dans [`SECURITY.md`](https://github.com/pinfada/railsbox-vault/blob/main/SECURITY.md).

## Travail ouvert

Relevé du 15 décembre, par thème. La liste complète est dans les [issues ouvertes](https://github.com/pinfada/railsbox-vault/issues).

- **Parcours et distribution** — #347 (signature de la coquille, critique, et suivi du parcours), #349 (instantané pré-démarré distribué), #366 (automatiser la fabrication d'une distribution), #369 (importer une application Git), #372 (secrets applicatifs générés dans le coffre), #195 (séance de relecture).
- **Applications tierces** — #272, #343 (PostgreSQL), #360 (Rails 8 multi-bases), #359 (Ruby 4.0), #361 (alléger le paquet), #210, #248.
- **Artefacts et mémoire** — #247, #238, #322, #67, #276 (taille de la sauvegarde).
- **Intermittents de CI** — #243, #165, #271, #284, #307, #320, #324, #327, #330, #340.
- **Image, v86, CI** — #232, #212, #301, #335, #336.
- **WebKit** — #217, #306, #309.
- **Mesures d'isolation** — #76, #126, #125, #176.
- **Restes de parcours** — #297, #337, #313.
- **Moyens du mainteneur** — #40 (un vrai Safari macOS).

Des lots de septembre, sont entièrement clos : A (parcours critiques), B (restes de parcours, première série), H (dette structurelle) et C (clés et emplacements). Voir [Stratégie de traitement des issues](Stratégie-de-traitement-des-issues).

---

# Historique — état au 19 septembre 2026

_Les sections ci-dessous sont le texte de septembre, conservé tel quel pour l'histoire des décisions. Elles décrivent l'état d'alors : les issues qu'elles disent « ouvertes » ou « en cours » ont pu être closes depuis._

## Coquille de produit (jalon 5, ADR 0028–0032)

Jusqu'au 7 septembre, la coquille de produit **n'existait pas** : `public/index.html` faisait quinze lignes, `public/main.mjs` vingt-huit, et le contrat s'appelait encore `railsbox-vault-browser-harness` (constat de l'ADR 0028). Trois tranches l'ont assemblée : la frontière (#161, ADR 0028 — un contrat de messages versionné, deux canaux disjoints, refus de s'exécuter encadrée), le déverrouillage (#162, ADR 0029 — les trois moyens depuis la coquille, le jeton de harnais retiré du chemin de produit, l'attente annoncée plutôt que subie), et le cycle de vie assemblé (#163, ADR 0030 — les huit étapes tenues par une garde d'ordre, la VM démarrée dans la coquille, la mort du Worker détectée). Le verrouillage (#169, ADR 0031) et les fins d'onglet (#170, ADR 0032) ferment le jalon : un coffre laissé ouvert se verrouille après dix minutes d'inactivité ou sur un geste, et ce que les moteurs livrent réellement à la fermeture d'un onglet (`pagehide`, bfcache, gel) est mesuré et pris en compte plutôt que supposé.

## Parcours utilisateur (épique #195, ADR 0037–0040)

Le 12 septembre, le mainteneur a demandé « un parcours que l'on pourrait confier à un utilisateur non technique ». La coquille portait tous les gestes, côte à côte, en HTML nu. Quatre tranches les ont rendus utilisables : **P1** (#192, ADR 0038) sert enfin la page Rails dans le cadre — un Service Worker de l'origine applicative relaie chaque requête par le port restreint (un seul type neuf), un troisième canal du Worker de confiance la porte jusqu'au pont série, la session Rails vit dans le Worker et jamais dans le navigateur ; **P2a** (#207, ADR 0039) branche sauvegarder, restaurer et révoquer dans la coquille, sous une seule identité de coffre ; **P2** (#193, ADR 0040) ordonne neuf étapes, chacune dit ce qui va se passer, ce qui est attendu et l'attente avant de la subir, et chaque refus a sa conduite en langage humain ; **P3** (#194) met le tout en forme (feuille locale, deux thèmes, focus visible, impression de la feuille de récupération), mesuré sur trois moteurs. La durabilité d'une écriture acquittée est tenue par le commit du guest depuis #209 (PR #211). **Le 19 septembre (#239, PR #244, amendement de l'ADR 0040)** distingue la visite (neuf étapes, une fois, vers l'avant) de l'accueil d'un coffre installé : tout déverrouillage mène à l'application (instantané si disponible, sinon « Démarrer »), les écrans 5 à 9 portent « Revenir à mon application », et après « Parcours terminé » l'accueil porte les gestes du quotidien. La preuve qu'une feuille a ouvert vit dans le coffre (secteur 1 du volume `coquille`, écrit par le Worker de confiance) plutôt que dans `parcours.json`, qui reste non probant (VULN-04). L'étape 9 (révocation d'urgence) est facultative : elle dit sa conséquence et offre « Révoquer maintenant » ou « Terminer sans révoquer », pour ne pas détruire la phrase quotidienne d'une personne qui termine simplement la visite.

## Application Rails extérieure (épique #236, ADR 0041–0042)

Demande du mainteneur le 17 septembre : « mettre en place les routines pour installer une application Rails extérieure », en anticipant les déphasages de version en production. Avant la tranche, l'application Rails était cuite dans l'image : code et données partageaient le même disque, si bien que remplacer l'application perdait les données. Un défi d'architecture a écarté l'intention initiale (paquet en ISO 9660 sur le lecteur `cdrom` de v86) : `isofs` n'est chargeable ni par le rootfs ni sans reconstruire l'initramfs, un `cdrom` v86 est un tampon synchrone recopié en entier à chaque instantané, et un support en lecture seule casse Bootsnap et les répertoires `tmp`/`log`. Décision retenue : le paquet est une image ext4 sans journal, partition 2 d'un `hda` composé avec le rootfs (partition 1) ; les données restent sur `hdb`, ext4 journalisé (options de #209 inchangées).

**T1** (PR #237, fusionnée le 18 septembre 2026, 19 h 46 UTC, `main` `c4efe5e`, [ADR 0041](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0041-le-paquet-applicatif-partition-2-d-un-hda-compose.md)) livre la fabrication (`npm run app:paquet -- --source <dossier> --id <id> --version <x.y.z>`, arbre filtré, bundle i386 compilé, cache Bootsnap, aucun secret admis), la séparation code/données, et le descripteur servi v2 qui désigne le paquet par son empreinte. `apps/reference` devient le premier paquet. Une revue de sécurité par exécution a trouvé 2 CRITICAL — des secrets d'une source tierce (`.git/`, `vendor/`, `log/`, clés Rails par environnement) échappaient au balayage tout en entrant dans l'image servie — corrigés avant fusion par une liste d'exclusion unique et des motifs de refus nommés plutôt qu'une liste fermée de trois chemins.

**T2** (PR #249, fusionnée le 19 septembre 2026, 19 h 00 UTC, `main` `730d09e`, [ADR 0042](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0042-le-dephasage-de-versions-le-schema-decide-avant-le-boot.md)) livre le déphasage de versions : le manifeste du volume de données porte `app.id`, `app.version` et le schéma ; la coquille décide AVANT tout boot, après le déverrouillage — application étrangère refusée, application non servie à cette adresse, retour arrière déclaré refusé (précédence SemVer), schéma antérieur refusé — et propose « Mettre à jour l'application » (sauvegarde proposée, migrations sous marqueur d'intention synchronisé, reprise seule après une coupure) ou « Plus tard » (rétention 1 du paquet précédent, de la même application). Les morceaux sont servis en gzip. Une première revue de sécurité (1 CRITICAL : la reprise après coupure acceptait une version inférieure au coffre, un retour arrière déguisé — et 2 HIGH) et une première recette QA (5 majeurs, dont un écran qui affirmait une chose fausse après une coupure) ont conclu non fusionnable ; corrigées, une contre-recette (2 réserves, corrigées) puis un contrôle ciblé — coupure provoquée en pleine migration Rails — ont conclu fusionnable : reprise aboutie, aucune donnée perdue.

Reste ouvert, par lot (voir [Stratégie de traitement des issues](Stratégie-de-traitement-des-issues)) :
lot A, en cours — **#250** (critique, antérieur à T2 : un premier démarrage dont un morceau échoue
enferme le coffre sous « Aucune application n'est livrée », sans geste de reprise), **#251** (le
premier clic dans la coquille après l'affichage de l'application est parfois perdu), #252, #197 ;
lot D, T3 de #236 — **#247** (le disque système, environ 206 Mio, est retéléchargé à chaque
démarrage — magasin d'artefacts OPFS à instruire par un nouveau défi d'architecture, avec veille de
l'état de l'art), #238 (pic mémoire au-dessus de la cible de 1,2 Gio), #151 ; lot E — #243 (E2E de
mise à jour rouge sur poste lent) ; lot B — #246 ; lot C — #245 ; lot J, après le jalon 6 — #248
(transfert différentiel). #241 (la graine de données, presque nulle, téléchargée en entier) est
close le 19 septembre par la PR #249.

## Instantané de reprise (ADR 0024, révisé par l'ADR 0031)

Un volume fermé proprement laisse un voisin `<volume>.instantane` : l'état v86 (RAM invitée et delta du rootfs) chiffré sous la clé de volume, avec sa liaison — identifiant, format, séquence, génération, empreintes de région et d'image — en données associées. À l'ouverture suivante, l'instantané n'est utilisé que s'il décrit exactement le volume présent ; sinon il est écarté **et retiré**, avec un motif typé. Il n'est jamais une source de vérité : le volume et son journal le restent. **Depuis le 8 septembre, le verrouillage ne retire plus l'instantané** (ADR 0031, révision datée de l'ADR 0024 décision 8) : verrouiller EST la fermeture propre — arrêt de la VM, capture de l'instantané, `close()`, puis `terminate()` — suivie d'un rechargement de la coquille ; un nouveau geste rouvre par cet instantané plutôt que par un boot à froid. Le workflow manuel `Mesure de la reprise` rejoue le protocole de l'ADR 0005 sur l'exécutant GitHub.

## Dossier de revue du format v3 (#20, moitié 1)

[`docs/format-de-volume-v3.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/format-de-volume-v3.md) décrit le format champ par champ, avec ses codes de refus et une section « ce que le format ne protège pas » de même rang que le reste. Les vecteurs de disposition sont figés par le chemin de production ([`tests/vectors/disposition-v3.json`](https://github.com/pinfada/railsbox-vault/blob/main/tests/vectors/disposition-v3.json)) et vérifiés par un outil indépendant qui ne dépend que de `node:crypto` (`node tools/verifier-vecteurs.mjs`). Les constats reçus vivent dans [`docs/revue-externe/registre.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/revue-externe/registre.md), chacun avec sa sévérité, sa disposition (`corrigé`, `accepté`, `réfuté`) et sa preuve — le numéro de la PR qui corrige, jamais une empreinte seule. Tous les constats de la pré-revue **interne** (traitée comme externe) sont disposés (#139–#141, #145 fermés). La revue **externe** reçue le 10 septembre y est inscrite : six constats, tous disposés, dont #181 et #182 corrigés ; le mainteneur l'a reconnue tierce le 12 septembre (#20 clos), sans la présenter comme un audit humain indépendant.

## Chaîne de publication durcie (ADR 0017, 0022, 0023, 0030)

La publication des deux origines sur un hébergeur capable d'en-têtes a été livrée par #45 (ADR 0017), puis durcie par #103 (ADR 0023 — politique de cache par nature d'artefact), #104 (ADR 0022 — `Referrer-Policy` et `Permissions-Policy` servis, HSTS confié à l'exploitant), #105 (actions GitHub épinglées par SHA), #106 et #128 (robustesse et bornes de `tools/publier.mjs`). #123 adresse les artefacts v86 par leur empreinte, servis `immutable` un an. Depuis le 7 septembre, `Cross-Origin-Opener-Policy` est servi sur la coquille seule et attesté par une épreuve (ADR 0030, décision 4), refermant une recommandation différée deux fois depuis l'ADR 0010 ; un Service Worker qui injecterait COOP est explicitement jugé inadmissible dans la frontière.

