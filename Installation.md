# Installation

> 🇬🇧 [English](#english) | 🇫🇷 [Français](#français)

---

<a name="english"></a>
## 🇬🇧 English

### Option A — Portable (recommended)

1. Go to [Releases](https://github.com/Crysisjim/VIC/releases)
2. Download `VIC_Portable_v2.1.zip`
3. Extract anywhere (e.g. `C:\Tools\VIC\`)
4. Run `VIC.exe`

> No installation. No Python. No Visual C++ Redistributable needed — everything is bundled.

### Option B — Build from source (developers)

**Requirements:**
- Windows 10/11 x64
- [Visual Studio 2022 Community](https://visualstudio.microsoft.com/vs/community/) with C++ workload
- [vcpkg](https://github.com/microsoft/vcpkg) installed at `C:\vcpkg`
- CMake 3.24+ (included with VS2022)

```bat
git clone https://github.com/Crysisjim/VIC.git
cd VIC
rebuild.bat
```

`rebuild.bat` will:
1. Load MSVC build tools
2. Run CMake with vcpkg toolchain
3. Compile in Release mode (parallel)
4. Copy assets to `build/Release/`
5. Launch `VIC.exe` automatically

**vcpkg dependencies** (auto-installed via toolchain):

```
sdl2
sdl2-ttf
glew
opencv4[ffmpeg]
imgui[sdl2-binding,opengl3-binding]
```

### System requirements

| Component | Minimum | Notes |
|-----------|---------|-------|
| OS | Windows 10 x64 | Windows 11 recommended |
| GPU | OpenGL 3.3+ | Any GPU including integrated Intel/AMD |
| RAM | 4 GB | 8+ GB recommended for large videos |
| Storage | ~30 MB | Portable folder size |

> No NVIDIA GPU required. No CUDA. Works on any modern integrated or discrete GPU.

### Portable folder structure

```
VIC_Portable_v2.1/
├── VIC.exe                 ← main executable
├── SDL2.dll
├── SDL2_ttf.dll
├── glew32.dll
├── opencv_core4.dll
├── opencv_imgproc4.dll
├── opencv_videoio4.dll
├── opencv_imgcodecs4.dll
├── avcodec-61.dll          ← FFmpeg video decoding
├── avformat-61.dll
├── avutil-59.dll
├── swscale-8.dll
├── [other DLLs…]
└── assets/
    ├── icon.ico
    └── backroom.jpg
```

`settings.ini` and `imgui.ini` are created next to `VIC.exe` on first launch.

---

<a name="français"></a>
## 🇫🇷 Français

### Option A — Portable (recommandé)

1. Aller dans les [Releases](https://github.com/Crysisjim/VIC/releases)
2. Télécharger `VIC_Portable_v2.1.zip`
3. Extraire n'importe où (ex. `C:\Outils\VIC\`)
4. Lancer `VIC.exe`

> Aucune installation. Pas de Python. Pas de Visual C++ Redistributable — tout est inclus.

### Option B — Compiler depuis les sources (développeurs)

**Prérequis :**
- Windows 10/11 x64
- [Visual Studio 2022 Community](https://visualstudio.microsoft.com/vs/community/) avec le module C++
- [vcpkg](https://github.com/microsoft/vcpkg) installé à `C:\vcpkg`
- CMake 3.24+ (inclus avec VS2022)

```bat
git clone https://github.com/Crysisjim/VIC.git
cd VIC
rebuild.bat
```

`rebuild.bat` va :
1. Charger les outils MSVC
2. Lancer CMake avec le toolchain vcpkg
3. Compiler en mode Release (parallèle)
4. Copier les assets dans `build/Release/`
5. Lancer `VIC.exe` automatiquement

**Dépendances vcpkg** (auto-installées via le toolchain) :

```
sdl2
sdl2-ttf
glew
opencv4[ffmpeg]
imgui[sdl2-binding,opengl3-binding]
```

### Configuration requise

| Composant | Minimum | Notes |
|-----------|---------|-------|
| OS | Windows 10 x64 | Windows 11 recommandé |
| GPU | OpenGL 3.3+ | N'importe quel GPU incluant les Intel/AMD intégrés |
| RAM | 4 Go | 8+ Go recommandé pour les grandes vidéos |
| Stockage | ~30 Mo | Taille du dossier portable |

> Pas de GPU NVIDIA requis. Pas de CUDA. Fonctionne sur tout GPU moderne intégré ou dédié.

### Structure du dossier portable

```
VIC_Portable_v2.1/
├── VIC.exe                 ← exécutable principal
├── SDL2.dll
├── SDL2_ttf.dll
├── glew32.dll
├── opencv_core4.dll
├── opencv_imgproc4.dll
├── opencv_videoio4.dll
├── opencv_imgcodecs4.dll
├── avcodec-61.dll          ← décodage vidéo FFmpeg
├── avformat-61.dll
├── avutil-59.dll
├── swscale-8.dll
├── [autres DLLs…]
└── assets/
    ├── icon.ico
    └── backroom.jpg
```

`settings.ini` et `imgui.ini` sont créés à côté de `VIC.exe` au premier lancement.
