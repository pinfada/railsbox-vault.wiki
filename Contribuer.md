# Contribuer

_Le contrat complet est dans [`CONTRIBUTING.md`](https://github.com/pinfada/railsbox-vault/blob/main/CONTRIBUTING.md) et [`docs/governance.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/governance.md) ; l'accueil dans [`docs/team-start.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/team-start.md)._

## Une tranche = une issue = une pull request

- On ne prend qu'une issue `status:ready`, dont la Definition of Ready est satisfaite (résultat explicite, dépendances fermées, scénario automatisable, niveau de preuve et commande connus, périmètre révisable). Une issue `status:epic` n'est pas assignable.
- La PR ferme une seule issue (`Closes #…`), livre la plus petite tranche verticale, reste en **brouillon** tant que sa preuve n'est pas complète.

## La boucle TDD est une preuve, pas un slogan

1. **Rouge** — le test ajouté échoue pour la raison attendue, et cette raison figure dans le message de commit.
2. **Vert** — le changement minimal fait passer le test et les régressions.
3. **Refactorisation** — la suite reste verte.

Un simple « tests ajoutés » n'est pas une preuve : la sortie réelle du rouge et du vert est dans la PR.

## Niveaux de preuve

`unitaire` (format, codec, règle pure) → `intégration navigateur` (Worker, OPFS, WebCrypto) → `intégration VM` (v86 ↔ stockage) → `bout en bout` (vraie application Rails, fermeture et reprise) → `résilience` (arrêt brutal, écriture partielle, corruption, rejeu) → `sécurité` (franchissement d'origine, fuite, altération). Chaque issue choisit le niveau le plus bas capable de prouver son résultat.

## Ce que la revue refuse

- Une phrase de documentation plus large que le code (« jamais », « unique », « aucun » sans test qui le tienne).
- Un invariant de `SECURITY.md` énoncé sans chemin de code qui l'exerce.
- Un test qui ne peut pas rougir ; un retry ou un `skip` qui masque une instabilité.
- Une mesure sur un seul essai présentée comme une preuve de non-régression.
- Une conclusion d'ADR qui n'est pas portée par une mesure rejouable.

## Contrôles obligatoires

`main` est protégée : historique linéaire, conversations résolues, et le job CI **« Qualité et tests »** vert — depuis la PR #224 (17 septembre), un job final qui exige le **succès** des « Vérifications du produit » (`npm run check`), de la couverture unitaire sur Node 22 et 24 (`npm run test:coverage`, planchers 90 / 85 / 85) et des audits npm et Bundler (`security.yml`), et refuse un résultat sauté, annulé ou absent ; « Campagnes de mutation » reste requis. Le serveur local refuse tout en-tête `Host` autre que son couple hôte:port ; seul un alias déclaré au lancement (`--alias`, posé par la configuration Playwright pour `localhost`) est servi. Les suites longues (« Intégration VM », « Reprise MVP », « Image de référence ») sont périodiques ou déclenchées par la PR et ne bloquent pas la fusion — mais un échec y est un fait à expliquer, pas à ignorer.

## Fusion (règle en vigueur, [`AGENTS.md`](https://github.com/pinfada/railsbox-vault/blob/main/AGENTS.md))

- Aucune fusion sans CI requise verte **et** relecture approuvée par un autre fournisseur.
- Un ADR qui touche le format, la cryptographie, la frontière de confiance ou la récupération demande l'accord du propriétaire.
- La distribution signée demande l'approbation humaine du mainteneur, dans l'environnement protégé `distribution-signee` ; la création des étiquettes `v*` est réservée et leur déplacement interdit ([politique de publication](https://github.com/pinfada/railsbox-vault/blob/main/docs/release-policy.md)).
- Une mesure prise dans un bac à sable partagé n'est pas une preuve : elle se dit comme telle.

## Conventions

Tout en français : code, commits (format conventionnel `type: description`), PR, documentation. Fichiers sous 800 lignes, fonctions sous 50, erreurs typées, pas de `console.log`, pas de mutation d'objets partagés.
