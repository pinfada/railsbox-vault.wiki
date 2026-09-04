# Glossaire

Les termes tels que le dépôt les emploie. Quand un terme porte une décision, l'ADR est indiqué.

**Coquille (de confiance)** — Le document et le Worker qui possèdent le volume, le bail d'écriture et, plus tard, les clés. Servie avec une CSP stricte (`default-src 'none'`, `script-src 'self' 'wasm-unsafe-eval'`, `worker-src 'self'`, `frame-ancestors 'none'`). ADR 0002, 0013.

**Origine applicative** — L'origine distincte sur laquelle vit le document de l'application Rails, dans une iframe `sandbox`. Le navigateur cloisonne son OPFS, ses verrous et ses cookies de ceux de la coquille : c'est une frontière, pas une convention. ADR 0002.

**Runtime (v86)** — L'émulateur x86 qui fait tourner le guest Linux/Rails dans un Worker. Épinglé par empreinte, jamais reconstruit ; ses lacunes (FLUSH CACHE ignoré, boucle d'ordonnancement) sont corrigées par des ponts posés à l'exécution. ADR 0003, 0013.

**Guest** — Le système Linux i386 émulé, avec Ruby, Rails et SQLite (image de référence). Son disque applicatif est un volume de blocs adossé à OPFS.

**Backend de blocs** — L'adaptateur entre les lectures/écritures de disque du guest et le support (OPFS en production, mémoire dans les bancs). Journal de blocs, géométrie, injection de fautes déterministe.

**Barrière (de durabilité)** — Le `flush` que le guest émet et que le backend acquitte après que le support a réellement écrit. **SEC-DURABLE-001** : une écriture acquittée par une barrière est durable. ADR 0003.

**Génération** — L'ensemble des écritures entre deux barrières acquittées ; l'acquittement est le point de validation. Une génération **récupérable** (#16, ADR 0014 en cours) est celle qu'un volume rouvert après coupure présente en entier, ou pas du tout — jamais mélangée.

**Volume** — Le fichier OPFS de blocs d'une application, identifié par son **manifeste**.

**Manifeste (voisin)** — Le fichier JSON qui lie format, runtime, application et géométrie d'un volume, inscrit **en dernier** après relecture et exigé à l'ouverture en écriture (**SEC-UPDATE-001**). Format v2 depuis #13 (`runtime.minWriter`). ADR 0007, 0009, 0011.

**Ouvreur unique** — `openVolumeForWrite` : le seul chemin qui ouvre en écriture un volume identifié. Un volume anonyme n'est ouvrable que par le chemin qui va l'identifier (préparation, restauration, migration). ADR 0009.

**Archive** — Le conteneur d'export : marqueur `RBVAULT1`, en-tête JSON, contenu intégral, empreinte SHA-256 croisée avec le manifeste. Vérifiable avant toute mutation ; prouve l'intégrité, pas l'authenticité. ADR 0008.

**Migration** — Le passage d'un format de manifeste au suivant, exigeant une preuve de sauvegarde, reprenant depuis un journal voisin, refusant le downgrade. ADR 0011.

**Témoin (de dernière séquence)** — Le voisin `<volume>.temoin` qui date la séquence : il rend détectable le retour arrière PARTIEL du support, et sa séquence est confrontée à celle de la racine à l'ouverture ; à la reprise, il présente le plancher de séquence. ADR 0019.

**Enveloppe (de clé)** — Le quatrième voisin `<volume>.cles` dans l'origine de confiance : deux pages alternées, jusqu'à huit emplacements portant chacun la clé de volume enveloppée sous AES-256-GCM avec son identité en données associées — jamais `AES-KW`. Créer, ouvrir, ajouter, remplacer et révoquer sont atomiques ; le fichier de volume reste identique à l'octet après chaque rotation ; une clé révoquée et une clé inconnue rendent le même refus. ADR 0020.

**DEK / KEK** — La DEK est la clé aléatoire du volume, celle qui scelle ; la KEK est la clé de déverrouillage qui l'enveloppe, dérivée d'un geste — et rien d'autre ne descend d'elle. Les séparer est l'objet de #21. ADR 0020, 0021.

**Dérivateur** — L'objet à deux membres de l'ADR 0021 (`type`, `deriver`) qui rend une KEK `CryptoKey` **non extractible** à partir d'un geste. Deux types à contrat commun : `phrase`, par Argon2id RFC 9106 calculé par un artefact WebAssembly vendu dans le dépôt ; `webauthn-prf`, par l'extension `prf`. Les deux étirent leur matériau par HKDF-SHA-256 dont l'info lie volume, emplacement et version.

**Emplacement** — Une case de l'enveloppe portant la DEK enveloppée sous une KEK, avec ses paramètres publics et son sel (16 octets pour une phrase, 32 pour une passkey). Une révocation retire l'emplacement. ADR 0020, 0021.

**Épinglage (v86)** — L'ensemble v86 (octets, manifeste `vendor/v86/MANIFEST.json`, licences) épinglé par empreintes SHA-256 et changé **d'un bloc** à chaque montée de version : `npm run vm:fetch` les remplace ensemble, `npm run vm:check` échoue si l'un ne correspond plus. ADR 0003, 0023.

**Bail d'écriture** — Le verrou qui garantit un écrivain unique par volume entre onglets et Workers (#8).

**Budget de stockage** — Les diagnostics quota / persistance / espace ; aucune suppression automatique ; conduite quand `persist()` est refusé. ADR 0006.

**Injecteur d'arrêts** — L'instrument de #15 : d'une graine, une séquence déterministe de coupures (arrêt du chemin d'E/S avec mort réelle du Worker, écriture déchirée, coupure avant barrière). Jamais actif hors harnais.

**Oracle (de classement)** — Le juge de #15 : après réouverture, chaque bloc est `ancien`, `nouveau`, `déchiré` ou `corrompu` ; le volume est `ancien`, `nouveau`, `mélange` ou `corrompu`. Il refuse le succès silencieux et exige un journal.

**Boucle d'ordonnancement** — Le `scheduler.postTask` fourni par Vault (sur `MessageChannel`), toujours posé dans les Workers avant l'import de v86 ; fait battre le runtime sur les trois moteurs sous la CSP servie. ADR 0013.

**Gate** — Une condition d'ouverture d'un usage (données sensibles, reprise, résilience, publication). Un gate reste **fermé** tant que sa preuve n'existe pas ; le dire est une règle du dépôt.

**Tranche** — Une issue = une PR, la plus petite tranche verticale qui prouve un résultat, avec sa preuve rouge puis verte.
