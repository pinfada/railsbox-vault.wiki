# RailsBox Vault — wiki

**RailsBox Vault explore une nouvelle forme de logiciel personnel : une application Rails distribuée comme un site web, mais exécutée et possédée localement comme un logiciel de bureau.** Le navigateur exécute l'application, sa base de données et ses dépendances ; les données restent locales, doivent pouvoir être chiffrées, sauvegardées et déplacées sans serveur applicatif permanent.

Ce wiki est un **point d'entrée**. La documentation de référence vit dans le dépôt, sous [`docs/`](https://github.com/pinfada/railsbox-vault/tree/main/docs), et chaque décision d'architecture est un ADR versionné : ce qui est écrit ici renvoie vers ces sources et ne les remplace pas.

## Où en est le projet ?

> **Pas encore utilisable.** RailsBox Vault est expérimental, ne protège aucune donnée réelle et ne doit pas être utilisé en production. Voir [État du projet](État-du-projet) pour ce qui est prouvé, ce qui ne l'est pas, et les temps mesurés.

Au 15 décembre 2026 :

- **Le produit se juge sur un parcours de bout en bout** : ouvrir un lien « Ouvrir dans un coffre », créer le coffre avec une phrase, voir une vraie application Rails répondre, y écrire, fermer l'onglet, rouvrir le lendemain et retrouver ses données. Six des sept étapes sont vertes sous Chromium.
- **Les temps** : en réseau rapide, Rails répond en 48 s au plus lent ; la réouverture prend moins de 7 s. Sur une connexion domestique à 50 Mbit/s, la création prend encore 69 s : l'objectif de 60 secondes n'y est pas tenu.
- **La distribution** est signée sans clé, par Sigstore (ADR 0059). La première publication officielle est lancée sur l'étiquette `v1.1.0` et attend l'approbation du mainteneur.
- **Une application Rails extérieure non modifiée** démarre dans un coffre, sur SQLite ou PostgreSQL (ADR 0055 à 0057).
- **Navigateurs** : Chrome et Edge sur ordinateur. Firefox ne démarre pas l'application, Safari n'a jamais été mesuré.
- **Les gates de sécurité restent fermés**, et la séance où une personne extérieure suit le parcours sans aide n'a pas encore eu lieu (#195).

## Pages

- [État du projet](État-du-projet) — le parcours étape par étape, les temps mesurés, les gates, ce qui est prouvé et ce qui ne l'est pas.
- [Décisions d'architecture](Décisions-d'architecture) — index des ADR, une ligne par décision.
- [Commandes et suites de tests](Commandes-et-suites-de-tests) — quoi lancer, ce que chaque suite prouve, combien de temps elle prend.
- [Installer une application Rails extérieure](Installer-une-application-Rails-extérieure) — ce que l'application doit respecter, fabriquer un paquet, le distribuer signé, publier une mise à jour.
- [Stratégie de traitement des issues](Stratégie-de-traitement-des-issues) — pourquoi les issues sont regroupées en lots, et où en est chaque lot.
- [Glossaire](Glossaire) — coquille, origine applicative, barrière, génération, manifeste, archive, oracle…
- [Contribuer](Contribuer) — le contrat d'une tranche, la boucle TDD, les niveaux de preuve.

## Liens

- [Feuille de route](https://github.com/pinfada/railsbox-vault/blob/main/docs/roadmap.md), [index de progression #31](https://github.com/pinfada/railsbox-vault/issues/31) et [suivi du parcours #347](https://github.com/pinfada/railsbox-vault/issues/347)
- [Limites de cette version](https://github.com/pinfada/railsbox-vault/blob/main/docs/limites-de-cette-version.md) · [Politique de publication](https://github.com/pinfada/railsbox-vault/blob/main/docs/release-policy.md)
- [Vision](https://github.com/pinfada/railsbox-vault/blob/main/docs/vision.md) · [Exigences produit](https://github.com/pinfada/railsbox-vault/blob/main/docs/product-requirements.md) · [Architecture](https://github.com/pinfada/railsbox-vault/blob/main/docs/architecture.md)
- [Modèle de menace](https://github.com/pinfada/railsbox-vault/blob/main/SECURITY.md) · [Attributs de qualité](https://github.com/pinfada/railsbox-vault/blob/main/docs/quality-attributes.md) · [Compatibilité](https://github.com/pinfada/railsbox-vault/blob/main/docs/compatibility.md)
- Projet frère : [RailsBox Live](https://github.com/pinfada/railsbox) (démonstration publique, isolée et jetable — un autre contrat produit).
