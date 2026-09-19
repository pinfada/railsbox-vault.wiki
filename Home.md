# RailsBox Vault — wiki

**RailsBox Vault explore une nouvelle forme de logiciel personnel : une application Rails distribuée comme un site web, mais exécutée et possédée localement comme un logiciel de bureau.** Le navigateur exécute l'application, sa base de données et ses dépendances ; les données restent locales, doivent pouvoir être chiffrées, sauvegardées et déplacées sans serveur applicatif permanent.

Ce wiki est un **point d'entrée**. La documentation de référence vit dans le dépôt, sous [`docs/`](https://github.com/pinfada/railsbox-vault/tree/main/docs), et chaque décision d'architecture est un ADR versionné : ce qui est écrit ici renvoie vers ces sources et ne les remplace pas.

## Où en est le projet ?

> **Pas encore utilisable.** RailsBox Vault est expérimental, ne protège aucune donnée réelle et ne doit pas être utilisé en production. Voir [État du projet](État-du-projet) pour les gates et ce qui est réellement prouvé.

En une phrase, au 19 septembre 2026 : la **persistance locale**, la **résilience transactionnelle** et la **reprise** (instantané chiffré, ADR 0024) sont démontrées de bout en bout sur une vraie application Rails ; le volume est chiffré au **format v4**, chaque domaine sous sa propre clé dérivée (ADR 0033–0036), après une revue externe adverse qui a trouvé un CRITICAL et un HIGH, tous deux corrigés, et que le mainteneur a reconnue tierce (#20 clos le 12 septembre) ; **les jalons 0 à 5 sont clos**. Le produit a un **parcours** (épique #195) : la page Rails réelle est servie dans le cadre (ADR 0038), sauvegarder, restaurer et révoquer sont des gestes de la coquille (ADR 0039), neuf étapes guident une personne non technique un écran à la fois (ADR 0040), et leur mise en forme est mesurée sur trois moteurs. Depuis le 18 et le 19 septembre : **#239** (PR #244) distingue la visite de l'accueil quotidien — un coffre déjà installé ouvre sur l'écran « travailler », la preuve qu'une feuille de récupération a ouvert vit dans le coffre lui-même, et la révocation d'urgence de fin de visite devient facultative ; et **#236**, « installer une application Rails extérieure », est livré en deux tranches — T1 (PR #237, ADR 0041) sépare le paquet applicatif du disque de données, T2 (PR #249, ADR 0042) décide du déphasage de versions avant tout boot et reprend une mise à jour interrompue sans perte de donnée (voir [Installer une application Rails extérieure](Installer-une-application-Rails-extérieure)). Depuis le 19 septembre, les 36 issues ouvertes sont traitées par **lots** plutôt qu'une à une — voir [Stratégie de traitement des issues](Stratégie-de-traitement-des-issues) — le lot A (#250, critique, #251, #252, #197) est en cours. Reste toujours le **gate humain** de l'épique #195 — une relecture par une personne non technique que le mainteneur désigne. Les gates de sécurité restent fermés.

## Pages

- [État du projet](État-du-projet) — jalons clos, gates, ce qui est prouvé et ce qui ne l'est pas.
- [Décisions d'architecture](Décisions-d'architecture) — index des ADR, une ligne par décision.
- [Commandes et suites de tests](Commandes-et-suites-de-tests) — quoi lancer, ce que chaque suite prouve, combien de temps elle prend.
- [Installer une application Rails extérieure](Installer-une-application-Rails-extérieure) — fabriquer un paquet, publier une mise à jour, ce que la personne voit.
- [Stratégie de traitement des issues](Stratégie-de-traitement-des-issues) — pourquoi et comment les issues sont désormais regroupées en lots, la table des lots, l'ordre des vagues.
- [Glossaire](Glossaire) — coquille, origine applicative, barrière, génération, manifeste, archive, oracle…
- [Contribuer](Contribuer) — le contrat d'une tranche, la boucle TDD, les niveaux de preuve.

## Liens

- [Feuille de route](https://github.com/pinfada/railsbox-vault/blob/main/docs/roadmap.md) et [index de progression #31](https://github.com/pinfada/railsbox-vault/issues/31)
- [Vision](https://github.com/pinfada/railsbox-vault/blob/main/docs/vision.md) · [Exigences produit](https://github.com/pinfada/railsbox-vault/blob/main/docs/product-requirements.md) · [Architecture](https://github.com/pinfada/railsbox-vault/blob/main/docs/architecture.md)
- [Modèle de menace](https://github.com/pinfada/railsbox-vault/blob/main/SECURITY.md) · [Attributs de qualité](https://github.com/pinfada/railsbox-vault/blob/main/docs/quality-attributes.md) · [Compatibilité](https://github.com/pinfada/railsbox-vault/blob/main/docs/compatibility.md)
- Projet frère : [RailsBox Live](https://github.com/pinfada/railsbox) (démonstration publique, isolée et jetable — un autre contrat produit).
