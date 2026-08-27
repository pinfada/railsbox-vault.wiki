# État du projet

_Mis à jour le 27 août 2026 (clôture du jalon 3). La source de vérité est l'[issue d'index #31](https://github.com/pinfada/railsbox-vault/issues/31) et [`docs/roadmap.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/roadmap.md)._

## Utilisable ?

**Pas encore.** L'avancement se mesure en tranches de preuve livrées sur la feuille de route (21 sur 31 au 27 août), pas en complétude produit. Tout tourne dans des bancs de mesure pilotés par les tests, sur des données synthétiques.

| Gate | État | Ce que cela veut dire |
| --- | --- | --- |
| Persistance locale | **prouvé** | Une application Rails boote dans le navigateur, écrit sur OPFS, et retrouve ses données après fermeture complète et boot à froid hors ligne (Chromium). |
| Portabilité | **prouvé** | Export vérifiable, restauration sur une autre origine, migration de format avec reprise et refus de downgrade. |
| Données sensibles | **fermé** | Aucun chiffrement ni déverrouillage dans le produit : le volume est en clair, l'archive n'est ni signée ni authentifiée. Les propriétés du futur format chiffré sont spécifiées et exécutables (ADR 0015), non exercées par le produit avant #18/#19. |
| Reprise | **fermé** | Boot à froid ≈ 95–110 s contre 60 s visés ; le gate reste fermé jusqu'à la voie « instantané lié à une génération arrêtée » (ADR 0005, #65). |
| Résilience | **prouvé** | Toute coupure injectée ouvre une génération validée (ancienne, intermédiaire ou nouvelle), jamais un mélange : 100 % sur trois graines, OPFS réel, oracle conscient des générations (#15, #16, ADR 0014) ; boot à froid Rails après coupure. Non mesuré : perte de cache volatil. |
| Publication | **fermé** | Coquille non isolée (#24), aucune chaîne de publication (#45) : rien n'est déployable sur une origine réelle. |
| Navigateurs | partiel | Le runtime bat sur Chromium, Firefox et WebKit ; OPFS n'est disponible que sur Chromium ; Safari réel jamais mesuré (#40). |
| Interface | bancs | Aucune coquille utilisateur : `public/vm/reference.html` et ses semblables sont des harnais de mesure. |

## Jalons

| Jalon | Contenu | État |
| --- | --- | --- |
| 0 — Fondation vérifiable | harnais, compatibilité, topologie d'origine, backend v86, application de référence | **clos** (23 août) — ADR 0001–0004, 0010 |
| 1 — Persistance locale | blocs OPFS, barrières, reprise à froid, accès concurrent, quota | **clos** (24 août) — ADR 0005, 0006 |
| 2 — Portabilité | manifeste, export, restauration inter-origine, migrations | **clos** (25 août) — ADR 0007–0009, 0011, 0012 |
| 3 — Résilience transactionnelle | injecteur d'arrêts et oracle (#15), génération récupérable (#16) | **clos** (27 août) — ADR 0014 |
| 4 — Volume chiffré | propriétés cryptographiques, bloc authentifié, rejeu, revue externe | **en cours** — #17 livré (ADR 0015, spécification exécutable), #18 à raffiner |
| 5 — Déverrouillage et origine de confiance | clés, WebAuthn, récupération, isolation de la coquille | à venir |
| 6 — Échanges chiffrés optionnels | enveloppe E2EE, API export/import, démonstrateur | à venir |

## Ce qui n'est pas prouvé, et qui est dit comme tel

- La reprise et les mesures de rythme viennent d'une seule machine ; l'environnement de référence (4 cœurs / 16 Gio, 10 essais) n'a pas encore servi.
- L'injecteur d'arrêts coupe le chemin d'E/S et le Worker, pas le processus : aucune perte de cache volatil n'est simulée.
- L'archive d'export prouve l'intégrité, pas l'authenticité (jalon 4).
- Les scénarios de bout en bout s'exécutent sur un profil de navigateur persistant (ADR 0012) — avant, l'OPFS de Playwright vivait en mémoire et la preuve ne portait pas sur le support du produit.

## Travail découvert ouvert

#40 (Safari réel), #45 (chaîne de publication, portera aussi COOP `same-origin`), #46 (isolation entre applications), #65–#67 (reprise, mémoire), #76 (credentialless, conditionnelle), #77 (fonctions longues), #91 (récupération de génération en flux et temps de récupération).
