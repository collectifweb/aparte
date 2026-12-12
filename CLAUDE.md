# CLAUDE.md — Aparté

## Ce qu'est le projet

Application de dictée vocale pour Linux, locale et privée : rien ne sort de la
machine. Elle capte le micro, transcrit avec Whisper, met le texte en forme,
puis l'insère dans l'application active : en ligne de commande, par un
raccourci clavier global, ou depuis une petite interface web locale.

**Positionnement, qui tranche tous les arbitrages : Linux d'abord, français
d'abord.** C'est la seule application de dictée qui soigne vraiment la
typographie française. Une fonctionnalité qui sert le français ou l'intégration
Linux passe devant une fonctionnalité générique.

Projet indépendant, sans lien avec [Murmure](https://github.com/Kieirra/murmure)
(dictée en Rust/Tauri, moteur Parakeet) ni avec Wispr Flow.

## Pile

- **Python 3.10+**, sans cadriciel. Paquet dans `src/aparte/`.
- **Transcription** : `faster-whisper` d'abord, puis `openai-whisper`, puis
  `whisper.cpp`. Repli automatique GPU → CPU quand CUDA est inutilisable.
- **Mise en forme** : `polish.py`, heuristique locale par défaut, ou Ollama.
- **Interface** : `desktop.py` sert `127.0.0.1:8765` et les fichiers statiques
  de `src/aparte/assets/`, HTML/CSS/JS écrits à la main. **Aucune étape de
  compilation, aucune bibliothèque** : contrainte à garder, elle rend le projet
  contribuable sans chaîne de construction.
- **Config** : `~/.config/aparte/config.json`, variables `APARTE_*`.

## Avant de toucher à quoi que ce soit de visible

Lire d'abord les deux fichiers qui font autorité :

- **[PRODUCT.md](PRODUCT.md)** : qui s'en sert, ce que le produit promet, la
  personnalité, les anti-références, les cinq principes de conception, et
  l'accessibilité engagée (contrastes AA, vérifiés par calcul).
- **[DESIGN.md](DESIGN.md)** : le système visuel (jetons OKLCH des deux thèmes,
  échelles, composants de référence, règles nommées, à faire et à éviter).
  `.impeccable/design.json` porte les rampes tonales et les extraits HTML/CSS de
  chaque composant.

Les trois règles qui tranchent le plus souvent :

- **Le projecteur.** Un seul aplat saturé : le bouton d'enregistrement, et
  seulement micro ouvert. C'est ce qui rend l'état lisible du coin de l'œil.
- **Les deux voix.** La sérif est réservée au texte dicté (l'éditeur), le
  châssis reste en sans-serif système.
- **Le calcul.** Aucune couleur sans contraste calculé contre les fonds où elle
  sera posée. Seuil 4,5:1, y compris à 12 px et sur un aplat.

## Mesurer une transcription

**Fixer la langue des deux côtés, sinon on mesure la détection de langue.**
Même fichier, même processus : **0,26 s avec `language="fr"`, 7,42 s avec
`language=None`.** Sans langue imposée, Whisper détecte, se trompe sur un audio
pauvre et déroule du texte dans une autre langue. Le 22/07, une comparaison où
seul le processus de contrôle forçait le français a fait conclure la délégation
« cinq fois plus lente » ; elle est six fois plus rapide.

**La première requête paie le chargement du modèle** (environ 8 à 10 s à froid,
0,24 s ensuite) : toujours chauffer avant de chronométrer.

## Lancer les tests

Pas de `.venv` ni de `pytest` sur cette machine. Les tests sont en `unittest` :

```bash
python3 scripts/run-tests.py
```

Ce lanceur isole configuration, données et caches avant tout import, puis
exécute `PYTHONPATH=src python3 -m unittest discover -s tests -t tests`. Le
`-t tests` est nécessaire : `tests/` n'a pas de `__init__.py`, et sans lui la
découverte échoue (« Start directory is not importable »).

Trois pièges déjà arrivés (détail :
[docs/invariants-detail.md](docs/invariants-detail.md) § Pièges des tests) :

- Un test qui passe par `current_settings()` pose `APARTE_CONFIG` sur un
  fichier temporaire, pas seulement `APARTE_RUNTIME_DIR`. Sinon il lit la vraie
  configuration et peut écrire dans le vrai historique de dictées
  (`HistoryEndpointTest`, le 22/07).
- Un test qui appelle `install_desktop_entry()` isole `XDG_DATA_HOME` **et**
  `XDG_CONFIG_HOME` : `remove_legacy_entries()` atteint `~/.config/autostart` et
  supprimerait en silence un vrai `murmur.desktop` (vu le 23/07, M0).
- **Piège M4** : un chemin natif macOS qui appelle le vrai `notify()` importe
  `gi`, qui échoue ici et laisse le module cassé pour les tests suivants
  (erreurs en cascade, visibles seulement en suite). Remplacer par des faux, au
  niveau du module dans le `setUp`, `notify`, `deliver_transcript` **et**
  `polish_for_delivery`, comme `test_macos_recording.py`. Vu le 24/07.

## Invariants à ne pas casser

Chaque règle en bref. Le texte complet (raisonnement, mesures, incidents) est
dans [docs/invariants-detail.md](docs/invariants-detail.md) ; le portage macOS
a les siens dans [docs/invariants-macos.md](docs/invariants-macos.md).

### Reprise depuis l'ancien nom (Murmur → Aparté)

Ces garde-fous protègent les postes déjà installés : les retirer les casse sans
bruit.

- `migrate_legacy_config()` déplace `~/.config/murmur/config.json` au premier
  lancement, **seulement** si rien n'existe à la nouvelle adresse.
- `get_env()` lit `APARTE_*`, puis `MURMUR_*`.
- La commande `murmur` reste dans `[project.scripts]`, dépréciée, pour les
  raccourcis liés à l'ancien binaire.
- `install_hotkey()` reconnaît un raccourci d'avant le renommage et réutilise
  son emplacement et sa touche, sans doublon.
- `remove_legacy_entries()` retire l'ancien lanceur, l'ancienne icône et
  l'ancienne entrée de démarrage ; sinon deux icônes au menu et deux serveurs
  qui se disputent le port.

### Icônes SVG

Le commentaire d'un SVG va **dans** la balise racine, jamais au-dessus :
`gdk-pixbuf` cherche `<svg` dans les 256 premiers octets, sinon l'icône est vide
(arrivé à `aparte-tray.svg`). Gardé par
`test_every_svg_declares_its_format_within_the_sniff_window`.

### Hallucinations de Whisper

- `hallucinations.py` retire les génériques de sous-titrage que Whisper invente
  sur du silence (« Sous-titres réalisés par la communauté d'Amara.org »). Il
  est appelé depuis `transcription.py`, **pas** depuis `polish.py` : il doit
  couvrir `--no-polish`, le raccourci global et l'aperçu au fil de la parole.
- `SIGNED` porte un nom de domaine ou de diffuseur : retiré partout. `GENERIC`
  est dictable : retiré seulement s'il forme tout le texte. Jamais un fragment
  seul comme « Amara.org » dans `SIGNED` (« je cite Amara.org » est légitime).
- Remplacer par **une espace, pas par rien** : le motif mange l'espace des deux
  côtés, et les phrases voisines se recolleraient.
- **Le silence se coupe avant le décodage.** `FasterWhisperTranscriber` passe
  `vad_filter=True` : sans lui, une capture muette fait boucler Whisper jusqu'à
  sa limite de jetons et bloque l'enregistreur (vu le 25/07). Si l'installation
  refuse le VAD, l'argument est **retiré**, jamais mis à `False`, et le refus
  vaut pour tout le processus. `faster-whisper` seulement.

### Dictée : livrer avant d'annoncer, et ne rien détruire

- **Une sortie vide ne touche à rien.** `paste_text` copie avant de coller,
  donc `paste_text("")` viderait le presse-papiers. `toggle_dictation` et
  `dictate_once` sortent sur `not output.strip()` avant copie, collage et
  historique. `.strip()` mesure le vide, pas l'utilité : pas de détecteur de
  charabia.
- **La notification de succès vient après l'insertion.** Un échec a sa propre
  notification `critical` (Cinnamon jette le `stderr` d'un raccourci).
  L'historique s'écrit **avant** l'insertion : seul filet si le collage casse.

### Session d'enregistrement (`session.py`)

Une course laissait le micro ouvert (juillet 2026) : d'où la publication par
`os.link()`, la vivacité lue dans `/proc/<pid>/cmdline`, le démarrage annoncé
seulement une fois la capture prouvée et le ramassage des enregistreurs oubliés.
La cause d'un résidu n'est **pas** établie : ne pas écrire qu'on l'a trouvée.
Avant de toucher à `session.py`, lire
[docs/invariants-detail.md](docs/invariants-detail.md) § Session d'enregistrement.

### Typographie

- La typographie française s'applique **après** les remplacements et raccourcis
  de `polish.py` : l'apostrophe courbe ’ n'est pas une frontière de mot, l'ordre
  inverse casse leur correspondance.
- Espace insécable U+00A0, **pas** la fine U+202F : plus juste, la fine
  s'affiche en carré blanc dans trop d'applications, et la dictée finit dans
  Slack ou un courriel.
- Jamais d'espace avant un `:` suivi de `/` ou d'un chiffre (`https://`, `14:30`).
- `numbers.py` passe **avant** `_space_punctuation`, sinon la règle précédente
  ne voit pas les chiffres écrits. Une suite non analysée ne bouge pas.
  Français seulement.

### Interface

- Toute chaîne visible passe par `i18n.js`, en français **et** en anglais,
  `aria-label` et `title` compris (`data-i18n-aria`, `data-i18n-title`). Un
  libellé en dur dans `index.html` est un bogue.
- Diagnostics : la clé `check.<clé>.detail` gagne toujours sur le texte du
  serveur. Un check dont le `detail` varie (OS, état) ne porte donc **pas** de
  clé statique (modèle : `config`), et un check commun aux deux OS (`recorder`,
  `clipboard`) a un libellé neutre, vrai des deux côtés. Vu le 23/07 (M2a).
- Le texte d'aide d'un champ va **hors** du `<label>`, rattaché par
  `aria-describedby`, sinon il entre dans le nom accessible. Patron :
  `<div class="field">` + `<label for>` + contrôle + `<small id>`.
- Une ligne de vocabulaire sans `=` n'est **jamais** avalée en silence : dans
  « Corrections », refusée avec son numéro ; dans « Raccourcis dictés », elle
  continue l'entrée précédente (une signature tient sur plusieurs lignes), et
  n'est refusée que si aucune entrée n'a commencé.
- Une erreur dans un tiroir s'affiche dans son pied (`#settings-error`), jamais
  par `status()`, caché sous le voile modal.
- Un contrôle désactivé change de **teinte** (`--ink-disabled`), jamais
  d'opacité : en thème clair, l'encre tombait à 1,69:1.
- Le style de focus est **global et unique** (`:focus-visible` dans `app.css`) :
  pas de redéfinition par composant, jamais de `border-radius`.
- Les tiroirs sont modaux au clavier (`Échap` ferme, `Tab` reste enfermé, le
  focus revient au déclencheur) par le `keydown` global d'`app.js` : un nouveau
  tiroir est pris en charge sans rien ajouter.
- Toute animation a sa contrepartie dans le bloc
  `@media (prefers-reduced-motion: reduce)` en fin d'`app.css`, état lisible à
  l'arrêt.
- L'espace sous la barre d'actions est **réservé** au panneau d'historique :
  relire `DESIGN.md` (§ Plan de travail) et `tasks/todo.md` (§ D6) avant d'y
  poser quoi que ce soit.

### Serveur

- Un nouveau réglage va dans `EDITABLE_FIELDS` (sinon `/api/config` l'ignore)
  **et** dans `DEFAULT_CONFIG` (sinon `update_config()` le jette). La liste ne
  crée aucun contrôle : il faut aussi `index.html`, `app.js` et `i18n.js`
  (français **et** anglais). `max_recording_seconds` reste hors liste exprès :
  réglage de fichier.
- Le cache de transcripteurs de `handler_factory` est indexé sur **tout ce qui
  construit le transcripteur**, pas sur le seul modèle : une configuration
  modifiée ailleurs rendrait sinon un transcripteur périmé.
- `hotwords` (« Mes mots ») ne va qu'à `faster-whisper` et s'efface sans bruit
  ailleurs. Une liste vide passe en `None`, pas en chaîne vide.
- `_origin_is_ours()` garde toutes les routes POST : l'adresse jointe doit être
  une des nôtres (`LOOPBACK_HOSTS`, ou celle d'écoute) **et** l'`Origin` doit la
  nommer. Comparer `Origin` et `Host` entre eux ne suffit pas contre un domaine
  réassocié à `127.0.0.1`. Sans `Origin`, la requête passe : c'est un processus
  local.
- `inference_lock` sérialise les transcriptions : un seul modèle en cache, un
  serveur multi-fil. L'aperçu (`?preview=1`) le prend **sans attendre** et rend
  `{"text": null, "busy": true}` s'il est pris.
- `transcribe_via_running_app()` délègue à l'application déjà lancée (0,26 s
  contre 1,53 s, mesuré le 22/07). Une chaîne vide est une réponse valide, seul
  `None` veut dire « pas pu demander » ; délégation coupée dès qu'une surcharge
  `APARTE_*` de transcription est dans l'environnement (`_ENV_OVERRIDES`) ; le
  repli local reste intact et testé.
- `/api/update/apply` lance `git merge --ff-only` puis `pip install`. Toute
  route qui exécute une commande passe par cette porte, sans exception.
- `sweep_orphan_recordings()` balaye au démarrage du serveur les captures
  abandonnées de **plus d'une heure seulement**, en épargnant les bips en cache
  (`aparte-<uid>-beep-*.wav`).
- L'unité de mise à jour est le plus haut tag `vX.Y.Z`, **jamais la pointe de
  la branche** (compter les commits proposait une mise à jour pour un `docs:`).
  En avance sur le tag se lit « à jour ». Les tags se lisent avec git
  (`fetch --tags`), jamais par l'API d'un hébergeur.
- La version se déclare à deux endroits : `src/aparte/__init__.py` et
  `pyproject.toml`. Désynchronisés, le panneau de mise à jour ment.

### Portage macOS

Ses invariants sont dans [docs/invariants-macos.md](docs/invariants-macos.md) :
processus résident (enregistrement M4, raccourci M5, icône de barre de menus M6,
micro, pont Carbon, bip), installation M7 et fiabilisation du 19 septembre 2026
(état : [tasks/fiabilisation-macos.md](tasks/fiabilisation-macos.md)). Les lire
avant de toucher à `macos_*.py`, `model_download.py`, `recovery.py` ou à un
chemin Darwin. Ce qui vaut aussi hors de ces fichiers :

- **Sur Darwin, aucune route POST ne réalise d'effet système.**
  `_DARWIN_DISABLED_POST_ROUTES` rend 404 `/api/paste`, `/api/copy` et
  `/api/update/apply` : le serveur détient des permissions TCC, il servirait de
  relais de privilèges. Toute future route POST à effet système (insertion,
  presse-papiers, commande, réglage système) rejoint cet ensemble ; le test est
  dans `do_POST`, après le contrôle d'`Origin`.
- Installation M7 : formula Homebrew, jamais un cask (ne pas rouvrir sans un
  fait nouveau daté). Tant que M7-0 n'a pas tranché le lanceur et la signature,
  les lots M7c à M7h ne s'écrivent pas.

## Git

- Le remote s'appelle **`Murmur`**, pas `origin`. Ne pas supposer `origin`.
- Un `git pull` peut se déclencher pendant une session, mettre le travail de
  côté automatiquement et échouer à le remettre : commiter tôt.
- Messages en Conventional Commits, en minuscules, avec une portée quand elle
  est évidente (`feat(transcription):`, `fix(ui):`, `docs:`) ; le corps dit
  **pourquoi** (même règle dans `CONTRIBUTING.md`). Jamais de
  `Co-Authored-By: Claude` ni de mention d'IA.

## Suivi

Le plan de travail, les décisions et l'historique des lots sont dans
[tasks/todo.md](tasks/todo.md). Le lire avant de reprendre.
