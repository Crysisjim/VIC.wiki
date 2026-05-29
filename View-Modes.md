# View Modes

> 🇬🇧 [English](#english) | 🇫🇷 [Français](#français)

---

<a name="english"></a>
## 🇬🇧 English

V.I.C has five view modes. Switch between them using checkboxes in the control bar or keyboard shortcuts `1`–`4`.

---

### Side-by-side Wipe *(default)*

The default mode. Media 1 on the left, Media 2 on the right, separated by a draggable vertical bar.

- **Drag the center bar** left/right to reveal more of one side
- A **white circle** marks the split point
- Releasing near center (< 3% from 50%) snaps back to 50%
- Zoom and pan work **independently** on each side (or linked if Zoom Link is ON)

**Best for:** general frame-by-frame comparison, spotting detail differences at the split line.

---

### Heatmap / Subtraction (`1`)

Computes the absolute pixel difference between the two frames and applies a **JET colormap**:

| Color | Meaning |
|-------|---------|
| **Blue** | Little or no difference |
| **Green / Yellow** | Moderate difference |
| **Red** | Large difference |

The heatmap respects the active **ROI** — only the selected region is shown if ROI is enabled.

**Best for:** identifying exactly where compression artifacts, blur, or noise are concentrated.

---

### Overlay (`2`)

Blends Media 2 **on top of** Media 1 with adjustable transparency.

- `Intensity = 0` → only Media 1 visible
- `Intensity = 0.5` → 50/50 blend
- `Intensity = 1` → only Media 2 visible
- A label in the center shows which source is dominant

Adjust with the **Intensity** slider that appears in the control bar when Overlay is active.

**Best for:** checking alignment, ghosting, or halos between two versions of the same scene.

---

### Blink (`3`)

Alternates rapidly between Media 1 and Media 2 at a configurable rate.

- `Intensity` controls the **flicker speed**: low = slow alternation, high = fast
- A label shows which source is currently displayed
- Works well fullscreen in Cinema mode (`F10`)

**Best for:** spotting temporal or spatial differences that are hard to see in a static comparison.

---

### Click (`4`)

Hold the **left mouse button** to show Media 2. Release to show Media 1.

- Instant toggle — no transition or blending
- A label shows the active source

**Best for:** quick A/B toggling at specific regions of interest, especially combined with zoom.

---

### ROI and metrics

All modes compute PSNR/SSIM/MSE on every frame update. The **ROI** restricts these calculations to the selected zone, allowing you to focus the metric on a specific region (e.g. a face, a texture patch, an edge).

See [Usage](Usage#roi-region-of-interest) for how to draw a ROI.

---

<a name="français"></a>
## 🇫🇷 Français

V.I.C dispose de cinq modes de vue. Basculer entre eux via les cases à cocher dans la barre de contrôle ou les raccourcis `1`–`4`.

---

### Wipe côte à côte *(défaut)*

Le mode par défaut. Média 1 à gauche, Média 2 à droite, séparés par une barre verticale glissable.

- **Glisser la barre centrale** pour révéler davantage d'un côté
- Un **cercle blanc** marque le point de séparation
- Relâcher près du centre (< 3% de 50%) revient à 50% automatiquement
- Zoom et panoramique fonctionnent **indépendamment** de chaque côté (ou liés si Zoom Link est ON)

**Idéal pour :** comparaison frame-par-frame, repérer les différences de détail à la ligne de séparation.

---

### Heatmap / Soustraction (`1`)

Calcule la différence absolue de pixels entre les deux frames et applique une **colormap JET** :

| Couleur | Signification |
|---------|---------------|
| **Bleu** | Peu ou pas de différence |
| **Vert / Jaune** | Différence modérée |
| **Rouge** | Grande différence |

La heatmap respecte la **ROI** active — seule la zone sélectionnée est affichée si la ROI est activée.

**Idéal pour :** identifier précisément où se concentrent les artefacts de compression, le flou ou le bruit.

---

### Overlay (`2`)

Superpose le Média 2 **par-dessus** le Média 1 avec une transparence ajustable.

- `Intensité = 0` → seul Média 1 visible
- `Intensité = 0,5` → mélange 50/50
- `Intensité = 1` → seul Média 2 visible
- Un label au centre indique quelle source est dominante

Ajuster avec le slider **Intensity** qui apparaît dans la barre de contrôle en mode Overlay.

**Idéal pour :** vérifier l'alignement, le ghosting ou les halos entre deux versions d'une même scène.

---

### Blink (`3`)

Alterne rapidement entre Média 1 et Média 2 à une cadence configurable.

- `Intensité` contrôle la **vitesse de clignotement** : faible = alternance lente, fort = rapide
- Un label indique quelle source est affichée
- Fonctionne bien en plein écran en mode Cinéma (`F10`)

**Idéal pour :** repérer les différences temporelles ou spatiales difficiles à voir en comparaison statique.

---

### Click (`4`)

Maintenir le **bouton gauche de la souris** pour afficher Média 2. Relâcher pour afficher Média 1.

- Basculement instantané — pas de transition ni de fusion
- Un label indique la source active

**Idéal pour :** comparaison A/B rapide sur des zones d'intérêt spécifiques, notamment combiné avec le zoom.

---

### ROI et métriques

Tous les modes calculent PSNR/SSIM/MSE à chaque mise à jour de frame. La **ROI** restreint ces calculs à la zone sélectionnée, permettant de concentrer la métrique sur une région spécifique (ex. un visage, un patch de texture, un contour).

Voir [Usage](Usage#roi-zone-dintérêt) pour dessiner une ROI.
