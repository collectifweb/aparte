# Invariants du code macOS

Déplacé tel quel du `CLAUDE.md` le 12 décembre 2026, pour l'alléger : ces
règles ne servent qu'en touchant au portage macOS (`macos_*.py`,
`model_download.py`, `recovery.py`, et les chemins Darwin de `desktop.py`,
`audio.py`, `config.py` et `update.py`). Elles restent des invariants : les
relire avant d'y toucher. Le `CLAUDE.md` n'en garde qu'un résumé et ce renvoi.

## Serveur et processus résident

- **Sur Darwin, aucune route POST ne réalise d'effet système.**
  `_DARWIN_DISABLED_POST_ROUTES` (`desktop.py`) rend 404 `/api/paste`, `/api/copy`
  et `/api/update/apply` quand `is_macos()` — le serveur résident détient des
  permissions TCC qu'un navigateur n'a pas, une route qui les emploie serait un
  proxy de privilèges. Le critère est **« effet système déclenché par HTTP »**,
  pas « permission TCC » : toute route POST future à effet système (insertion,
  presse-papiers, commande, réglage système) doit rejoindre cet ensemble. Le garde
  est un test de route explicite dans `do_POST`, **après** l'Origin-check. Les
  actions natives Mac passent par la CLI, le raccourci in-process ou le tray.
  (M3, `docs/plan-portage-macos-m3.md`.)
- **Sur macOS, la capture active de la bascule vit en mémoire du serveur**
  (`macos_recording.py`, `RecordingController`), pas dans `session.py` (arecord,
  `/proc` — Linux only). Trois garde-fous que M5 ne doit pas casser : son
  `recording_lock` est **distinct** d'`inference_lock` (les mélanger bloque
  l'aperçu au fil de la parole) ; son `transcribe_fn` transcrit **en local** sous
  `inference_lock`, jamais par un appel HTTP à soi-même ; le module importe `cli`
  **paresseusement** (dans le worker), car `desktop → macos_recording → cli →
  desktop` cyclerait à l'import. Le contrôleur n'est **déclenché par aucune route
  HTTP** (invariant Darwin ci-dessus) : seul `GET /api/recording-state`, en lecture
  seule, l'observe ; son vrai déclencheur est le raccourci in-process (M5).
  Durcissement du 24/07 (contre-expertise) : le worker **polit** le texte brut via
  `polish_for_delivery` (partagé avec la CLI) avant de le livrer — le retirer livre
  du texte sans typographie française sur le chemin macOS principal ; le polissage
  vit dans le worker, **jamais** dans `transcribe_fn`/`_transcribe_capture`, qui
  reste une primitive de transcription pure. Chaque capture possède sa capsule
  (`_Capture`) et un callback en fermeture : un callback tardif ou un stream mal
  fermé ne peut pas contaminer la capture suivante (donc `_close_stream` reste
  best-effort). (M4, `docs/plan-portage-macos-m4.md` ;
  durcissement `docs/plan-portage-macos-m4-durcissement.md`.)
- **Sur macOS, le raccourci clavier global déclenche l'enregistrement
  in-process** (`macos_hotkey.py`, `macos_runloop.py`, M5). Les garde-fous :
  - **Une seule run loop AppKit sur le fil principal** ; le serveur HTTP passe sur
    un fil daemon (comme sous le tray GTK). `RegisterEventHotKey` (API Carbon, sans
    permission « Surveillance de l'entrée ») n'existe que si une run loop vivante
    lui livre ses événements, et `NSApplication` doit exister **avant**
    l'inscription — d'où le point d'accroche `on_ready()`, appelé une fois la
    boucle vivante, où l'inscription se fait (jamais avant).
  - **Le callback Carbon ne bloque jamais la run loop** : `HotkeyDispatcher`
    répartit **hors run loop** sur un **worker unique** et **filtre les répétitions
    à l'arrivée** de l'événement (horodatage sous son verrou, décision avant de
    réveiller le worker), **jamais à l'exécution**. Un fil par appui avait un vrai
    bug : `toggle()` garde son verrou pendant l'I/O de démarrage, donc un
    double-appui pouvait **arrêter l'enregistrement que le premier venait de
    lancer**. Ne pas y revenir ; une file de capacité 1 ne corrige pas non plus.
  - **`run_desktop()` possède le contrôleur** (rendu par
    `handler_factory(return_controller=True)`) : il câble le déclencheur et appelle
    `shutdown()`. Le handler HTTP ne fait qu'**observer** (`_recording_controller`,
    `hotkey_state`).
  - **Démontage : conserver avant de quitter.** `controller.shutdown()` ferme
    la capture et garantit une copie privée avant de laisser le tray, le
    raccourci, le dispatcher et le serveur se fermer. Si la sauvegarde échoue,
    le menu reste vivant pour réessayer ; une transcription bloquée déjà
    sauvegardée ne bloque pas la sortie. Aucun collage tardif après validation
    de la fermeture. Un arrêt forcé pendant la capture en RAM reste destructeur.
    `server.shutdown()` ne s'appelle jamais depuis le fil qui sert les requêtes.
  - **`Settings.hotkey` reste hors `EDITABLE_FIELDS` HTTP, dans `DEFAULT_CONFIG`.**
    Vide = aucun raccourci. Le menu natif « Configurer le raccourci… » inscrit
    puis sauvegarde la combinaison et garde l'ancienne si l'opération échoue.
    Une modification par la CLI/fichier exige encore un redémarrage. Format
    d'entrée `ctrl+opt+d`, sortie `⌃⌥D`. Un seul backend Carbon par processus
    conserve son callback et attribue des identifiants distincts ; les événements
    étrangers retournent `eventNotHandledErr`.
  - **L'état du raccourci s'observe, il ne déclenche aucun effet système** :
    `GET /api/hotkey-state` (lecture seule, autorisée sur Darwin) rend
    `{registered, configured_key, status, error}`. `serve_macos` **publie** cet état
    (`HotkeyState`) sur la classe du handler ; `doctor` le lit **in-process** (le
    handler le passe à `collect_diagnostics`), le `doctor` CLI l'auto-requête
    (borné 0,5 s) sinon repli statique lu dans la config. Le check `hotkey` a un
    **`detail` dynamique sans clé i18n** (le panneau web ne voit que des détails
    neutres — combi / OSStatus / commande ; la phrase de repli est CLI seule) et
    n'est **jamais essentiel**. Échec d'inscription au démarrage → notification
    `critical`, **serveur vivant**. (M5, `docs/plan-portage-macos-m5.md`.)
  - **`registered: true` veut dire « macOS a accepté l'inscription », jamais « le
    raccourci fonctionne ».** Mesuré en M8 sur Big Sur : `RegisterEventHotKey`
    accepte ⌘Espace que Spotlight détient, **et** accepte la même combinaison
    demandée par un second processus Aparté. Aucun OSStatus dans les deux cas. Un
    raccourci mort est donc indistinguable d'un raccourci vivant, et le chemin
    « échec → notification `critical` » garde une porte que macOS n'ouvre pas : il
    reste juste, il est inatteignable. Ne pas coder de vérification passive
    là-contre — il faudrait observer un vrai appui.
- **Sur macOS, l'icône de barre de menus tient la boucle** (`macos_tray.py`, M6).
  C'est le correctif du défaut d'usage de M8 : rien n'indiquait que le micro était
  ouvert. Les garde-fous :
  - **`rumps` devient la boucle quand un tray existe.** `rumps.App.run()` appelle
    `AppHelper.runEventLoop()` — exactement ce que fait `_appkit_run_loop`, et il n'y
    a qu'un fil principal. `MacTray.run_loop(on_ready, on_quit)` est donc le
    remplaçant direct du point d'injection de M5 ; `serve_macos` garde tout le reste
    (raccourci, état publié, démontage ordonné) et retombe sur `_appkit_run_loop`
    quand il n'y a pas d'icône.
  - **`quit_button=None` est obligatoire.** Sinon rumps ajoute son propre « Quit »,
    câblé sur `quit_application()` → `NSApplication.terminate_`, **qui ne revient
    jamais de `run()`** : le `finally` de `serve_macos` ne s'exécuterait pas. D'où un
    démontage **idempotent** (drapeau + `RLock`, chaque étape dans son `try`) passé à
    la boucle et appelé par « Quitter » **avant** de terminer.
  - **`recording_snapshot()` se lit sans verrou.** `RecordingController._lock` est
    tenu pendant `ensure_microphone_access()` — jusqu'à 30 s de fenêtre TCC — et le
    tray sonde depuis le fil principal : une lecture verrouillée figerait la barre de
    menus au pire moment. La cohérence tient à l'**ordre d'écriture** (`_started_at`
    posé avant `RECORDING`, effacé après `PROCESSING`) et à l'atomicité des lectures
    d'attributs. Ne pas y ajouter un état qui devrait être cohérent avec un autre.
    Même raison pour `controller.shutdown(timeout=2.0)`, borné au démontage.
  - **Le tray observe, il ne pilote pas.** Aucun article ne démarre ni n'arrête une
    dictée : c'est le raccourci in-process qui le fait, comme l'exige l'invariant
    Darwin (aucun effet système déclenché de l'extérieur du processus).
  - **La mise à jour du menu ne relance rien.** `os.execv` relancerait
    l'interpréteur, pas l'application responsable vue par TCC — question M7. D'où
    `_INSTALLED_PENDING_RESTART` dans `update.py` : drapeau **local au processus**,
    armé sur `DONE_MARKER`, qui fait rendre `restart_required` à `check_update()`
    **avant** git et avant le réseau — sans lui, `__version__` reste périmé et la même
    version serait reproposée indéfiniment. Le panneau web n'offre pas le bouton là
    où la route est refusée (`can_apply`), il renvoie à l'icône.
  - **Le check `doctor` s'appelle `menubar`, pas `tray`** : `tray` est celui du
    panneau GTK Linux et porte déjà `check.tray.detail` (PyGObject), qui écraserait un
    détail macOS. `detail` dynamique donc **sans clé i18n**, jamais essentiel.
  - **Le fait « l'icône existe » vit dans la mémoire du serveur**
    (`macos_tray._BUILD_OUTCOME`, local au processus). Le `doctor` CLI tourne **à
    côté** : il doit demander, par `GET /api/tray-state` (lecture seule, autorisée sur
    Darwin), et retombe sur ce qui est installé si personne ne répond. Sans cette
    question, il affichait « missing Menu-bar icon · start Aparté » **pendant que
    l'icône était dans la barre** — vu à la première validation native de M6, et
    exactement le défaut que M5 avait déjà corrigé pour le raccourci. Le panneau web
    ne demande jamais : il est servi par le processus qui a construit l'icône.
  - **Sous rumps, un SIGINT tue le processus net** — observé le 25/07 sur le Mac de
    validation : aucun `KeyboardInterrupt`, aucun démontage, exactement comme sous
    `_appkit_run_loop`. La contre-expertise supposait l'inverse (rumps réinstalle
    SIGINT par `installMachInterrupt()`, donc la main reviendrait) ; c'est faux. Sans
    dégât — tout est en mémoire — mais la **seule** sortie qui démonte est
    « Quitter ».
  - **Le démontage s'annonce** : « Stopping desktop server. » est imprimé en tête de
    `teardown()`, jamais sur la branche `KeyboardInterrupt`. Sans cette ligne,
    « Quitter a tout démonté » et « le processus est mort » sont indistinguables — ni
    processus survivant, ni port pris, dans les deux cas. La validation native de M6
    s'y est cassé les dents avant de la déplacer.
    (M6, `docs/plan-portage-macos-m6.md` ; journaux
    `.claude/mac-validation/journaux/m6-etape*.log`.)
- **Le micro macOS se demande explicitement, sinon on enregistre du silence.**
  Ouvrir un flux PortAudio **ne déclenche aucune fenêtre TCC** : le flux s'ouvre
  « sans erreur » pendant que le statut reste `not_determined`, et la capture ne
  contient que du silence — sur un Mac neuf, la première dictée ressemblait à une
  application cassée (M8). Seul AVFoundation demande. `ensure_microphone_access()`
  (`audio.py`) garde les **deux seuls** chemins de capture — `_record_wav_sounddevice`
  (CLI) et `_start_locked` (raccourci) — et **attend** la réponse, car elle arrive
  de façon asynchrone et repartir aussitôt capterait précisément ce silence. Un
  refus lève plutôt que de livrer du vide ; un sondage qui ne sait pas répondre
  (`"unknown"`) ne bloque **jamais** une dictée. Corollaire : une dictée dans le
  navigateur n'accorde le micro qu'à **Safari**, jamais à Aparté — le plan M8 le
  supposait et se trompait.
- **Le pont Carbon déclare toutes ses signatures ctypes.** Sans `restype` ni
  `argtypes`, ctypes suppose des entiers 32 bits : `GetApplicationEventTarget`
  rendait un pointeur amputé de sa moitié haute (`0x00007ffc9f816590` lu
  `-0x607e9a70`) et Carbon plantait dessus — `Segmentation fault` à la toute
  première exécution native (M8). `ItemCount` et `ByteCount` sont des
  `unsigned long` **64 bits**, pas des `UInt32`. Les classes de structures se
  construisent **une seule fois** : ctypes rapproche un argument de son `argtype`
  par identité de classe, donc une classe reconstruite à chaque appel serait
  rejetée par la signature déclarée pour elle.
- **Sur macOS le bip est le seul retour qui existe** (`_DEFAULT_BEEP = is_macos()`
  dans `config.py`) : pas d'icône de barre de menus avant M6, et une application
  « accessory » n'affiche rien. En M8, le testeur a cru que son appui n'avait rien
  fait, a réappuyé, et a arrêté l'enregistrement que le premier venait de lancer —
  alors que le filtre anti-répétition marchait parfaitement. Sous Linux l'icône du
  panneau fait déjà le travail, donc le défaut y reste à faux.

## Installation macOS (M7, `macos_desktop.py`)

Plan : `docs/plan-portage-macos-m7.md`. Ce qui suit est établi ; ce qui attend
encore la mesure est nommé comme tel à la fin.

- **Distribution par une formula Homebrew, jamais un cask.** Homebrew a supprimé
  `--no-quarantine` (5.1, mars 2026) et **retire tous les casks qui échouent au
  contrôle Gatekeeper le 1er septembre 2026** — leur audit exige signature *et*
  notarisation. Un cask non signé installe une application que macOS annonce
  comme endommagée. Les formulas ne sont pas concernées. Ne pas rouvrir sans un
  fait nouveau daté.
- **La `.app` est construite sur la machine de l'utilisateur, jamais
  téléchargée.** C'est ce qui la garde hors de la quarantaine : l'attribut est
  posé par ce qui télécharge, et il n'y a rien à télécharger. Corollaire :
  aucun compte Apple prévu pour cette hypothèse de distribution locale. La CI
  macOS et une preuve interactive des autorisations restent nécessaires.
- **L'exécutable principal du bundle est un Mach-O, jamais un script.** Apple
  DTS (thread 678819) : *« TCC expects its bundled clients … to use a native main
  executable. … If your product uses a script as its main executable, you're
  likely to encounter TCC problems. »* C'est tout le bénéfice du lot qui en
  dépend — sans bundle valide, les fenêtres continuent de dire « Terminal ».
- **Le bundle ne change pas d'une version d'Aparté à l'autre.** Une signature
  ad-hoc n'a pas d'identité d'équipe : l'exigence TCC est attachée au `cdhash`.
  Un bundle qui change fait oublier les autorisations à macOS **en laissant la
  case cochée** dans les Réglages Système — la panne est donc silencieuse. Donc :
  ni la version d'Aparté, ni le code Python, ni un chemin qui bouge n'entrent
  dedans, et le lanceur nomme l'interpréteur par le chemin `opt` que Homebrew
  garde stable (jamais `Cellar`, qui disparaît au premier `brew upgrade`). Le
  lanceur porte sa **propre** version, fixe. Un test compare deux constructions
  faites sous deux `__version__` différents.
- **La compilation du C généré fait partie des tests.** La première version
  appelait `snprintf` sans `<stdio.h>` : un avertissement sous `gcc`, une
  **erreur** sous un `clang` récent — l'installation aurait échoué sur tout Mac à
  jour, et aucun test de chaîne ne l'aurait vu.
- **`CFBundleIdentifier` (`ca.collectifweb.aparte`) est définitif.** Le changer
  après diffusion créerait une seconde application aux yeux de macOS, et
  l'utilisateur devrait tout réautoriser sans comprendre pourquoi.
- **`codesign` est un prérequis dur**, jamais best-effort : un bundle mal signé
  présenté comme installé est pire que pas d'installation, et Apple Silicon
  refuse d'exécuter du code natif non signé.
- **La `.app` vit dans `~/Applications`, hors du préfixe Homebrew.** Dedans,
  `brew upgrade` la reconstruirait — donc un nouveau `cdhash` à chaque version.
  Le prix, assumé : `brew uninstall` la laisse en place, d'où `aparte
  uninstall-app` et sa mention dans les caveats.
- **Le `post_install` d'une formula ne peut pas créer le bundle** : les blocs
  d'installation sont sandboxés et `HOME` y est remplacé par un répertoire
  temporaire. D'où un parcours à **deux commandes** (`brew install`, puis
  `aparte install-app --open`) et non « installer → ouvrir ». Écrit tel quel dans
  la doc plutôt qu'arrondi.
- **Un LaunchAgent lance `/usr/bin/open`, jamais le lanceur directement** :
  exécuter le lanceur ferait de `launchd` le processus responsable et
  l'attribution TCC repartirait à zéro. `RunAtLoad` seul, **pas de `KeepAlive`**
  (le job sort tout de suite, il serait relancé en boucle), chemins absolus —
  `launchd` ne fait pas d'expansion, donc jamais de `~`.
- **Le modèle se télécharge à vue, et c'est l'application qui le déclenche**
  (`model_download.py`, M7f). Une route qui tirerait 500 Mo serait un effet
  système déclenchable depuis un navigateur — même critère que le reste de
  l'invariant Darwin. `GET /api/model-state` **observe** seulement, et rend 404
  tant que rien n'a été lancé dans ce processus. Trois règles :
  - **La progression somme tous les blocs du dépôt exact, pas seulement les
    `.incomplete`.** `huggingface_hub` télécharge dans `<sha>.incomplete` puis
    renomme : ne compter que les incomplets ferait **reculer** la barre à chaque
    fichier terminé.
  - **Taille totale inconnue = pas de pourcentage.** La barre passe en
    indéterminée et perd son `aria-valuenow` ; ce qui reste vrai, le nombre de
    mégaoctets arrivés, s'affiche quand même. Sous `prefers-reduced-motion` le
    fragment glissant **disparaît** au lieu de s'immobiliser : arrêté, il se
    lirait « 30 % téléchargés ».
  - **Déclenché sur Darwin seulement.** Sous Linux l'installation est un clone
    dont le README explique déjà cette récupération unique ; télécharger 500 Mo
    au lancement y serait un changement de comportement.
  Le fait vit dans la mémoire du processus qui télécharge, comme
  `macos_tray._BUILD_OUTCOME` : le `doctor` qui tourne à côté garde `model_ready`,
  lu sur le cache, comme vérité persistante.
- **Une installation Homebrew n'est pas un clone, et `update.py` le sait**
  (état `brew`, M7e). Sans lui, le menu répondait « Aparté ne tourne pas depuis
  un dépôt git » à quelqu'un qui avait installé exactement comme on le lui avait
  dit. La détection lit le chemin du module (`…/Cellar/<formule>/<version>/…`),
  pas la sortie de `brew` : prouvable sans Mac, et aucun processus ouvert à
  chaque vérification. L'état **s'ajoute** à `manual`, il ne le remplace pas — un
  clone garde son chemin, sous Linux comme sur le Mac d'un testeur — et
  `apply_update()` refuse de bouger des fichiers qui appartiennent à Homebrew.
- **Ce que M7-0 doit encore trancher, et qu'on ne devine pas** : `execv` contre
  processus enfant surveillé pour le lanceur, et signature ad-hoc contre
  certificat local auto-signé. Les deux se mesurent
  (`.claude/mac-validation/m7/`), comme M8 a mesuré le nombre d'événements par
  appui plutôt que de le supposer. **Tant que M7-0 n'a pas répondu, les lots M7c
  à M7h ne s'écrivent pas.** La demande explicite du 19 septembre autorise les
  correctifs du prototype et la CI ; elle ne tranche pas le lanceur, la signature
  finale, la formula ni le démarrage à la connexion.

## Fiabilisation du 19 septembre 2026

État actuel : [tasks/fiabilisation-macos.md](../tasks/fiabilisation-macos.md).
L'audit est un instantané historique ; ce suivi distingue les corrections
exécutées sous Linux de ce qui exige encore un vrai Mac.

- `recovery.save_and_claim()` publie **et verrouille** la capture avant toute
  inférence native. Garder le verrou jusqu'à la livraison évite qu'une suppression
  concurrente efface la seule copie. Sauver le brut avant polissage ; supprimer
  après livraison réussie seulement. Le retry conserve sa source jusqu'à
  suppression explicite/expiration, même si la réponse HTTP est perdue.
- Captures de secours : fichiers privés, durée d'une heure, nettoyage périodique
  quand le serveur tourne ou à la prochaine utilisation. Aucun minuteur ne tourne
  après l'arrêt du processus. Historique temporaire Mac : fichier privé de 24 h,
  nettoyé à la prochaine lecture/écriture, pas de promesse de RAM ou de logout.
- Le cache modèle n'est prêt qu'avec les fichiers requis non vides du dépôt et
  de la révision exacts. Ce n'est pas une vérification de leur contenu. La capture
  native attend la préparation ; le navigateur observe, son inférence
  faster-whisper Mac utilise exclusivement le snapshot local vérifié. Changer le
  modèle exige de le préparer depuis le menu natif. Le sondage reprend après une
  erreur réseau transitoire ; aucun pourcentage sans taille totale connue.
- L'interface Mac utilise le presse-papiers du navigateur au clic. Aucune route
  native de collage/copie n'est réactivée. La langue des menus vient de Foundation,
  l'insertion Unicode compte les unités UTF-16 et garde les paires de surrogates.
- Installation du prototype : signature vérifiée avant et après publication,
  verrou interprocessus, construction sur le volume de destination, ancienne
  application conservée puis restaurée en cas d'erreur. Si la restauration échoue,
  ne jamais effacer la sauvegarde. Les ressources FR/EN sont toutes présentes,
  indépendantes de la locale de construction. Une première reconstruction de
  l'ancien bundle peut changer son empreinte et demander `--force` + réautorisation.
