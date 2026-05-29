# Usage

> 🇬🇧 [English](#english) | 🇫🇷 [Français](#français)

---

<a name="english"></a>
## 🇬🇧 English

### Loading media

**Method 1 — Drag & Drop (recommended)**

Drop one or two files directly onto the player window:
- Drop on the **left half** → Media 1 (left panel)
- Drop on the **right half** → Media 2 (right panel)
- Drop **two files at once** → both loaded automatically

**Method 2 — File menu**

`File → Media 1…` and `File → Media 2…` open a file picker. Accepted formats:
- **Video:** MP4, MKV, AVI, MOV, WEBM
- **Image:** PNG, JPG/JPEG, BMP, TIF/TIFF

**Method 3 — Recent files**

`File → Recent files` shows the last 8 pairs you opened. Click any entry to reload both files instantly.

Once both paths are set, click **CHARGER** (Load) or press Enter.

---

### Playback controls

| Control | Action |
|---------|--------|
| `Space` | Play / Pause |
| `.` | Next frame |
| `,` | Previous frame |
| `Ctrl+→` | Seek forward 10 frames |
| `Ctrl+←` | Seek backward 10 frames |
| `Home` | Jump to first frame |
| `End` | Jump to last frame |
| Speed combo | Set playback rate: 0.25× to 4× |
| `=` / `-` | Speed up / slow down |
| Reset frame button | Jump both videos to frame 0 |

The **LINKED / UNLINKED** button in the center of the timeline bar controls whether both videos seek together.

---

### Zoom and pan

| Action | Effect |
|--------|--------|
| Mouse wheel on left half | Zoom left video |
| Mouse wheel on right half | Zoom right video |
| Middle-click drag | Pan the zoomed view |
| `Z` | Toggle linked zoom (both sides zoom together) |
| Reset zoom button | Reset both sides to 1× |

Zoom range: **1× to 8×**. Zoom level is shown in the top corner of each panel.

---

### Sync modes

When comparing videos with different lengths or FPS, use sync modes (`Options → Sync Mode`):

| Mode | Description |
|------|-------------|
| **Timestamp** *(recommended)* | Syncs by time — if video 1 is at 10.5s, video 2 also seeks to 10.5s. Correct for different FPS. |
| **Frame Index** | Frame 100 of video 1 = frame 100 of video 2. Use only when FPS are identical. |

**Manual offset** (`Options → Sync Mode → Offset`): Add a fixed frame offset to video 2. Useful when the two clips don't start at the same moment (e.g. one has a 2-second intro).

The sync indicator appears below the timeline when FPS differ or offset is non-zero.

---

### ROI (Region of Interest)

ROI limits PSNR/SSIM/MSE calculations and the heatmap to a specific zone of the frame.

1. `Options → ROI → Draw ROI (click-drag)` — cursor becomes a crosshair
2. Click and drag on the video to define the rectangle
3. Release → ROI is enabled automatically (shown as a blue rectangle)
4. `R` or `Options → ROI → Reset ROI` to clear

ROI is shown as a colored overlay on the video:
- **Yellow** while drawing
- **Blue** when active

---

### Cinema mode

Press `F10` to hide all UI chrome (menu, timeline, controls, metrics) and show only the comparison player. Press `F10` again to restore.

Cinema mode + `F11` (fullscreen) = immersive full-screen comparison.

---

### Settings persistence

All settings are saved to `settings.ini` next to `VIC.exe`:
- Playback speed, VSync, metrics on/off
- Sync mode and offset
- Hardware backend
- Window position and size
- Zoom link state
- Recent file history (last 8 pairs)

---

<a name="français"></a>
## 🇫🇷 Français

### Charger des médias

**Méthode 1 — Drag & Drop (recommandée)**

Déposer un ou deux fichiers directement sur la fenêtre :
- Déposer sur la **moitié gauche** → Média 1
- Déposer sur la **moitié droite** → Média 2
- Déposer **deux fichiers en même temps** → chargés automatiquement

**Méthode 2 — Menu Fichier**

`Fichier → Média 1…` et `Fichier → Média 2…` ouvrent un sélecteur de fichier. Formats acceptés :
- **Vidéo :** MP4, MKV, AVI, MOV, WEBM
- **Image :** PNG, JPG/JPEG, BMP, TIF/TIFF

**Méthode 3 — Fichiers récents**

`Fichier → Fichiers récents` affiche les 8 dernières paires ouvertes. Cliquer sur une entrée recharge les deux fichiers immédiatement.

Une fois les deux chemins définis, cliquer sur **CHARGER** ou appuyer sur Entrée.

---

### Contrôles de lecture

| Contrôle | Action |
|----------|--------|
| `Espace` | Lecture / Pause |
| `.` | Frame suivante |
| `,` | Frame précédente |
| `Ctrl+→` | Avancer de 10 frames |
| `Ctrl+←` | Reculer de 10 frames |
| `Début` | Aller à la première frame |
| `Fin` | Aller à la dernière frame |
| Combo Vitesse | Vitesse : 0,25× à 4× |
| `=` / `-` | Accélérer / ralentir |
| Bouton Reset frame | Revenir à la frame 0 |

Le bouton **LINKED / UNLINKED** au centre contrôle si les deux vidéos cherchent ensemble.

---

### Zoom et panoramique

| Action | Effet |
|--------|-------|
| Molette sur la moitié gauche | Zoomer la vidéo gauche |
| Molette sur la moitié droite | Zoomer la vidéo droite |
| Clic-milieu glisser | Panoramique de la vue zoomée |
| `Z` | Lier/délier le zoom (les deux côtés zooment ensemble) |
| Bouton Reset zoom | Réinitialiser les deux côtés à 1× |

Plage de zoom : **1× à 8×**. Le niveau est affiché dans le coin de chaque panneau.

---

### Modes de synchronisation

Pour comparer des vidéos avec des durées ou FPS différents (`Options → Mode Sync`) :

| Mode | Description |
|------|-------------|
| **Timestamp** *(recommandé)* | Synchronise par temps — si vidéo 1 est à 10,5s, vidéo 2 cherche aussi à 10,5s. Correct pour des FPS différents. |
| **Frame Index** | Frame 100 de vidéo 1 = frame 100 de vidéo 2. À utiliser uniquement si les FPS sont identiques. |

**Offset manuel** (`Options → Mode Sync → Offset`) : décalage fixe en frames appliqué à la vidéo 2. Utile quand les deux clips ne démarrent pas au même instant.

---

### ROI (Zone d'intérêt)

La ROI limite les calculs PSNR/SSIM/MSE et la heatmap à une zone spécifique de l'image.

1. `Options → ROI → Dessiner ROI (clic-glisser)`
2. Cliquer-glisser sur la vidéo pour définir le rectangle
3. Relâcher → la ROI s'active (rectangle bleu affiché)
4. `R` ou `Options → ROI → Reset ROI` pour effacer

---

### Mode Cinéma

`F10` pour masquer toute l'interface (menu, timeline, contrôles, métriques) et n'afficher que le lecteur. `F10` à nouveau pour restaurer.

Mode Cinéma + `F11` (plein écran) = comparaison immersive sans distraction.

---

### Persistance des paramètres

Tous les paramètres sont sauvegardés dans `settings.ini` à côté de `VIC.exe` :
- Vitesse de lecture, VSync, métriques on/off
- Mode sync et offset
- Backend matériel
- Position et taille de fenêtre
- État lien zoom
- Historique des fichiers récents (8 dernières paires)
