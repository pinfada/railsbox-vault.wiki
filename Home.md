# RailsBox Vault — wiki

**RailsBox Vault explore une nouvelle forme de logiciel personnel : une application Rails distribuée comme un site web, mais exécutée et possédée localement comme un logiciel de bureau.** Le navigateur exécute l'application, sa base de données et ses dépendances ; les données restent locales, doivent pouvoir être chiffrées, sauvegardées et déplacées sans serveur applicatif permanent.

Ce wiki est un **point d'entrée**. La documentation de référence vit dans le dépôt, sous [`docs/`](https://github.com/pinfada/railsbox-vault/tree/main/docs), et chaque décision d'architecture est un ADR versionné : ce qui est écrit ici renvoie vers ces sources et ne les remplace pas.

## Où en est le projet ?

> **Pas encore utilisable.** RailsBox Vault est expérimental, ne protège aucune donnée réelle et ne doit pas être utilisé en production. Voir [État du projet](État-du-projet) pour les gates et ce qui est réellement prouvé.

En une phrase : la **persistance locale**, la **résilience transactionnelle** et la **reprise** (par un instantané chiffré, ADR 0024 — gate ouvert le 4 septembre) sont démontrées par des tests de bout en bout sur une vraie application Rails ; la portabilité est prouvée pour un volume v2 ; le volume est chiffré au format v3 avec sa fraîcheur exercée (ADR 0016, 0019), spécifié dans un dossier de revue autonome avec vecteurs et vérificateur indépendant (#20, moitié 1), l'enveloppe de clé et la dérivation des clés de déverrouillage sont livrées (ADR 0020, 0021), et la chaîne de publication des deux origines est livrée, durcie et adressée par empreinte (ADR 0017, 0022, 0023). Restent notamment la correction des constats de la pré-revue du format puis la revue tierce (#20), la récupération (#23 : #147, #148, #149), l'isolation de la coquille (#24) et le verrouillage (#25).

## Pages

- [État du projet](État-du-projet) — jalons clos, gates, ce qui est prouvé et ce qui ne l'est pas.
- [Décisions d'architecture](Décisions-d'architecture) — index des ADR, une ligne par décision.
- [Commandes et suites de tests](Commandes-et-suites-de-tests) — quoi lancer, ce que chaque suite prouve, combien de temps elle prend.
- [Glossaire](Glossaire) — coquille, origine applicative, barrière, génération, manifeste, archive, oracle…
- [Contribuer](Contribuer) — le contrat d'une tranche, la boucle TDD, les niveaux de preuve.

## Liens

- [Feuille de route](https://github.com/pinfada/railsbox-vault/blob/main/docs/roadmap.md) et [index de progression #31](https://github.com/pinfada/railsbox-vault/issues/31)
- [Vision](https://github.com/pinfada/railsbox-vault/blob/main/docs/vision.md) · [Exigences produit](https://github.com/pinfada/railsbox-vault/blob/main/docs/product-requirements.md) · [Architecture](https://github.com/pinfada/railsbox-vault/blob/main/docs/architecture.md)
- [Modèle de menace](https://github.com/pinfada/railsbox-vault/blob/main/SECURITY.md) · [Attributs de qualité](https://github.com/pinfada/railsbox-vault/blob/main/docs/quality-attributes.md) · [Compatibilité](https://github.com/pinfada/railsbox-vault/blob/main/docs/compatibility.md)
- Projet frère : [RailsBox Live](https://github.com/pinfada/railsbox) (démonstration publique, isolée et jetable — un autre contrat produit).
