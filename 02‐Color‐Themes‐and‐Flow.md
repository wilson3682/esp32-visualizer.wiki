# 🎨 Column 1: Color Themes & Flow Dynamics

Column 1 governs global color palettes, staged multi-zone coloring, and directional color flow motion across the matrix.

---

### 1. Interactive Color Wheel & Pure White Hub

* **160px Chromatic Spectrum Ring:** Touch or drag anywhere along the 360° outer spectrum ring to immediately adjust the primary visualizer theme and automatically assign a contrasting peak dot color.
* **Pure White Core Touch Hub (`WHITE`):** The center white circle is an interactive touch target. Tapping it instantly sets the primary display bars (or an active staged acoustic zone) to pure white.
* **Staged Tri-Zone Swatches:** Three circular swatches representing **Zone 1 (Bass/Lows)**, **Zone 2 (Mids/Vocals)**, and **Zone 3 (Highs/Treble)**.
  * *Staging Workflow:* Tap a zone circle to select it (indicated by a glowing white ring). Touch the wheel or center white core to stage color onto that circle.
  * **⚡ Apply Button:** Commits all three staged colors simultaneously to the visualizer as **Theme 119 (Custom Tri-Zone)**, assigns a contrasting peak color, and returns the wheel to direct effect control.
  * **✖ Cancel Button:** Deselects all zone circles without applying changes.

---

### 2. Live Theme Gradient Ribbon (`#themeGradientRibbon`)

Positioned directly above the Color Themes list, this ribbon dynamically calculates and renders the multi-stop linear gradient matching the active theme in real time. It updates instantly during manual theme selection, auto-cycling playback, and initial page load.

---

### 3. Color Themes List (120 Options: 0 to 119)

Filter themes by typing in the search box. Themes are categorized into curated families:

* **Themes 0–15:** *Classic & Studio Equalizers*
* **Themes 16–29:** *Neon Cyber & Synthwave*
* **Themes 30–34:** *Studio Signature Specials*
* **Themes 35–54:** *Dynamic Flow Palettes*
* **Themes 55–69:** *Vibrant & Atmospheric*
* **Themes 70–80:** *Tri-Zone Frequency Splits (Part 1)*
* **Themes 81–95:** *Modern Luxury & Cyber Vibe*
* **Themes 96–104:** *Tri-Zone Frequency Splits (Part 2)*
* **Themes 105–118:** *Psychedelic, Double-Flow & Prismatic*
* **Theme 119:** *Custom Tri-Zone Live Palette*

#### Control Ribbon
* **Auto Themes:** Toggles automatic theme rotation ON or OFF.
* **⚙️ Flow Settings:** Opens the dedicated `modalThemeControls` drawer.
* **Order (Linear / Random):** Toggles theme auto-cycling between sequential progression and non-repeating hardware TRNG shuffle.

> [!NOTE]
> **Zero-Scroll Snapping:** Turning Auto Themes OFF immediately deselects the theme list (`selectedIndex = -1`). Background telemetry from other active cycles will **never** snap, reset, or hijack your scroll position while browsing.

---

### 4. Flow Directions (24 Directions: 0 to 23)

Flow directions determine the vector along which colors drift across the display:

| Category | Indices | Descriptions |
| :--- | :--- | :--- |
| **Stationary** | **0** | **Static / Stationary** (Freezes coordinates at zero; no motion) |
| **Orthogonal** | **1–4** | Bottom-to-Top (1), Top-to-Bottom (2), Left-to-Right (3), Right-to-Left (4) |
| **Diagonal** | **5–8** | Diagonal Up-Right (5), Diagonal Down-Right (6 - Default), Diagonal Up-Left (7), Diagonal Down-Left (8) |
| **Radials & Ripples**| **9–15** | Radial Bloom (9), Radial Implosion (10), Diamond Ripple (11), Top-Left Radial (12), Top-Right Radial (13), Bottom-Left Radial (14), Bottom-Right Radial (15) |
| **Harmonics & Beams**| **16–23** | Dual In/Out Waves (16), Single Scanner (17), Counter-Crossing Beams (18), Vortex Swirl (19), Dual Cross-Collision (20), Quad-Wave Ripple (21), Triple Counter-Beams (22), Sweeping Spotlights (23) |

#### Auto Flow Engine Behavior
* Toggling Auto Flow **OFF** immediately engages **Direction 0 (Static / Stationary)**.
* Toggling Auto Flow **ON** automatically advances into dynamic moving flows (**1 to 23**).
* The dedicated Flow Shuffle Deck (`flowDeck[23]`) shuffles directions 1 to 23, reserving Static (0) for manual selection.

---
[← Previous: Header & Layout](01-Header-and-Console-Layout) | [🏠 Home](Home) | [Next: Column 2 — Effects & Kinetics →](03-Visual-Effects-and-Kinetics)