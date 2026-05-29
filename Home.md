# V.I.C — Video Image Comparator

> 🇬🇧 [English](#english) | 🇫🇷 [Français](#français)

---

<a name="english"></a>
## 🇬🇧 English

Welcome to the **V.I.C** wiki. V.I.C is a native C++20 desktop application for comparing two videos or images side-by-side, with real-time quality metrics (PSNR / SSIM / MSE) and multiple view modes.

**No Python. No GPU required beyond OpenGL 3.3. Just extract and run.**

### Wiki pages

| Page | Description |
|------|-------------|
| [Installation](Installation) | Portable quick start and build from source |
| [Usage](Usage) | Loading media, controls, sync, zoom |
| [View Modes](View-Modes) | Wipe, Overlay, Blink, Click, Heatmap |
| [Keyboard Shortcuts](Keyboard-Shortcuts) | All 19 shortcuts and how to rebind them |
| [FAQ](FAQ) | Troubleshooting, common questions |

### Screenshots

| Load screen | Side-by-side wipe (video) | Image comparison (3.5×) | Heatmap / Sub mode |
|---|---|---|---|
| ![Load](https://raw.githubusercontent.com/Crysisjim/VIC/main/assets/screenshots/Acceuil.png) | ![Wipe](https://raw.githubusercontent.com/Crysisjim/VIC/main/assets/screenshots/video.png) | ![Zoom](https://raw.githubusercontent.com/Crysisjim/VIC/main/assets/screenshots/wipe.png) | ![Heatmap](https://raw.githubusercontent.com/Crysisjim/VIC/main/assets/screenshots/heatmap.png) |

### Quick start

1. Download `VIC_Portable_v2.1.zip` from [Releases](https://github.com/Crysisjim/VIC/releases)
2. Extract anywhere
3. Run `VIC.exe`
4. **Drag & drop** one or two videos/images directly onto the window — left half = Media 1, right half = Media 2
   - Drop a **single file** → loads on the side you dropped it
   - Drop **two files at once** → both load automatically
   - Or use **File → Media 1… / Media 2…** for a file picker

---

<a name="français"></a>
## 🇫🇷 Français

Bienvenue sur le wiki de **V.I.C**. V.I.C est une application desktop native C++20 pour comparer deux vidéos ou images côte à côte, avec métriques qualité temps réel (PSNR / SSIM / MSE) et modes de vue multiples.

**Pas de Python. Pas de GPU spécifique (OpenGL 3.3 suffit). Extraire et lancer.**

### Pages du wiki

| Page | Description |
|------|-------------|
| [Installation](Installation) | Démarrage rapide portable et compilation depuis les sources |
| [Usage](Usage) | Charger des médias, contrôles, sync, zoom |
| [Modes de vue](View-Modes) | Wipe, Overlay, Blink, Click, Heatmap |
| [Raccourcis clavier](Keyboard-Shortcuts) | 19 raccourcis et comment les reconfigurer |
| [FAQ](FAQ) | Dépannage, questions fréquentes |

### Captures d'écran

| Écran d'accueil | Wipe côte à côte (vidéo) | Comparaison images (zoom 3.5×) | Mode Heatmap / Sub |
|---|---|---|---|
| ![Acceuil](https://raw.githubusercontent.com/Crysisjim/VIC/main/assets/screenshots/Acceuil.png) | ![Wipe](https://raw.githubusercontent.com/Crysisjim/VIC/main/assets/screenshots/video.png) | ![Zoom](https://raw.githubusercontent.com/Crysisjim/VIC/main/assets/screenshots/wipe.png) | ![Heatmap](https://raw.githubusercontent.com/Crysisjim/VIC/main/assets/screenshots/heatmap.png) |

### Démarrage rapide

1. Télécharger `VIC_Portable_v2.1.zip` depuis les [Releases](https://github.com/Crysisjim/VIC/releases)
2. Extraire n'importe où
3. Lancer `VIC.exe`
4. **Glisser-déposer** une ou deux vidéos/images directement sur la fenêtre — moitié gauche = Média 1, moitié droite = Média 2
   - Un **seul fichier** → chargé du côté où vous l'avez déposé
   - **Deux fichiers simultanément** → chargés automatiquement
   - Ou utiliser **Fichier → Média 1… / Média 2…** pour un sélecteur de fichier
