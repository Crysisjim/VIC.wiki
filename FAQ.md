# FAQ — Frequently Asked Questions

> 🇬🇧 [English](#english) | 🇫🇷 [Français](#français)

---

<a name="english"></a>
## 🇬🇧 English

---

### The app won't launch — "VIC.exe is not a valid Win32 application"

The portable was built for **Windows x64**. Make sure you're on a 64-bit version of Windows 10 or 11.

---

### Black screen / no video after loading

**1. Try a different hardware backend:**
`Options → HW Selector → Force CPU/FFMPEG`

**2. Check the path:** paths with special characters (accents, emoji, Chinese characters) are handled via short path (8.3) aliases. If the video is in a deeply nested folder with unusual characters, try moving it to a simpler path like `C:\Videos\`.

**3. Try a different format:** some exotic codecs (e.g. old WMV9, HEVC in MP4 on some systems) may not decode correctly. Convert to H.264 MP4 first.

---

### PSNR shows 99.0 — is that correct?

Yes. When the two frames are **identical** (MSE < 1e-10), PSNR is clamped to `99.0` as a sentinel value meaning "perfect match."

---

### The two videos are slightly out of sync

**If FPS differ:** make sure `Options → Sync Mode → Timestamp` is selected (recommended). Frame Index mode will desync videos with different FPS.

**If one video has a delayed start:** use `Options → Sync Mode → Offset`. Set a positive value to delay video 2, or a negative value to advance it. The offset is in frames relative to video 2's FPS.

---

### settings.ini keeps resetting

V.I.C saves `settings.ini` next to `VIC.exe`. If you're running from a read-only location (e.g. Program Files, a network share), the file can't be written. Move the portable folder to a writable location like `C:\Tools\VIC\`.

---

### The video colors look wrong (green tint, etc.)

This is usually a pixel format mismatch. Try:
1. `Options → HW Selector → AUTO` (let OpenCV pick the best decoder)
2. If still wrong, `Force CPU/FFMPEG`

---

### Can I compare a video against an image?

Yes. Load an image (PNG/JPG/BMP/TIF) on one side and a video on the other. The image is treated as a static single-frame source — PSNR/SSIM/MSE are computed against each video frame.

---

### The metrics panel is very slow when ROI is small

This is expected — the SSIM computation is done at 25% scale of the common resolution. A very small ROI with high zoom may still result in a small pixel area, but the computation cost is the same. Consider disabling metrics if real-time playback speed is a priority.

---

### How do I rebuild after modifying the source?

Run `rebuild.bat` from the project root. It handles CMake config + compile + asset copy + launch automatically. Requires Visual Studio 2022 + vcpkg at `C:\vcpkg`.

---

### The shortcut I changed doesn't save

Custom key bindings are not yet persisted to `settings.ini` — they reset when the app is closed. This is a known limitation for a future version.

---

<a name="français"></a>
## 🇫🇷 Français

---

### L'application ne se lance pas — "VIC.exe n'est pas une application Win32 valide"

Le portable est compilé pour **Windows x64**. Vérifier que vous êtes sur une version 64 bits de Windows 10 ou 11.

---

### Écran noir / pas de vidéo après chargement

**1. Essayer un autre backend matériel :**
`Options → HW Selector → Force CPU/FFMPEG`

**2. Vérifier le chemin :** les chemins avec des caractères spéciaux (accents, emoji, caractères chinois) sont gérés via des alias de chemin court (8.3). Si la vidéo est dans un dossier imbriqué avec des caractères inhabituels, essayer de la déplacer vers un chemin simple comme `C:\Videos\`.

**3. Essayer un autre format :** certains codecs exotiques (ex. ancien WMV9, HEVC dans MP4 sur certains systèmes) peuvent ne pas se décoder correctement. Convertir en H.264 MP4 en premier.

---

### PSNR affiche 99.0 — est-ce correct ?

Oui. Quand les deux frames sont **identiques** (MSE < 1e-10), PSNR est plafonné à `99.0` comme valeur sentinelle signifiant "correspondance parfaite."

---

### Les deux vidéos sont légèrement désynchronisées

**Si les FPS diffèrent :** vérifier que `Options → Mode Sync → Timestamp` est sélectionné (recommandé). Le mode Frame Index désynchronise des vidéos avec des FPS différents.

**Si une vidéo a un démarrage décalé :** utiliser `Options → Mode Sync → Offset`. Valeur positive pour retarder la vidéo 2, valeur négative pour l'avancer. L'offset est en frames relatif aux FPS de la vidéo 2.

---

### settings.ini continue de se réinitialiser

V.I.C sauvegarde `settings.ini` à côté de `VIC.exe`. Si vous lancez depuis un emplacement en lecture seule (ex. Program Files, un partage réseau), le fichier ne peut pas être écrit. Déplacer le dossier portable vers un emplacement accessible en écriture comme `C:\Outils\VIC\`.

---

### Les couleurs de la vidéo sont incorrectes (teinte verte, etc.)

C'est généralement un décalage de format de pixel. Essayer :
1. `Options → HW Selector → AUTO` (laisser OpenCV choisir le meilleur décodeur)
2. Si toujours incorrect, `Force CPU/FFMPEG`

---

### Puis-je comparer une vidéo contre une image ?

Oui. Charger une image (PNG/JPG/BMP/TIF) d'un côté et une vidéo de l'autre. L'image est traitée comme une source statique à frame unique — PSNR/SSIM/MSE sont calculés contre chaque frame de la vidéo.

---

### Comment recompiler après modification des sources ?

Lancer `rebuild.bat` depuis la racine du projet. Il gère la config CMake + compilation + copie des assets + lancement automatiquement. Nécessite Visual Studio 2022 + vcpkg à `C:\vcpkg`.

---

### Le raccourci modifié n'est pas sauvegardé

Les liaisons de touches personnalisées ne sont pas encore persistées dans `settings.ini` — elles se réinitialisent à la fermeture. Limitation connue pour une version future.
