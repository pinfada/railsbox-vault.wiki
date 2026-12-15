# Glossaire

Les termes tels que le dépôt les emploie. Quand un terme porte une décision, l'ADR est indiqué.

**Coquille (de confiance, puis de produit)** — Le document et le Worker qui possèdent le volume, le bail d'écriture et les clés. Servie avec une CSP stricte (`default-src 'none'`, `script-src 'self' 'wasm-unsafe-eval'`, `worker-src 'self'`, `frame-ancestors 'none'`). Décidée par l'ADR 0002 et l'ADR 0013, elle est **écrite depuis le 7 septembre** (#161, ADR 0028) : `public/index.html` et `public/main.mjs` sont la coquille de produit — jusque-là, ces fichiers ne faisaient que quinze et vingt-huit lignes et ne portaient ni clé, ni port, ni cadre applicatif. Elle déverrouille (ADR 0029), assemble le cycle de vie (ADR 0030) et verrouille (ADR 0031, 0032).

**Worker de confiance** — `public/runtime-worker.mjs` : le Worker que la coquille de produit possède, qui détient les clés pendant tout le déverrouillage, ouvre le backend puis démarre la VM, et que la fermeture propre ou une coupure met à mort. « Le Worker qui détenait les clés est mort », jamais « les clés sont effacées » — c'est le vocabulaire que le dépôt tient (ADR 0021, décision 7 ; ADR 0031). ADR 0028, 0030, 0031.

**Canal privilégié / port restreint** — Deux canaux disjoints du contrat de messages de la coquille (`src/coquille/contrat-de-messages.mjs`), avec chacun son vocabulaire : le **canal privilégié** relie la page de la coquille à son Worker de confiance et porte les gestes qui touchent les clés ; le **port restreint** (`MessagePort`) est transféré une seule fois vers le document applicatif encadré, après vérification du type, de l'origine et de la fenêtre émettrice de son annonce. Un type privilégié présenté sur le port restreint est refusé nommément (`VAULT_COQUILLE_PORT_PRIVILEGIE_REFUSE`). ADR 0028.

**Les dix refus** — Les dix gestes interdits que la fixture hostile (`public/coquille-epreuve/`) essaie contre la coquille de produit, chacun refusé par un code typé, parmi les trente-huit sondes de sa suite de frontière (`tests/browser/coquille-frontiere.spec.mjs`). ADR 0028.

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

**Témoin (de dernière séquence)** — Le voisin `<volume>.temoin` qui date la séquence : il rend détectable le retour arrière PARTIEL du support, et sa séquence est confrontée à celle de la racine à l'ouverture ; à la reprise, il présente le plancher de séquence. Il est écrit APRÈS la racine et sa barrière ; absent, il ne prouve rien ; scellé, il refuse une séquence inventée mais pas une copie authentique rejouée (#142, limite écrite). ADR 0019.

**Racine (de génération)** — Le secteur scellé qui VALIDE une génération dans le journal `<volume>.gen` : séquence, génération, nombre d'entrées, empreinte de la suite, et depuis #19 l'empreinte de la région d'authentification. Deux emplacements alternés ; la racine de plus haute séquence lisible fait autorité, et ce que la charge contient au-delà est écarté sous un code publié. ADR 0014, 0019.

**Instantané (de reprise)** — Le voisin `<volume>.instantane` : l'état de l'émulateur (RAM invitée et delta du rootfs) chiffré sous la clé de volume, lié à la génération validée par ses données associées. Il n'est utilisé que s'il décrit exactement le volume présent ; sinon il est écarté et retiré. Jamais une source de vérité. ADR 0024.

**Étiquette de domaine** — La chaîne qui entre dans les données associées d'un objet scellé et nomme son magasin (`…/v1/bloc` pour un secteur du volume, `…/v1/enregistrement` pour un enregistrement du journal, une autre pour une racine) : c'est elle, et non le rang, qui empêche d'épisser un objet d'un magasin à la place d'un autre (#143). ADR 0016.

**Dossier de revue, registre** — `docs/format-de-volume-v3.md` (la spécification autonome du format, avec ses codes de refus et ce que le format ne protège pas), les vecteurs figés et le vérificateur indépendant, le gabarit de constat et `docs/revue-externe/registre.md`, qui porte chaque constat reçu avec sa sévérité, sa disposition (`corrigé`, `accepté`, `réfuté`) et sa preuve — le numéro de la PR, jamais une empreinte seule, parce que la fusion par rebase réécrit les empreintes. #20.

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

**Verrouiller** — Le geste qui EST la fermeture propre (arrêt de la VM, capture de l'instantané, `close()`, puis `terminate()` du Worker de confiance) suivie d'un rechargement de la coquille. « Verrouiller, c'est atteindre volontairement l'état que la mort du Worker atteint par accident : un seul état, deux chemins. » **Le Worker meurt, l'instantané survit** — depuis le 8 septembre, verrouiller ne retire plus l'instantané de reprise (révision datée de l'ADR 0024 décision 8) : rouvrir coûte l'ordre de la seconde plutôt qu'un boot à froid. Vocabulaire tenu : « le Worker qui détenait les clés est mort », jamais « les clés sont effacées ». ADR 0031.

**Déclencheur (geste, inactivité)** — Ce qui atteint le verrouillage : un bouton « Verrouiller » (le geste), ou un délai d'inactivité de dix minutes que seule l'activité du document de la coquille remet à zéro — ni une barrière du guest, ni un message du cadre applicatif, ni la visibilité de l'onglet. Le délai est réglable par session seulement, jamais rangé sur l'appareil ; c'est un plancher, pas une ponctualité, vérifié à l'horloge au réveil de l'onglet plutôt qu'au réveil de la minuterie. ADR 0031.

**Fins d'onglet** — Ce que les moteurs livrent réellement quand un onglet se ferme, navigue ailleurs, ou revient : `pagehide` (tue le Worker de confiance dès qu'il est vivant, quel que soit `persisted`), `pageshow` (recharge s'il est restauré depuis le bfcache), `freeze`/`resume` (jamais tué, l'échéance est vérifiée au réveil), `beforeunload`/`unload` (jamais branchés). Mesuré par moteur et par canal d'observation, daté du 9 septembre. ADR 0032.

**Bfcache** (back/forward cache) — Le mécanisme par lequel un moteur restaure un document entier depuis un retour arrière au lieu de le recharger. Mesuré : Chromium le fait pour la coquille (y compris `no-cache`) en fenêtre réelle seulement ; Firefox et WebKit ne restaurent rien sous le harnais de mesure de #170. Un document restauré revient par le chemin du verrouillage réussi : la coquille recharge et redevient `verrouille`. ADR 0032, `docs/compatibility.md`.

**Révision datée (d'un ADR)** — La façon dont le dépôt change un fait fondateur d'un ADR accepté sans réécrire le fichier : une note datée, à l'endroit précis qu'elle amende, qui renvoie au nouvel ADR. Exemples : la décision 6 de l'ADR 0020 (l'archive n'emporte pas l'enveloppe) révisée par l'ADR 0027 le 6 septembre ; la décision 8 de l'ADR 0024 (verrouillage retire l'instantané) révisée par l'ADR 0031 le 8 septembre. Un ADR révisé n'est pas réécrit ; sa condition d'abandon, quand elle existe, nomme d'avance ce qui déclencherait la révision.

**Vert par vacuité / vert par reprise** — Deux façons dont un relevé peut mentir en passant au vert. **Vert par vacuité** : une suite qui n'a rien mesuré (un moteur qui n'atteint pas la capacité visée, un scénario ignoré) se déclare plutôt que de passer au vert silencieusement — c'est WebKit `indisponible` plutôt qu'absent, dans toute la matrice de compatibilité. **Vert par reprise** — règle en vigueur **depuis la PR #180 (fusionnée le 10 septembre)** : une épreuve que la CI a dû rejouer pour qu'elle passe n'est pas verte, elle est **tolérée** ; le compte des reprises est publié dans le résumé du run plutôt que masqué (`tools/compter-reprises.mjs`), motivé par le flottement Firefox de #178.

**Gate** — Une condition d'ouverture d'un usage (données sensibles, reprise, résilience, publication). Un gate reste **fermé** tant que sa preuve n'existe pas ; le dire est une règle du dépôt.

**Tranche** — Une issue = une PR, la plus petite tranche verticale qui prouve un résultat, avec sa preuve rouge puis verte.

## Termes apparus depuis septembre 2026

**Parcours de bout en bout** — Le scénario qui sert de boussole depuis décembre : ouvrir un lien, créer le coffre, voir Rails répondre, écrire, fermer l'onglet, rouvrir et retrouver ses données. Suivi étape par étape et chronométré dans #347.

**Barre de coffre** — La barre fixe au-dessus de l'application : état du coffre, « Sauvegarder », « Verrouiller » et le menu « Coffre ». ADR 0043.

**Magasin d'artefacts** — Le rangement local, dans l'origine de confiance, des morceaux de l'application (disque système, paquet), chacun sous son empreinte et par tranches de 8 Mio. Il évite de retélécharger à chaque démarrage et cède toujours la place au volume. ADR 0044.

**Descripteur (servi, scellé)** — Le fichier `application.json` qui nomme les artefacts d'une application et leurs empreintes. Le **descripteur scellé** est la dernière version vérifiée, rangée sous un sceau HMAC dérivé de la clé du coffre, qui permet de démarrer hors connexion. ADR 0046.

**Réserve** — La copie de l'arbre publié de la coquille que son Service Worker sert hors connexion. ADR 0048.

**Téléchargement anticipé** — Le préchargement des artefacts pendant que la personne remplit les premiers écrans, dans un Worker qui ne détient aucune clé. ADR 0053.

**Instantané distribué (pré-démarré)** — Un état de machine déjà démarrée, public, livré avec l'application pour éviter le boot à froid de la première ouverture. À ne pas confondre avec l'**instantané privé**, capturé chiffré depuis le coffre de la personne. ADR 0058, ADR 0024.

**Capture au repos** — La prise d'un instantané privé pendant que l'application est inactive, pour qu'une fermeture directe de l'onglet rouvre en quelques secondes au lieu d'un boot à froid (PR #427).

**Distribution signée** — Une distribution dont le descripteur est attesté par Sigstore depuis le workflow de l'éditeur, sans clé à garder. La coquille épingle l'**éditeur** (dépôt, workflow, étiquette) et refuse une version inférieure au **plancher** signé. ADR 0059.

**« Ouvrir dans un coffre »** — Le lien `#ouvrir=github.com/<owner>/<repo>` qui désigne une distribution signée, et le workflow du même nom chez l'éditeur. ADR 0059.

**Le coffre est l'hébergeur** — Le principe selon lequel le coffre fournit à l'application ce qu'un hébergeur Rails fournirait (base, cache, jobs, courrier, stockage), sur des adaptateurs locaux. ADR 0057.

**Volume v5 / secteurs blancs** — Le format de volume optionnel où un secteur jamais écrit est déclaré blanc par une carte authentifiée au lieu d'être scellé un à un, ce qui accélère la création du disque. Le format par défaut reste v4. ADR 0064.

**Scène** — La direction visuelle de la coquille depuis le 27 novembre : sombre, pétrole et laiton. ADR 0051.
