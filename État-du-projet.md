# État du projet

_Mis à jour le 6 septembre 2026 (gate « reprise » ouvert, ADR 0024, dossier de revue du format v3, les trois constats HIGH de la pré-revue adverse disposés). La source de vérité est l'[issue d'index #31](https://github.com/pinfada/railsbox-vault/issues/31) et [`docs/roadmap.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/roadmap.md)._

## Utilisable ?

**Pas encore.** L'avancement se mesure en tranches de preuve livrées sur la feuille de route, pas en complétude produit. Tout tourne dans des bancs de mesure pilotés par les tests, sur des données synthétiques.

| Gate | État | Ce que cela veut dire |
| --- | --- | --- |
| Persistance locale | **prouvé** | Une application Rails boote dans le navigateur, écrit sur OPFS, et retrouve ses données après fermeture complète et boot à froid hors ligne (Chromium). |
| Portabilité | **partiel** | Export vérifiable, restauration sur une autre origine, migration de format avec reprise et refus de downgrade : prouvé pour un volume v2. Pour un volume v3 chiffré, l'archive porte le fichier tel quel mais **aucune clé** (ADR 0020, décision 6) : restaurée sur un autre appareil, elle donne un volume que personne n'ouvre. Relevé par la Definition of Ready de #23 le 5 septembre ; à livrer par #149 (enveloppe de récupération dans l'archive). |
| Données sensibles | **fermé** | Le volume est chiffré (format v3, ADR 0016), la fraîcheur est exercée (ADR 0019), l'enveloppe de clé et la dérivation des clés de déverrouillage sont livrées (ADR 0020, 0021). Le gate reste fermé sans récupération (#23), verrouillage (#25), isolation de la coquille (#24) ni revue externe (#20). La pré-revue adverse interne du 5 septembre a trouvé trois défauts réels du format : #143 corrigé (PR #146), #144 corrigé et #142 accepté comme limite écrite (PR #153, fusionnée le 6 septembre) ; restent un lot MEDIUM et LOW (#145) et trois écarts ADR ↔ code (#139–#141). Le registre ne porte plus aucun CRITICAL ni HIGH ouvert. |
| Reprise | **ouvert** (4 septembre) | Un volume fermé proprement rouvre par un instantané chiffré lié à sa génération validée (#65, ADR 0024) : sur l'environnement de référence (exécutant GitHub 4 vCPU / 16 Go, dix essais), reprise p95 0,84 s, invariant identique 10/10 ; 0,27 s sur OPFS réel dans le navigateur. Le boot à froid reste hors budget et écrit : 125,9 s p95 sur cette machine pour un premier boot ou un instantané écarté (ADR 0005 amendé). |
| Résilience | **prouvé** | Toute coupure injectée ouvre une génération validée (ancienne, intermédiaire ou nouvelle), jamais un mélange : 100 % sur trois graines, OPFS réel, oracle conscient des générations (#15, #16, ADR 0014) ; boot à froid Rails après coupure ; récupération en flux, plafond 16 Mio calibré, pire récupération 27,7 s. Non mesuré : perte de cache volatil. |
| Publication | **partiel** | Chaîne des deux origines livrée (#45, ADR 0017) et durcie : en-têtes (ADR 0022), politique de cache par nature d'artefact (ADR 0023), actions épinglées par SHA (#105), outil borné (#106, #128). Les artefacts v86 sont adressés par leur empreinte et servis `immutable` un an, avec vérification des 256 bits au chargement (#123, PR #150). Reste : aucun déploiement réel (#124), aucun effet de cache mesuré dans un moteur (#125), effet de `Permissions-Policy` (#126), magasin d'un Service Worker (#151), coquille non isolée (#24), aucune signature. |
| Navigateurs | partiel | Le runtime bat sur Chromium, Firefox et WebKit ; la sonde OPFS complète est mesurée sous Chromium et Firefox (le WebKit de Playwright n'expose pas `navigator.storage`) ; la frontière de déverrouillage est éprouvée sur les trois moteurs ; Safari réel jamais mesuré (#40). |
| Interface | bancs | Aucune coquille utilisateur : `public/vm/reference.html` et ses semblables sont des harnais de mesure. |

## Jalons

| Jalon | Contenu | État |
| --- | --- | --- |
| 0 — Fondation vérifiable | harnais, compatibilité, topologie d'origine, backend v86, application de référence | **clos** (23 août) — ADR 0001–0004, 0010 |
| 1 — Persistance locale | blocs OPFS, barrières, reprise à froid, accès concurrent, quota, instantané de reprise | **clos** (24 août) — ADR 0005, 0006 ; #65 livré le 4 septembre (ADR 0024), gate « reprise » ouvert |
| 2 — Portabilité | manifeste, export, restauration inter-origine, migrations | **clos** (25 août) — ADR 0007–0009, 0011, 0012 ; limite v3 relevée le 5 septembre (archive sans clé, #149) |
| 3 — Résilience transactionnelle | injecteur d'arrêts et oracle (#15), génération récupérable (#16) | **clos** (27 août) — ADR 0014 |
| 4 — Volume chiffré | propriétés cryptographiques, bloc authentifié, rejeu, revue externe | **en cours — 3/4** : #17, #18, #19 livrés (ADR 0015, 0016, 0019). #20 : moitié 1 livrée le 5 septembre (PR #138 : spécification autonome du format v3, vecteurs figés et vérificateur indépendant, questions numérotées, gabarit et registre de constats) ; pré-revue adverse interne faite ; moitié 2 (sollicitation d'un tiers) après correction des HIGH |
| 5 — Déverrouillage et origine de confiance | enveloppe de clé, dérivation, récupération, isolation de la coquille | **en cours — 2/5** : #21 livré (ADR 0020), #22 livré (ADR 0021) ; #23 raffiné le 5 septembre et scindé en #147 (moyen de récupération) → #148 (révocation d'urgence) → #149 (transport de la capacité d'ouvrir) ; reste #24, #25. #52 (ADR 0013) et #46 (ADR 0018), rattachés au jalon, sont livrés. |
| 6 — Échanges chiffrés optionnels | enveloppe E2EE, API export/import, démonstrateur | à venir — les jalons 5 et 6 sont volontairement `status:epic` tant que le jalon précédent n'a pas stabilisé leurs contrats |

## En cours

- **PR #153** (#142 témoin rejoué, #144 recul d'une génération) — fusionnée le 6 septembre après une revue par exécution (0 CRITICAL, 2 HIGH, tous corrigés). #142 est disposé `accepté` : le sceau du témoin achète la non-forgerie, pas la non-fongibilité ; la limite est écrite et le message de refus nomme le geste qui en sort, avec sa condition. #144 est `corrigé` : une racine abîmée à côté d'une racine lisible, sans témoin, est refusée ; avec un témoin concordant le volume ouvre et le code `VAULT_STORAGE_GENERATION_DISCARDED` est publié dès que des octets sont écartés.
- **#139, #140, #141 et #145** — les écarts entre l'ADR 0016 et le code relevés par le dossier, et le lot MEDIUM et LOW de la pré-revue : le dernier chantier avant **#20, moitié 2**, la sollicitation d'un tiers.
- **#147** — le moyen de récupération (tranche 1 de #23) : un code généré, rendu une seule fois, qui ouvre un volume dont aucun autre moyen ne subsiste ; ferme `SEC-RECOVERY-001`.
- **#67** — mesure de l'empreinte mémoire réelle pendant la reprise : le banc est livré (PR #119) ; la mesure reste à publier dans `docs/quality-attributes.md`.

## Instantané de reprise (ADR 0024)

Un volume fermé proprement laisse un voisin `<volume>.instantane` : l'état v86 (RAM invitée et delta du rootfs) chiffré sous la clé de volume, avec sa liaison — identifiant, format, séquence, génération, empreintes de région et d'image — en données associées. À l'ouverture suivante, l'instantané n'est utilisé que s'il décrit exactement le volume présent ; sinon il est écarté **et retiré**, avec un motif typé. Il n'est jamais une source de vérité : le volume et son journal le restent. Le workflow manuel `Mesure de la reprise` rejoue le protocole de l'ADR 0005 sur l'exécutant GitHub.

## Dossier de revue du format v3 (#20, moitié 1)

[`docs/format-de-volume-v3.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/format-de-volume-v3.md) décrit le format champ par champ, avec ses codes de refus et une section « ce que le format ne protège pas » de même rang que le reste. Les vecteurs de disposition sont figés par le chemin de production ([`tests/vectors/disposition-v3.json`](https://github.com/pinfada/railsbox-vault/blob/main/tests/vectors/disposition-v3.json)) et vérifiés par un outil indépendant qui ne dépend que de `node:crypto` (`node tools/verifier-vecteurs.mjs`). Les constats reçus vivent dans [`docs/revue-externe/registre.md`](https://github.com/pinfada/railsbox-vault/blob/main/docs/revue-externe/registre.md), chacun avec sa sévérité, sa disposition (`corrigé`, `accepté`, `réfuté`) et sa preuve — le numéro de la PR qui corrige, jamais une empreinte seule. Le registre porte aujourd'hui les constats de la pré-revue **interne**, traitée comme externe, et le dit ; aucun tiers n'a encore été sollicité.

## Chaîne de publication durcie (ADR 0017, 0022, 0023)

La publication des deux origines sur un hébergeur capable d'en-têtes a été livrée par #45 (ADR 0017), puis durcie par #103 (ADR 0023 — politique de cache par nature d'artefact), #104 (ADR 0022 — `Referrer-Policy` et `Permissions-Policy` servis, HSTS confié à l'exploitant), #105 (actions GitHub épinglées par SHA), #106 et #128 (robustesse et bornes de `tools/publier.mjs`). #123 (PR #150) adresse les artefacts v86 par leur empreinte : le manifeste servi `no-cache` est l'indirection, le préfixe des artefacts reçoit un an d'`immutable`, toute absence est servie `no-store`, et le chemin de boot vérifie l'empreinte avant d'instancier l'émulateur.

## Ce qui n'est pas prouvé, et qui est dit comme tel

- Le retour arrière **complet** du support — volume, journal et témoin ensemble — reste nommé non détecté : il exige une ancre hors du support (ADR 0019). Le **rejeu d'un témoin** authentique (#142) est une limite écrite du même ordre : le sceau refuse une séquence inventée, pas une copie conservée. L'ancre tenue par l'utilisateur est prévue par #149 ; le témoin distant est renvoyé au jalon 6.
- La reprise est mesurée sur l'environnement de référence ; le boot à froid y coûte deux minutes et le produit devra le dire.
- L'injecteur d'arrêts coupe le chemin d'E/S et le Worker, pas le processus : aucune perte de cache volatil n'est simulée.
- L'archive d'export prouve l'intégrité, pas l'authenticité, et une archive v3 ne porte aucune clé.
- Le coût de la dérivation Argon2id est mesuré à 364 ms (p50) sur Chromium, 324 ms sur WebKit et 2 136 ms sur Firefox ; la réponse écrite est un travail d'interface (#24), pas un abaissement du coût (ADR 0021).
- Aucun effet de cache n'a été observé dans un moteur (#125), aucun hébergeur réel n'a servi la publication (#124).

## Travail découvert ouvert

#40 (Safari réel), #67 (mesure mémoire, banc livré), #76 (credentialless, conditionnelle), #124 (sonder un hébergeur réel), #125 (effet du cache dans un navigateur), #126 (effet de `Permissions-Policy`), #130 (ordonnancement Chromium épinglé par la matrice de #15), #139–#141 (écarts ADR 0016 ↔ code), #145 (constats MEDIUM et LOW de la pré-revue), #151 (empreinte des artefacts v86 dans un Service Worker), #152 (E2E instantané au seuil strict).
