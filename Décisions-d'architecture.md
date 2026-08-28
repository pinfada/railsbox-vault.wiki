# Décisions d'architecture (ADR)

Chaque décision est un fichier versionné sous [`docs/decisions/`](https://github.com/pinfada/railsbox-vault/tree/main/docs/decisions). Un ADR accepté n'est modifié que par amendement daté ; il est révisé par un nouvel ADR si l'un de ses faits fondateurs change. Les spikes qui les ont produits vivent sous [`docs/spikes/`](https://github.com/pinfada/railsbox-vault/tree/main/docs/spikes).

| ADR | Décision | Jalon |
| --- | --- | --- |
| [0001](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0001-produit-et-depot-separes.md) | RailsBox Vault est un produit et un dépôt séparés de RailsBox Live. | 0 |
| [0002](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0002-topologie-origine-de-confiance.md) | La frontière coquille / application est une frontière d'origine : le document applicatif vit sur une origine distincte. | 0 |
| [0003](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0003-backend-de-blocs-v86.md) | Le backend de blocs v86 est un adaptateur ; la barrière de durabilité est un pont posé à l'exécution (pas de rebuild de v86). | 0 |
| [0004](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0004-sqlite-pour-l-application-de-reference.md) | SQLite porte l'invariant de l'application de référence. | 0 |
| [0005](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0005-qualification-de-la-reprise.md) | La reprise se qualifiera par un instantané lié à une génération arrêtée ; le gate de 60 s reste fermé d'ici là. | 1 |
| [0006](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0006-conduite-refus-persistance.md) | La coquille ne promet jamais une durabilité qu'elle ne tient pas (conduite quand `persist()` est refusé). | 1 |
| [0007](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0007-manifeste-de-volume.md) | Le manifeste versionné lie format, runtime, application et géométrie. | 2 |
| [0008](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0008-format-d-archive-d-export.md) | Le format d'archive lie manifeste, contenu et empreinte vérifiable. | 2 |
| [0009](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0009-restauration-inter-origine.md) | La restauration vérifie avant d'écrire et n'identifie le volume qu'après l'avoir relu ; ouvreur unique en écriture. | 2 |
| [0010](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0010-isolation-multi-origine.md) | La distribution n'impose pas l'isolation multi-origine (COEP) ; COOP `same-origin` seul reste recommandé, différé vers la chaîne de publication. | 0 |
| [0011](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0011-migration-de-format-et-reprise.md) | La migration va d'un format au suivant, exige une preuve avant de muter, et reprend depuis son journal. | 2 |
| [0012](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0012-support-des-scenarios-de-bout-en-bout.md) | Les scénarios de bout en bout s'exécutent sur un profil de navigateur persistant, donc sur un OPFS adossé au disque. | 2 |
| [0013](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0013-csp-de-la-coquille-et-boucle-de-v86.md) | La CSP de la coquille ne change pas ; v86 bat grâce à une boucle d'ordonnancement fournie par Vault, posée dans les Workers. | 5 |
| [0014](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0014-generation-transactionnelle.md) | Une génération est déposée dans un journal d'intention et validée par une racine d'un secteur, alternée entre deux pages ; un volume rouvert présente la dernière génération validée, ou refuse. | 3 |
| [0015](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0015-proprietes-cryptographiques-du-format.md) | Cinq menaces (modification, déplacement, rejeu, troncature, mélange) reçoivent chacune une propriété et un test négatif ; AES-256-GCM via WebCrypto, nonces aléatoires (l'unicité ne dépend d'aucun état durable), racine authentifiée, budget de clé 2^31 ; spécification exécutable avec vecteurs figés pour #18/#19. | 4 |
| [0016](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0016-format-de-volume-v3-dispositions.md) | Le format de volume v3 range le sceau hors de la charge : en-tête, région d'authentification (34 o par secteur : nonce, étiquette, génération), journal et racine scellés, manifeste v3 avec identifiant de volume ; marque de scellement complet, sinon refus ; migration v2→v3 reprenable après coupure à n'importe quelle écriture (sceau, barrière, puis charge), journal de migration à empreinte, identifiant recoupé avec l'en-tête ; export = récupération puis copie brute (clé requise), restauration sans clé. | 4 |
| [0018](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0018-isolation-entre-applications.md) | Le navigateur ne cloisonne le stockage que par origine, jamais par chemin (mesuré : 14/17 lectures croisées en même origine, 0/17 sur hôtes distincts) : une origine par application dès la seconde ; MVP mono-application accepté explicitement, signal de bascule = seconde application publiée ; contrainte cookies (`__Host-`, aucun cookie sur le domaine parent) pour #24. | 5 |
| [0017](https://github.com/pinfada/railsbox-vault/blob/main/docs/decisions/0017-chaine-de-publication.md) | Publication des deux origines sur un hébergeur capable d'en-têtes (des deux côtés — GitHub Pages écarté par mesure) ; `_headers` dérivé du serveur de développement, COOP `same-origin` sur la coquille, `frame-ancestors` sur l'application ; inventaire d'empreintes par arbre, origine dans un octet publié, rollback reproductible ; changement d'origine = migration. | transversal (#45) |

## Spikes

- [#35 — topologie d'origine de confiance](https://github.com/pinfada/railsbox-vault/blob/main/docs/spikes/0035-topologie-origine-de-confiance.md) → ADR 0002
- [#4 — backend de blocs v86](https://github.com/pinfada/railsbox-vault/blob/main/docs/spikes/0004-backend-de-blocs-v86.md) → ADR 0003
- [#41 — coût de l'isolation multi-origine](https://github.com/pinfada/railsbox-vault/blob/main/docs/spikes/0041-isolation-coop-coep.md) → ADR 0010

## Invariants de sécurité nommés

Le [modèle de menace](https://github.com/pinfada/railsbox-vault/blob/main/SECURITY.md) nomme les invariants que le code doit tenir et que les tests exercent : `SEC-ORIGIN-001` (frontière d'origine), `SEC-DURABLE-001` (une écriture acquittée par une barrière est durable), `SEC-UPDATE-001` (un volume ne s'ouvre en écriture qu'identifié par son manifeste). Un invariant énoncé sans code qui l'exerce n'est pas accepté en revue.
