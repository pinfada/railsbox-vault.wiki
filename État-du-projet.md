# État du projet

_Mis à jour le 4 septembre 2026 (publication des ADR 0022 et 0023, fermeture de #19, #21 et #22). La source de vérité est l'[issue d'index #31](https://github.com/pinfada/railsbox-vault/issues/31) et [`docs/roadmap.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/roadmap.md)._

## Utilisable ?

**Pas encore.** L'avancement se mesure en tranches de preuve livrées sur la feuille de route, pas en complétude produit. Tout tourne dans des bancs de mesure pilotés par les tests, sur des données synthétiques.

| Gate | État | Ce que cela veut dire |
| --- | --- | --- |
| Persistance locale | **prouvé** | Une application Rails boote dans le navigateur, écrit sur OPFS, et retrouve ses données après fermeture complète et boot à froid hors ligne (Chromium). |
| Portabilité | **prouvé** | Export vérifiable, restauration sur une autre origine, migration de format avec reprise et refus de downgrade ; l'archive porte le fichier chiffré tel quel et se restaure sans clé. |
| Données sensibles | **fermé** | Le volume est chiffré (format v3, ADR 0016), la fraîcheur est exercée (ADR 0019), l'enveloppe de clé et la dérivation des clés de déverrouillage sont livrées (ADR 0020, 0021) ; la coquille de confiance n'est pas isolée de l'application Rails (#24), qui en réalise la version complète avant toute levée du gate. |
| Reprise | **fermé** | ≈ 91 s mesuré après l'accélération #66 contre 60 s visés ; le gate reste fermé jusqu'à la voie « instantané lié à une génération proprement arrêtée » (ADR 0005, #65). |
| Résilience | **prouvé** | Toute coupure injectée ouvre une génération validée (ancienne, intermédiaire ou nouvelle), jamais un mélange : 100 % sur trois graines, OPFS réel, oracle conscient des générations (#15, #16, ADR 0014) ; boot à froid Rails après coupure. Non mesuré : perte de cache volatil. |
| Publication | **partiel** | La chaîne de publication des deux origines est livrée (#45, ADR 0017) et durcie : en-têtes de durcissement (ADR 0022), politique de cache par nature d'artefact (ADR 0023), actions GitHub épinglées par SHA (#105), robustesse de `tools/publier.mjs` (#106). La coquille n'est pas isolée (#24). |
| Navigateurs | partiel | Le runtime bat sur Chromium, Firefox et WebKit ; la sonde OPFS complète est mesurée sous Chromium et Firefox (le WebKit de Playwright n'expose pas `navigator.storage`) ; la frontière de déverrouillage est éprouvée sur les trois moteurs ; Safari réel jamais mesuré (#40). |
| Interface | bancs | Aucune coquille utilisateur : `public/vm/reference.html` et ses semblables sont des harnais de mesure. |

## Jalons

| Jalon | Contenu | État |
| --- | --- | --- |
| 0 — Fondation vérifiable | harnais, compatibilité, topologie d'origine, backend v86, application de référence | **clos** (23 août) — ADR 0001–0004, 0010 |
| 1 — Persistance locale | blocs OPFS, barrières, reprise à froid, accès concurrent, quota | **clos** (24 août) — ADR 0005, 0006 |
| 2 — Portabilité | manifeste, export, restauration inter-origine, migrations | **clos** (25 août) — ADR 0007–0009, 0011, 0012 |
| 3 — Résilience transactionnelle | injecteur d'arrêts et oracle (#15), génération récupérable (#16) | **clos** (27 août) — ADR 0014 |
| 4 — Volume chiffré | propriétés cryptographiques, bloc authentifié, rejeu, revue externe | **en cours — 3/4** : #17, #18, #19 livrés (ADR 0015, 0016, 0019 : spécification exécutable, format v3, fraîcheur du volume) ; reste #20, la revue tierce |
| 5 — Déverrouillage et origine de confiance | enveloppe de clé, dérivation, récupération, isolation de la coquille | **en cours — 2/5** : #21 livré (ADR 0020, enveloppe), #22 livré (ADR 0021, dérivation Argon2id / PRF WebAuthn), corrigé après revue sécurité ; reste #23, #24, #25. #52 (ADR 0013) et #46 (ADR 0018), rattachés au jalon, sont livrés. |
| 6 — Échanges chiffrés optionnels | enveloppe E2EE, API export/import, démonstrateur | à venir — les jalons 5 et 6 sont volontairement `status:epic` tant que le jalon précédent n'a pas stabilisé leurs contrats |

## En cours

- **#65** — instantané de reprise lié à une génération proprement arrêtée (voie ADR 0005) : capture de l'état v86 après quiescence, livré comme accélération vérifiée, jamais comme source de vérité.
- **#67** — mesure de l'empreinte mémoire réelle pendant la reprise : le banc est livré (PR #119, `tools/mesurer-memoire.mjs`) ; la mesure reste à publier dans `docs/quality-attributes.md`.
- **#20** — la revue tierce du format de volume, dernière tranche du jalon 4.

## Chaîne de publication durcie (ADR 0017, 0022, 0023)

La publication des deux origines sur un hébergeur capable d'en-têtes a été livrée par #45 (ADR 0017), puis durcie par quatre tranches livrées : #103 (ADR 0023 — politique de cache par nature d'artefact), #104 (ADR 0022 — `Referrer-Policy` et `Permissions-Policy` servis, HSTS écarté du code et confié à l'exploitant), #105 (actions GitHub épinglées par SHA, mise à jour groupée par dependabot), #106 (robustesse de `tools/publier.mjs` — cause nommée, `--sortie` borné, provenance dite). La PR #128, suite de ces revues, borne ce qu'elles ont laissé ouvert : chemin réel de `--sortie`, artefacts v86 non déclarés refusés, ADR 0023 requalifié.

## Ce qui n'est pas prouvé, et qui est dit comme tel

- Le retour arrière complet du support — volume, journal et témoin ensemble — reste **nommé non détecté** : il exige une ancre hors du support, renvoyée à #23 (ADR 0019). Sans ancrage monotone hors du fichier, un retour arrière complet ressuscite une clé révoquée (ADR 0020).
- La reprise et les mesures de rythme viennent d'une seule machine ; l'environnement de référence (4 cœurs / 16 Gio, 10 essais) n'a pas encore servi.
- L'injecteur d'arrêts coupe le chemin d'E/S et le Worker, pas le processus : aucune perte de cache volatil n'est simulée.
- L'archive d'export prouve l'intégrité, pas l'authenticité.
- Les scénarios de bout en bout s'exécutent sur un profil de navigateur persistant (ADR 0012) — avant, l'OPFS de Playwright vivait en mémoire et la preuve ne portait pas sur le support du produit.
- Le coût de la dérivation Argon2id est mesuré à 364 ms (p50) sur Chromium, 324 ms sur WebKit et 2 136 ms sur Firefox — près de six fois le prix pour le même travail ; la réponse écrite est un travail d'interface (#24), pas un abaissement du coût (ADR 0021).

## Travail découvert ouvert

#40 (Safari réel), #65 (instantané de reprise), #67 (mesure mémoire, banc livré), #76 (credentialless, conditionnelle), #123 (adresser les artefacts v86 par leur empreinte, condition d'un cache immuable), #124 (sonder un hébergeur réel), #125 (effet du cache dans un navigateur), #126 (effet de `Permissions-Policy`), #127 (`.gitignore` et lien symbolique `node_modules`), #129 (suite VM intermittente).
