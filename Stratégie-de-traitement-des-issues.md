# Stratégie de traitement des issues

_Décidée le 19 septembre 2026, sur demande du mainteneur (« regrouper les issues qui peuvent l'être
et les traiter en même temps ») : [commentaire sur #31](https://github.com/pinfada/railsbox-vault/issues/31#issuecomment-5744955316), qui fait foi. Cette page le reprend fidèlement._

> **Où en sont les lots, au 15 décembre 2026.** La règle ci-dessous tient toujours ; la table plus bas est le relevé du 19 septembre, conservé pour l'histoire.
>
> | Lot | État |
> | --- | --- |
> | A `lot:parcours-critiques` | **clos** (#250, #251, #252, #197 fermées le 20 septembre) |
> | B `lot:parcours-restes` | première série close (#246, #242, #223) ; restent #297 et #337, ouvertes depuis |
> | H `lot:dette-structurelle` | **clos** (#191, 3 octobre) |
> | D `lot:artefacts` | magasin d'artefacts et réserve hors connexion livrés (ADR 0044, 0046, 0048 ; #151, #124 et #299 fermées) ; restent #247, #238, #67, #322, #361 |
> | C `lot:cles-et-emplacements` | **clos** pour #218 et #245 (4 décembre, ADR 0061 et 0062) ; reste #313 |
> | E `lot:intermittents-vm` | ouvert : #243, #165, et huit intermittents relevés depuis (#271, #284, #307, #320, #324, #327, #330, #340) |
> | F `lot:webkit` | #231 close (26 novembre, ADR 0047) ; restent #217, #306, #309 |
> | G `lot:image-et-v86` | ouvert : #232, #212, #271 |
> | I `lot:isolation-mesures` | ouvert : #126, #76, #176 |
> | J `lot:applications-tierces` | **commencé sans attendre le jalon 6**, sur exigence du mainteneur (#272) : ADR 0055 à 0057 ; restent #343, #360, #210, #248 |
>
> Labels apparus depuis : `lot:ci` (#301, #335, #336) et `lot:format-de-volume` (#276).
>
> Depuis le 14 décembre, la priorité n'est plus l'ordre des vagues mais le **parcours de bout en bout** suivi par [#347](https://github.com/pinfada/railsbox-vault/issues/347) : plusieurs pistes à fichiers disjoints avancent en parallèle, chacune avec une preuve jouée et chronométrée. Voir [État du projet](État-du-projet).

## Pourquoi

Une PR coûte son développement **plus** ses contrôles : sur T2 de #236, les contrôles (veille, revue
de sécurité, recette, contre-recette, contrôle ciblé) ont coûté ≈ 800 k pour une seule PR. Traiter
les issues une à une multiplie ce coût fixe ; les traiter par **lot** le paie une fois. Désormais :
**un lot = une branche = une PR (`Closes` chaque issue) = UN défi C-K s'il y a une décision
d'architecture = UNE revue de sécurité si le lot touche aux clés, au volume ou au guest = UNE
recette QA dans Chrome si le lot change ce que la personne voit.**

## Les règles

1. **Critère de regroupement**, dans cet ordre : mêmes fichiers ou même module (deux lots qui
   touchent les mêmes fichiers se SUIVENT, ils ne se croisent pas) ; même type de contrôle (QA,
   revue de sécurité, mesure) ; même compétence d'agent. Des issues sans rapport ne sont jamais
   groupées pour « faire nombre ».
2. **Toute issue neuve reçoit un label `lot:…` à sa création**, ou le label d'un lot neuf si aucun
   ne convient. Les constats mineurs et cosmétiques d'une recette QA vont dans UNE issue « restes »
   par recette (#242, #246), jamais une issue par constat.
3. **Taille** : un lot vise ≤ 400 k de développement. Au-delà de ≈ 700 k prévus, deux sessions
   d'agent dès le départ (implémentation, puis corrections des contrôles) — leçon de T2 : un
   contexte qui gonfle est le premier coût.
4. **Un critique n'attend pas son lot** : il rejoint le lot en cours s'il touche les mêmes fichiers,
   sinon il part seul, tout de suite.
5. **Avant d'ouvrir un lot, on FERME ce qui est déjà résolu** (fait le 19 septembre : #241, résolue
   par la PR #249 ; #172, absorbée par #182 et l'ADR 0033).
6. **Parallélisme** : deux lots tournent ensemble seulement s'ils ne partagent ni fichiers ni
   ressource lourde du poste (Docker, VM, E2E). Les lots en lecture seule (défi C-K, mesures)
   tournent à côté de tout.
7. Chaque lot est annoncé au mainteneur avec son coût (développement + contrôles) AVANT son
   lancement.

## Les lots

36 issues ouvertes → 10 lots, 4 épiques, 2 décisions humaines (relevé au 19 septembre 2026).

| Lot (label) | Issues | Contrôles | Modèle, coût estimé | Rang |
| --- | --- | --- | --- | --- |
| **A** `lot:parcours-critiques` | #250, #251, #252, #197 | revue de sécurité courte (garde de #250), QA ciblée | Opus ≈ 300 k + ≈ 160 k | **en cours** (19/09) |
| **B** `lot:parcours-restes` | #246, #242, #223 | QA ciblée | Sonnet ≈ 150 k + ≈ 40 k | 2 — après A (mêmes fichiers) |
| **H** `lot:dette-structurelle` | #191 (scinder `runtime-worker.mjs`) | CI et mutations seules | Sonnet ≈ 150 k | 2 — à côté de B ; AVANT D |
| **D** `lot:artefacts` (T3 de #236) | #247, #238, #151, puis mesures #125, #124, #67 | défi C-K avec veille AVANT le brief, revue de sécurité, QA, banc de mesure | Opus ≈ 150 k (défi) + ≈ 600 k en deux sessions + ≈ 300 k | 2 (défi, lecture seule) puis 3 |
| **C** `lot:cles-et-emplacements` | #218, #245 | défi C-K, revue de sécurité, QA | Opus ≈ 150 k + ≈ 350 k + ≈ 210 k | 3 — après B (mêmes écrans) |
| **E** `lot:intermittents-vm` | #243, #165, #179 | aucun contrôle humain : N rejeux datés en CI | Opus ≈ 200 k | 4 |
| **F** `lot:webkit` | #231, #217 | CI trois moteurs | Opus ≈ 250 k | 4 |
| **G** `lot:image-et-v86` | #232 (et la PR #235 en brouillon), #212 | barrière de durabilité du guest, recette | Opus ≈ 200 k | 4 — après D (même image) |
| **I** `lot:isolation-mesures` | #126, #76, #176 | rapport de mesure, aucune PR de produit | Sonnet ≈ 150 k | 5 |
| **J** `lot:applications-tierces` | #210, #248 | à instruire | — | après le jalon 6 |

## Hors lot

Épiques : #236 (se ferme avec le lot D), #195, #26–#28 (jalon 6), #31 (cet index). Décisions et
moyens du mainteneur : **gate humain de #195** (relecture non technique), **#40** (un vrai Safari
macOS).

## Ordre des vagues

**Vague 1** : A (en cours) et la mise à jour des docs. **Vague 2** : B ∥ H ∥ défi C-K du lot D.
**Vague 3** : D (deux sessions) puis C. **Vague 4** : E ∥ F, puis G. **Vague 5** : I, puis J après
le jalon 6. Chaque vague attend l'accord du mainteneur sur son coût.

Source de vérité : [issue d'index #31](https://github.com/pinfada/railsbox-vault/issues/31).
