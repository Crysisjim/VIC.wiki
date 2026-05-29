# Keyboard Shortcuts

> 🇬🇧 [English](#english) | 🇫🇷 [Français](#français)

---

<a name="english"></a>
## 🇬🇧 English

### All shortcuts

| Shortcut | Action | Notes |
|----------|--------|-------|
| `Space` | Play / Pause | Resets frame timer on press |
| `.` | Next frame | Steps +1 |
| `,` | Previous frame | Steps −1 |
| `Ctrl+→` | Seek +10 frames | Fast forward |
| `Ctrl+←` | Seek −10 frames | Rewind |
| `Home` | First frame | Jumps to frame 0 |
| `End` | Last frame | Jumps to last frame of Media 1 |
| `=` | Speed + | Increases playback speed one step |
| `-` | Speed − | Decreases playback speed one step |
| `1` | Toggle Heatmap / Sub mode | |
| `2` | Toggle Overlay mode | |
| `3` | Toggle Blink mode | |
| `4` | Toggle Click mode | |
| `M` | Toggle Metrics | Show/hide PSNR / SSIM / MSE panel |
| `L` | Toggle Link | Link or unlink the two timelines |
| `Z` | Toggle Zoom Link | Link or unlink zoom on both sides |
| `R` | Reset ROI | Disables ROI and resets to default zone |
| `F10` | Cinema Mode | Hide/show all UI chrome |
| `F11` | Fullscreen | Toggle native SDL2 fullscreen |

> **Note:** Pressing a mode key (`1`–`4`) while that mode is already active **deactivates** it and returns to the default side-by-side wipe.

---

### Speed steps

| Index | Speed |
|-------|-------|
| 0 | 0.25× |
| 1 | 0.50× |
| 2 | 0.75× |
| 3 | **1.00×** *(default)* |
| 4 | 1.25× |
| 5 | 1.50× |
| 6 | 1.75× |
| 7 | 2.00× |
| 8 | 3.00× |
| 9 | 4.00× |

`=` and `-` cycle through this list. Speed is also saved in `settings.ini`.

---

### Rebinding shortcuts

All shortcuts can be rebound via `Options → Keyboard Shortcuts`:

1. Click the shortcut name to select it (highlighted)
2. Press the new key — it's assigned immediately
3. Close the dialog

> Rebinding applies instantly and persists as long as the app is open. (Custom bindings are not yet saved to INI — reset by restarting the app.)

---

<a name="français"></a>
## 🇫🇷 Français

### Tous les raccourcis

| Raccourci | Action | Notes |
|-----------|--------|-------|
| `Espace` | Lecture / Pause | Remet le timer à zéro |
| `.` | Frame suivante | Avance de +1 |
| `,` | Frame précédente | Recule de −1 |
| `Ctrl+→` | Avancer de 10 frames | Avance rapide |
| `Ctrl+←` | Reculer de 10 frames | Retour arrière |
| `Début` | Première frame | Saute à la frame 0 |
| `Fin` | Dernière frame | Saute à la dernière frame du Média 1 |
| `=` | Vitesse + | Augmente la vitesse d'un cran |
| `-` | Vitesse − | Diminue la vitesse d'un cran |
| `1` | Mode Heatmap / Sub | |
| `2` | Mode Overlay | |
| `3` | Mode Blink | |
| `4` | Mode Click | |
| `M` | Métriques on/off | Affiche/masque PSNR / SSIM / MSE |
| `L` | Lier/délier les timelines | |
| `Z` | Lier/délier le zoom | Les deux côtés zooment ensemble |
| `R` | Réinitialiser ROI | Désactive la ROI |
| `F10` | Mode Cinéma | Masque/affiche toute l'interface |
| `F11` | Plein écran | Plein écran natif SDL2 |

> **Note :** Appuyer sur une touche de mode (`1`–`4`) alors que ce mode est déjà actif **le désactive** et revient au wipe côte à côte par défaut.

---

### Paliers de vitesse

| Index | Vitesse |
|-------|---------|
| 0 | 0,25× |
| 1 | 0,50× |
| 2 | 0,75× |
| 3 | **1,00×** *(défaut)* |
| 4 | 1,25× |
| 5 | 1,50× |
| 6 | 1,75× |
| 7 | 2,00× |
| 8 | 3,00× |
| 9 | 4,00× |

`=` et `-` parcourent cette liste. La vitesse est sauvegardée dans `settings.ini`.

---

### Reconfigurer les raccourcis

Tous les raccourcis sont reconfigurables via `Options → Raccourcis clavier` :

1. Cliquer sur le nom du raccourci pour le sélectionner (surligné)
2. Appuyer sur la nouvelle touche — assignée immédiatement
3. Fermer le dialog

> La reconfiguration s'applique instantanément. (Les liaisons personnalisées ne sont pas encore sauvegardées en INI — réinitialiser en relançant l'application.)
