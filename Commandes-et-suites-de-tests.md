# Commandes et suites de tests

_Détails, préconditions et niveaux de preuve dans [`docs/testing.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/testing.md) et [`docs/development.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/development.md). Node ≥ 22.13._

## Au quotidien

| Commande | Ce qu'elle fait | Durée indicative |
| --- | --- | --- |
| `npm ci` | installe les dépendances ; `npx playwright install` pour les moteurs | — |
| `npm start` | sert la coquille et l'origine applicative avec leurs en-têtes (CSP stricte) | — |
| `npm run check` | **le contrôle obligatoire de `main`** : lint, format, unitaires, navigateur (3 moteurs), compatibilité — c'est le job CI « Qualité et tests » | ≈ 2–4 min |
| `npm run test:unit` | tests Node sur les modules purs (`tests/unit/`) | quelques secondes |
| `npm run test:browser` | tests Playwright de frontière et d'intégration navigateur (`tests/browser/`) | ≈ 1 min |
| `npm run test:compat` | sonde de capacités sur Chromium, Firefox, WebKit | ≈ 20 s |

## Suites longues (jobs CI périodiques ou déclenchés par PR, non bloquants)

| Commande | Ce qu'elle prouve | Préconditions | Durée |
| --- | --- | --- | --- |
| `npm run test:vm` | barrière de durabilité v86 → OPFS, boot du runtime sur 3 moteurs, **matrice de résilience** (injecteur d'arrêts + oracle, Chromium) | `npm run vm:fetch` | ≈ 1,5 min |
| `npm run test:e2e` | les quatre scénarios de bout en bout sur l'image de référence Rails : reprise à froid hors ligne, export vérifiable, restauration inter-origine, migration — job « Reprise MVP » | image de référence (`npm run image:build`, Docker) + artefacts v86 ; profil persistant (ADR 0012) | ≈ 15–20 min |
| `npm run test:rythme` | non-régression du rythme de l'émulateur (5 boots entrelacés natif / boucle Vault) | idem | ≈ 18 min |
| `npm run test:csp` | coût des configurations de CSP sur la boucle de v86 (mesure, pas de politique servie) | artefacts v86 | ≈ 2 min (Chromium) |
| `npm run test:isolation` | coût de l'isolation multi-origine (spike #41) | artefacts v86 | ≈ 8 min / moteur |
| `npm run test:vm:reference` | boot à froid réel de l'image de référence (job « Image de référence ») | image + Docker | ≈ 10 min |

## Artefacts et outillage

| Commande | Rôle |
| --- | --- |
| `npm run vm:fetch` / `npm run vm:check` | récupère et vérifie les artefacts v86 épinglés : empreintes **et** garde de mémoire WebAssembly (ADR 0010, #75) |
| `npm run image:build` / `image:manifest` | construit l'image Linux/Rails de référence (Docker) et son manifeste d'empreintes |
| `npm run isolation:inventaire` | inventaire de ce qui dépend de `SharedArrayBuffer` / `crossOriginIsolated` |
| `npm run app:test` | tests de l'application Rails de référence |

## Ce que « vert » veut dire ici

- Une suite qui **ne peut pas rougir** est refusée en revue. Un test d'un scénario de résilience qui « attend » un état non atomique est vert parce qu'il rejoue et publie ce mélange, et il rougira quand #16 fermera la garantie.
- Les mesures sont publiées avec leur bruit (étendue intra-série) ; un écart plus petit que le bruit est écrit « dans le bruit », jamais « aucun coût ».
- Les injecteurs de pannes et de coupures ne sont jamais actifs hors harnais : ils exigent un jeton posé par la configuration de test, refusé bruyamment sinon.
