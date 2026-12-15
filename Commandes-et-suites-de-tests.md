# Commandes et suites de tests

_Détails, préconditions et niveaux de preuve dans [`docs/testing.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/testing.md) et [`docs/development.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/development.md). Node ≥ 22.13._

> **Mise à jour du 15 décembre 2026.** Les tables ci-dessous datent de septembre : les commandes existent toujours, mais leurs durées et leurs compteurs (nombre de tests, mutants tués) n'ont pas été relevés à nouveau. La liste qui fait foi est celle des `scripts` de [`package.json`](https://github.com/pinfada/railsbox-vault/blob/main/package.json). Ce qui a été ajouté depuis est listé ici.

## Ajouts depuis septembre

| Commande | Ce qu'elle fait |
| --- | --- |
| `npm run check` | désormais la somme de trois étapes : `check:statique`, `check:navigateur`, `check:parcours` |
| `npm run check:statique` | lint, format et tests unitaires |
| `npm run check:navigateur` | les tests Playwright de `tests/browser/` |
| `npm run check:parcours` | apparence, compatibilité, fins d'onglet, puis la chaîne de publication (`publier:check`) |
| `npm run check:mutations` | rejoue toutes les campagnes de mutation (`tools/rejouer-les-campagnes.mjs`) ; la CI les répartit en lots |
| `npm run test:apparence` | les épreuves d'apparence du parcours (accessibilité, captures, thèmes) |
| `npm run test:browser:moteurs` | la suite navigateur moteur par moteur (`tools/run-moteurs.mjs`) |
| `npm run test:cycle` | les projets Playwright `cycle-de-vie-*` seuls, sur trois moteurs |
| `npm run test:reserve` | les projets Playwright `reserve-*` seuls (réserve hors connexion, ADR 0048), sur trois moteurs |
| `npm run test:service-applicatif` | les projets Playwright `service-applicatif-*` seuls, sur trois moteurs |
| `npm run test:course-onglets` | les courses entre onglets (#311), avec un serveur de test instrumenté lancé par cette seule configuration |

Campagnes de mutation ajoutées depuis septembre, une par garde nouvelle : déphasage de versions, distribution signée, enveloppe v2, environnement d'hébergeur, hiérarchie de clés, hors-ligne, instantané distribué, magasin d'artefacts, outillage de CI, paquet applicatif, paramètres applicatifs, persistance, PostgreSQL, réserve, et le modèle d'état de la révocation (`tools/muter-gardes-*.mjs`, `tools/mutants-de-la-revocation.mjs`).

### Workflows GitHub Actions

| Workflow | Rôle | Déclenchement |
| --- | --- | --- |
| `Vérifications` (`ci.yml`) | le contrôle requis de `main` : produit, couverture, mutations | chaque PR et chaque poussée sur `main` |
| `Intégration VM` (`vm.yml`) | barrière de durabilité, boot du runtime, matrice de résilience | PR qui touche la VM, chaque nuit, manuel |
| `Reprise MVP` (`reprise.yml`) | les scénarios de bout en bout sur la vraie application Rails | chaque nuit, PR prête à relire ou étiquetée qui touche la VM ou la coquille, manuel |
| `Image de référence` (`image-reference.yml`) | construction et boot de l'image Linux/Rails | PR ou poussée sur `main` qui touche l'image ou l'application, manuel |
| `Chaîne d'approvisionnement` (`security.yml`) | audits npm et Bundler | planifié, manuel |
| `Mesure de la reprise` (`mesure-reprise.yml`) | le protocole de mesure de l'ADR 0005 | manuel |
| `Distribuer une application` (`distribuer-application.yml`) | workflow **réutilisable** : fabrique la distribution d'une application Rails depuis un autre dépôt | appelé par un autre workflow, manuel |
| `Essai de distribution` (`essai-distribution.yml`) | fabrique la démonstration à chaque poussée sur `essai-distribution/**` | poussée sur ces branches, étiquette `v*.*.*`, manuel |
| `Ouvrir dans un coffre` (`ouvrir-dans-un-coffre.yml`) | chez un éditeur : fabrique, **signe par Sigstore** et déploie sur GitHub Pages | étiquette `vX.Y.Z` |
| `Publication` (`publication.yml`) | publie les deux origines et, sur demande, la distribution signée de référence | **manuel seulement**, sur l'étiquette égale à la version de l'application |

Deux points à connaître avant une publication, tous deux dans la [politique de publication](https://github.com/pinfada/railsbox-vault/blob/main/docs/release-policy.md) : pousser une étiquette ne déclenche pas `Publication`, il faut le lancer à la main ; et l'étiquette doit être exactement `v` suivi de la version déclarée par l'application de référence, sinon la publication est refusée. La signature attend ensuite l'approbation du mainteneur dans l'environnement protégé `distribution-signee`.

## Au quotidien

| Commande | Ce qu'elle fait | Durée indicative |
| --- | --- | --- |
| `npm ci` | installe les dépendances ; `npx playwright install` pour les moteurs | — |
| `npm start` | sert la coquille et l'origine applicative avec leurs en-têtes (CSP stricte) | — |
| `npm run check` | **le contrôle obligatoire de `main`** : lint, format, unitaires, navigateur (3 moteurs), compatibilité, frontière de la coquille et chaîne de publication (`publier:check`) — c'est le job CI « Vérifications du produit » ; depuis la PR #224 (17 septembre), le contrôle requis « Qualité et tests » est un job **final** qui exige aussi le succès de la couverture unitaire (Node 22 et 24) et des audits npm et Bundler, et refuse un résultat sauté ou annulé — constaté sur les deux chemins le 17 septembre (PR #224 verte ; PR jetable #229 : couverture rouge ⇒ contrôle requis rouge, PR #230) | ≈ 5 min 30 s hors installation en local (campagnes de mutation ≈ 50 s, frontière de la coquille trois moteurs ≈ 2 min 30 s, fins d'onglet ≈ 55 s) ; **≈ 20–21 min en CI** (dernier relevé 20 min 42 s avant l'ajout des fins d'onglet, + ≈ 55 s), plafond porté à **28 min** le 9 septembre (#170) |
| `npm run test:unit` | tests Node sur les modules purs (`tests/unit/`) | ≈ 50 s (1 935 tests le 17 septembre) |
| `npm run test:coverage` | la même suite avec la couverture native de Node sur les modules `src/` **chargés** ; planchers 90 % lignes, 85 % branches, 85 % fonctions (PR #224) — `public/`, Rails et les suites navigateur ne sont pas mesurés | ≈ 1 min (1 min 14 s sur Node 22, 1 min 23 s sur Node 24 en CI) |
| `npm run security:audit:npm` | avis de sécurité du verrou npm, toutes catégories ; échec à partir de la sévérité élevée, sans échappatoire (PR #224) | secondes |
| `npm run security:sbom:npm` | inventaire CycloneDX du verrou npm sous `reports/supply-chain/`, confronté au verrou (79 composants au relevé) ; UUID et date varient à chaque génération (PR #224) | secondes |
| `npm run test:browser` | tests Playwright de frontière et d'intégration navigateur (`tests/browser/`), spike ET coquille de produit | ≈ 2 min |
| `npm run test:compat` | sonde de capacités sur Chromium, Firefox, WebKit | ≈ 20 s après installation |
| `npm run test:spike:origin` | les deux suites de frontière d'origine seules | ≈ 1 min |
| `npm run test:spike:apps` | la frontière entre deux applications (#46, ADR 0018), trois moteurs, seule | ≈ 35 s |
| `npm run test:coquille` | frontière de la coquille de **produit** (#161, ADR 0028), application malveillante, trois moteurs, seule | ≈ 2 min 30 s |
| `npm run test:coquille:deverrouillage` | le chemin de produit du déverrouillage (#162, ADR 0029) : les trois moyens, l'ancre saisie, le jeton de harnais inerte, trois moteurs | ≈ 1 min 15 s |
| `npm run test:deverrouillage` | la frontière du déverrouillage seule (bancs), sur les trois moteurs (ADR 0021, #22) ; `VAULT_MESURER_DERIVATION=20` y ajoute la mesure du coût, hors `check` | — |
| `npm run test:fins-d-onglet` | ce que les moteurs livrent aux fins d'onglet (#170, ADR 0032), 3 moteurs + un projet fenêtré Chromium pour le bfcache | ≈ 55 s |

## Suites longues (jobs CI périodiques ou déclenchés par PR, non bloquants)

| Commande | Ce qu'elle prouve | Préconditions | Durée |
| --- | --- | --- | --- |
| `npm run test:vm` | barrière de durabilité v86 → OPFS, boot du runtime sur 3 moteurs, **matrice de résilience** (injecteur d'arrêts + oracle, Chromium, trois graines), **fraîcheur du volume** (#19 : coupure pendant l'empreinte, coupure entre racine et témoin) et son coût à 512 Mio sur OPFS réel, **instantané de reprise** (#65 : capture, reprise qui écrit, boot à froid qui retrouve les deux marques) | `npm run vm:fetch` | ≈ 18 min (job « Intégration VM », budget 45 min) |
| `npm run test:e2e` | les scénarios de bout en bout sur l'image de référence Rails : reprise à froid hors ligne, export vérifiable, restauration inter-origine, migration, enveloppe ouverte par KEK avec rotation puis boot à froid (#21), reprise par instantané (#65) — job « Reprise MVP » | image de référence (`npm run image:build`, Docker) + artefacts v86 ; profil persistant (ADR 0012) | ≈ 36 min en CI |
| workflow `Mesure de la reprise` (manuel) | le protocole de l'ADR 0005 sur l'exécutant GitHub (4 vCPU / 16 Go) : échauffement puis dix essais, reprise et boot à froid, invariant vérifié — c'est ce relevé qui a ouvert le gate « reprise » | déclenchement à la main sur `main` | ≈ 40 min |
| `npm run test:viabilite` | recette de produit sur **Chrome installé** (`channel: chrome`) : le parcours utilisateur et la portabilité de la coquille, profil OPFS persistant de l'E2E, dépendance absente = échec (`VAULT_E2E_EXIGER=1`) — PR #225, [`docs/viabilite.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/viabilite.md) | idem | ≈ 3 min pour le parcours (185 s, mesure locale du 17 septembre, pas un p95) |
| `npm run test:rythme` | non-régression du rythme de l'émulateur (5 boots entrelacés natif / boucle Vault) | idem | ≈ 18 min |
| `npm run test:csp` | coût des configurations de CSP sur la boucle de v86 (mesure, pas de politique servie) | artefacts v86 | ≈ 2 min (Chromium) |
| `npm run test:isolation` | coût de l'isolation multi-origine (spike #41) | artefacts v86 | ≈ 8 min / moteur |
| `npm run test:vm:reference` | boot à froid réel de l'image de référence (job « Image de référence ») | image + Docker | ≈ 10 min |

Le job « Reprise MVP » (`.github/workflows/reprise.yml`, non bloquant, timeout 120 min) exécute `test:e2e` et y ajoute les scénarios les plus récents : `archive-recuperation-inter-origine.spec.mjs` (export → restauration → ouverture par le code de récupération → lecture du clair, #149), `enveloppe-rotation-boot-froid.spec.mjs` (Rails ouvert par KEK, rotation, boot à froid, #21), `instantane-reprise.spec.mjs` (reprise par instantané qui écrit puis boot à froid qui retrouve les deux marques, #65) et `reprise-coquille-boot-froid.spec.mjs` (le premier scénario qui part de la coquille réelle : déverrouillage, boot Rails dans le Worker de confiance, verrouillage, réouverture par instantané — 3,1 min mesurées en local après #169, ADR 0031). **Durée réelle mesurée** : run CI `34050810833` du 6 septembre 2026, **56 min** (`docs/quality-attributes.md`).

## Chaîne de publication (#45, ADR 0017 — livrée le 28 août)

| Commande | Ce qu'elle fait |
| --- | --- |
| `npm run publier` | construit les deux arborescences (coquille et application) depuis un commit |
| `npm run publier:verifier` | recalcule les empreintes d'une arborescence publiée et les compare |
| `npm run publier:temoin` | relève la politique d'en-têtes **réellement reçue** sur les deux origines et les trois natures d'artefact (ADR 0023), par un `fetch` émis depuis la page |
| `npm run publier:sonde:meta` | mesure ce qu'une CSP par `<meta http-equiv>` applique |
| `npm run publier:sonde:hebergement` | sonde les en-têtes servis et la Public Suffix List (réseau) ; `--hors-ligne` rejoue le dernier relevé |
| `npm run publier:check` | **la preuve haute de la chaîne** : construit dans `artifacts/publication-check`, vérifie les deux origines, puis joue le témoin d'en-têtes — rattaché à `npm run check` (≈ 4 s) |

## Artefacts et outillage

| Commande | Rôle |
| --- | --- |
| `npm run vm:fetch` / `npm run vm:check` | récupère et vérifie les artefacts v86 épinglés : empreintes **et** garde de mémoire WebAssembly (ADR 0010, #75) ; `vm:check` échoue si un artefact manque ou ne correspond plus au manifeste (ADR 0023) |
| `npm run image:build` / `image:manifest` | construit l'image Linux/Rails de référence (Docker) et son manifeste d'empreintes |
| `npm run isolation:inventaire` | inventaire de ce qui dépend de `SharedArrayBuffer` / `crossOriginIsolated` |
| `npm run app:test` | tests de l'application Rails de référence |
| `node tools/verifier-vecteurs.mjs` | **vérificateur indépendant** du dossier de revue du format v3 (#20) : réimplémente les encodages depuis la spécification avec `node:crypto` seul et rejoue les vecteurs de `tests/vectors/` en une commande, sans le produit ; vert = la spécification et les octets figés concordent (100 vérifications) |
| `node tools/figer-vecteurs-disposition.mjs` | régénère `tests/vectors/disposition-v3.json` par le chemin de production — jamais à la main ; un vecteur qui bouge est un changement de format |
| `node tools/mesurer-memoire.mjs` | banc de l'empreinte mémoire **réelle** des processus navigateur pendant la reprise (#67) : la mémoire résidente de tous les processus, échantillonnée pendant que le guest boote ; mesurable sous Chromium seulement (CDP), hors `npm run check` — la mesure reste à publier dans `docs/quality-attributes.md` |

### Campagnes de mutation (chaque garde neuve réellement retirée du texte source, épreuve rejouée)

| Outil | Portée | Relevé |
| --- | --- | --- |
| `node tools/muter-gardes-coquille.mjs` | `src/coquille/` (#161, ADR 0028) | 37/37 tuées |
| `node tools/muter-gardes-cycle-de-vie.mjs` | le cycle de vie assemblé (#163, ADR 0030) | 27/27 tuées |
| `node tools/muter-gardes-fins-d-onglet.mjs` | les fins d'onglet (#170, ADR 0032) | 18/18 tuées |
| `node tools/muter-gardes-verrouillage.mjs` | verrouillage et délai d'inactivité (#169, ADR 0031) | 28/28 tuées |
| `node tools/muter-gardes-recuperation.mjs` | le code de récupération (#147, ADR 0025) | 16/16 tuées |
| `node tools/muter-gardes-revocation-urgence.mjs` | `revoquerToutSauf` et la page libre (#148, ADR 0026) | 8/8 tuées |
| `node tools/muter-gardes-archive-recuperation.mjs` | l'enveloppe de récupération dans l'archive (#149, ADR 0027) | 15/15 tuées |
| `node tools/muter-gardes-instantane.mjs` | l'instantané de reprise (#65, ADR 0024) | 13/13 tuées |

Toutes rattachées à `npm run check`. Le moteur de mutation (`tools/moteur-de-mutation.mjs`) est partagé entre les campagnes ; il vérifie trois choses avant de déclarer un mutant tué : l'épreuve passait-elle avant la mutation, l'enfant a-t-il rendu un verdict, et le fichier muté reste-t-il lisible (`node --check`) — un enfant qui épuise son tas ou ne se relit plus est **non concluant**, jamais compté tué.

## Ce que « vert » veut dire ici

- Une suite qui **ne peut pas rougir** est refusée en revue. Un test d'un scénario de résilience qui « attend » un état non atomique est vert parce qu'il rejoue et publie ce mélange, et il rougira quand #16 fermera la garantie.
- Les mesures sont publiées avec leur bruit (étendue intra-série) ; un écart plus petit que le bruit est écrit « dans le bruit », jamais « aucun coût ».
- Les injecteurs de pannes et de coupures ne sont jamais actifs hors harnais : ils exigent un jeton posé par la configuration de test, refusé bruyamment sinon.
- **Depuis la PR #180 (fusionnée le 10 septembre)** : une épreuve reprise par la CI n'est pas verte, elle est **tolérée** — le nombre de reprises est compté par `tools/compter-reprises.mjs` et publié dans le résumé de chaque run plutôt que masqué. Motif : sous Firefox, un `page.goto` vers `/index.html` expire environ une fois par passage complet de `npm run check`, dans des suites par ailleurs vertes (#178) ; cinq hypothèses (contention, chargement du cadre inter-origine, ralentissement serveur, Worker de module, trace Playwright) ont été mesurées et éliminées sans trouver la cause. Une navigation bloquée est bornée à soixante secondes plutôt que d'emporter tout le budget de l'épreuve.
