# 🎨 Column 1: Color Themes & Flow Dynamics

Column 1 governs the color styling, multi-zone chromatic staging, gradient movement vectors, and theme sequencing of the audio visualizer. It provides tools ranging from rapid single-touch theme selection to full three-way acoustic frequency zone customization.

---

## 🎛️ Column 1 Architecture Overview

```
┌──────────────────────────────────────────────┐
│ COLUMN 1: COLOR THEMES & FLOW DYNAMICS       │
├──────────────────────────────────────────────┤
│ [160px Interactive Chromatic Wheel & White]  │
│ [Zone 1: Lows] [Zone 2: Mids] [Zone 3: High] │
│ [ ⚡ Apply Tri-Zone ]      [ ✖ Cancel ]       │
├──────────────────────────────────────────────┤
│ ── Live Theme Gradient Ribbon Preview ────── │
│ [ 🔍 Search Themes...                      ] │
│ • 120-Theme Pill-List (Themes 0–119)         │
├──────────────────────────────────────────────┤
│ CONTROL RIBBON:                              │
│ [Auto Themes: ON/OFF] [⚙️ Flow] [Order: L/R]  │
└──────────────────────────────────────────────┘
```

---

## 🎡 1. Interactive Color Wheel & Staged Tri-Zone Hub

At the top of Column 1 sits the touch-responsive chromatic controller, engineered for low-latency live performance adjustments.

### Chromatic Outer Ring (160px)
* **360° Touch Spectrum:** Touching or dragging anywhere along the outer color ring directly shifts the dominant hue angle across the active visualizer theme.
* **Auto Contrast Pairing:** When touching the wheel in standard mode, the firmware calculates and assigns a contrasting complementary color to the peak dots, keeping transient peaks clearly visible over rising bars.

### Illuminated Pure White Core (`WHITE`)
* Positioned directly in the center of the color wheel.
* Tapping the center core sets the primary equalizer bars to clean, uncalibrated pure neutral white (or assigns crisp white to whichever Tri-Zone swatch is currently selected).

### Staged Tri-Zone Swatches (Zone 1, Zone 2, Zone 3)
Tri-Zone mode divides the frequency spectrum into three acoustic ranges:
* **Zone 1 (Bass / Lows):** Low-frequency sub-bass and kick drums.
* **Zone 2 (Mids / Vocals):** Mid-range instruments, snare fundamentals, and lead vocals.
* **Zone 3 (Highs / Treble):** High-frequency cymbals, air, and high-hat transients.

#### Staging & Commit Workflow:
1. **Select a Target Swatch:** Tap **Zone 1**, **Zone 2**, or **Zone 3**. The selected swatch illuminates with a bold glowing white ring.
2. **Assign Color:** Tap or drag along the 360° outer chromatic wheel (or tap the center pure white core) to assign the selected color to that specific swatch.
3. **Stage Remaining Zones:** Repeat for the remaining two zone swatches until your three-way palette is configured.
4. **⚡ Apply Button:** Commits all three staged colors simultaneously to the visualizer as **Theme 119 (Custom Tri-Zone Live Palette)**, calculates a high-contrast peak dot color, and returns the color wheel to direct control.
5. **✖ Cancel Button:** Clears all staged selections and returns the wheel to normal operating mode without altering the active display theme.

---

## 🌈 2. Live Theme Gradient Ribbon (`#themeGradientRibbon`)

Positioned directly above the theme list, this dynamic CSS ribbon renders a multi-stop linear gradient representing the exact active color palette in real time.

* **Instant Visual Confirmation:** Updates in real time during manual theme changes, auto-theme rotations, color wheel drags, and on page initialization.
* **Multi-Stop Color Mapping:** Displays whether a theme is monochromatic, dual-tone, tri-zone split, or an expanded 7-stop spectrum sweep.

---

## 📋 3. Color Themes Portfolio (120 Themes: 0–119)

The appliance features 120 curated color palettes categorized into ten functional families:

| Theme IDs | Category Family | Visual Description & Typical Application |
| :---: | :--- | :--- |
| **0–15** | *Classic & Studio Equalizers* | Traditional green-yellow-red VU meters, vintage amber meters, broadcast standard color ladders, and retro studio LED scales. |
| **16–29** | *Neon Cyber & Synthwave* | Hot pinks, electric cyans, deep purples, and outrun neon palettes designed for electronic music and dark rooms. |
| **30–34** | *Studio Signature Specials* | High-contrast broadcast palettes optimized for high ambient light environments. |
| **35–54** | *Dynamic Flow Palettes* | Multi-stop chromatic spectra designed for directional flow kinetic engines. |
| **55–69** | *Vibrant & Atmospheric* | Warm sunsets, cool ocean gradients, northern lights auroras, and botanical greens. |
| **70–80** | *Tri-Zone Splits (Part 1)* | Discrete acoustic low/mid/high split palettes with distinct separation between drums, vocals, and cymbals. |
| **81–95** | *Modern Luxury & Cyber Vibe* | Deep golds, rose platinums, champagne silvers, stealth obsidian, and midnight hues. |
| **96–104** | *Tri-Zone Splits (Part 2)* | Advanced high-energy contrasting frequency splits for electronic, rock, and live performance. |
| **105–118** | *Psychedelic & Prismatic* | Multi-phase prismatic palettes, kaleidoscope sweeps, and high-saturation optical arrays. |
| **119** | *Custom Tri-Zone Live Palette* | Live-staged user palette generated directly from the 3-swatch staging hub. |

### Theme Control Ribbon Actions:
* **🔍 Search Filter:** Type keywords (e.g. `Synth`, `Amber`, `Split`) into the text filter to isolate themes instantly.
* **Auto Themes Button:** Toggles automated cycling of color themes ON or OFF.
* **⚙️ Flow Settings:** Opens the dedicated `modalThemeControls` drawer to configure flow velocities and auto-advance timers.
* **Order (Linear / Random):** Switches auto-cycling between sequential progression (`0 → 1 → 2...`) and hardware true-random-number generation (`esp_random()` TRNG shuffle) without immediate repeats.
* **Deselect on Auto-OFF:** Turning Auto Themes OFF immediately deselects the active list index (`selectedIndex = -1`). You can freely scroll and browse themes without incoming telemetry jumping your scroll position.

---

## 🌊 4. Flow Dynamics & Direction Engines (24 Directions: 0–23)

The visualizer's color palette is not limited to a static vertical gradient. The appliance features a 24-direction vector translation engine that moves the active theme's colors across the LED matrix in real time.

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              24 FLOW DIRECTION ENGINES                                 │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ [00] STATIC / STATIONARY (No Flow Motion — Fixed Coordinate Lock)                      │
│                                                                                        │
│ [01-04] ORTHOGONAL AXES:                                                               │
│   01: Bottom ──▶ Top        02: Top ──▶ Bottom                                         │
│   03: Left ──▶ Right        04: Right ──▶ Left                                         │
│                                                                                        │
│ [05-08] DIAGONAL TRAJECTORIES:                                                         │
│   05: Diagonal Up-Right [/]     06: Diagonal Down-Right [\\] (Default)                  │
│   07: Diagonal Up-Left [\\]     08: Diagonal Down-Left [/]                             │
│                                                                                        │
│ [09-15] RADIALS, IMPLOSIONS & RIPPLES:                                                 │
│   09: Center Radial Bloom       10: Center Radial Implosion                            │
│   11: Diamond Ripple Wave       12: Top-Left Radial Corner                             │
│   13: Top-Right Radial Corner   14: Bottom-Left Radial Corner                          │
│   15: Bottom-Right Radial Corner                                                       │
│                                                                                        │
│ [16-23] HARMONICS, SCANNERS & SPOTLIGHTS:                                              │
│   16: Dual In-and-Out Waves     17: Single Kinetic Scanner Beam                        │
│   18: Double Counter Beams      19: Vortex Swirl Flow                                  │
│   20: Dual Cross-Collision      21: Quad-Wave Ripple Flow                              │
│   22: Triple Counter-Beams      23: Sweeping Ceiling Spotlights                        │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### Static Flow Mode (Direction 0)
* **Zero Velocity Coordinate Lock:** Direction 0 freezes all flow coordinates at offset zero.
* Produces a clean, motionless gradient across the bars. Useful for classic broadcast VU meter appearances where colors stay strictly bound to bar height.

### Auto Flow Logic & Non-Repeating Shuffle Deck
* **Auto Flow OFF:** Disabling Auto Flow defaults the engine directly into **Direction 0 (Static)** for steady display.
* **Auto Flow ON:** Activating Auto Flow enables kinetic flow and cycles through directions **1 through 23**.
* **Flow Shuffle Deck (`flowDeck[23]`):** An isolated 23-entry hardware shuffle deck cycles through all active flow directions before any can repeat, reserving Direction 0 for manual selection.

---

## 🧭 Navigation Quick Links

* ⬅️ **Previous Page:** [02. Studio Console Layout & Operating Modes](02-Studio-Console-Layout-and-Operating-Modes)
* ➡️ **Next Page:** [04. Column 2: Visual Effects & Kinetic Engines](04-Visual-Effects-and-Kinetic-Engines)