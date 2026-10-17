# 🌌 Column 3: Backdrop, Peak Dots & Live Acoustics

Column 3 controls the ambient background canvas, floating peak indicator ballistics, and front-line acoustic digital signal processing (DSP) filters, including noise gating, column bleed smoothing, and pre-amp gain.

---

## 🎛️ Column 3 Architecture Overview

```
┌──────────────────────────────────────────────┐
│ COLUMN 3: BACKDROP, PEAKS & ACOUSTICS        │
├──────────────────────────────────────────────┤
│ [Backdrop Brightness Slider: 1 ───── 50]    │
│ ── Live Background Gradient Ribbon ───────── │
│ [ 🔍 Search Background Modes...            ] │
│ • 154 Background Modes Pill-List (0–153)     │
├──────────────────────────────────────────────┤
│ ── Live Peak Dot Color Ribbon Preview ────── │
│ [ ✓ Match Theme: ON/OFF ] [Peak Dots: ON/OFF]│
│ • Peak Dot Colors Pill-List (0–119)          │
├──────────────────────────────────────────────┤
│ CONTROL RIBBON:                              │
│ [Auto Bgrn: ON/OFF] [⚙️ Tuning] [Order: L/R] │
└──────────────────────────────────────────────┘
```

---

## 💡 1. Front-Panel Backdrop Brightness Slider (1–50)

Located directly beneath the Column 3 header on the main console for single-touch access.

* **Decoupled Scaling:** The backdrop brightness scalar operates on an independent mathematical curve from the **Master Brightness Slider** (`☀️`).
* **Moonlight Glow:** Setting this value to `1` produces a faint moonlight glow that maintains silhouette contrast without washing out active foreground equalizer bars, even when the master brightness is turned up.

---

## 🌌 2. Universal Background Layer (154 Modes: 0–153)

The background engine renders behind foreground audio bars, particles, and peak indicators.

### A. Core Shaders (Modes 0–26)
* **Mode 0: Pure Pitch Black:** Default high-contrast studio mode; unlit background LEDs are turned completely off.
* **Modes 1–26 (Curated Ambient Shaders):** Active Theme Flow, Static Theme, Cyber Blue Aura, Synthwave Glow, Sunset Horizon, Starfield Sky, Ocean Abyss, Nebula Dust, Volume Pulse, Cyber Matrix Floor, Emerald Digital Rain, Molten Caldera, Electric Lavender, Harmonic Ripples, Knight Rider Scanners, Liquid Oil Slick, Archimedean Spiral, Caustic Shimmer, and Vector Grid.

### B. Procedural Ambient Relaxation Shaders (Modes 27–33)
* **Mode 27: Convective Thermal Fire & Embers Bed:** High-speed convective thermal draft (`nowMs/5`) driving roaring flames that reach **75% to 85% of total matrix height**, coupled with glowing base embers and optimized fixed-point integer math.
* **Mode 28: Drifting Winter Blizzard & Snow:** Dual-layer falling snowflake particle simulation with gentle horizontal wind sway and dynamic floor frost accumulation.
* **Mode 29: Bioluminescent Firefly Swarm:** Harmonic wander paths with $3\times$ faster biological flight and direct Gaussian radial glow stamping (zero inner-loop CPU cost).
* **Mode 30: Concentric Water Droplets & Ripples:** Expanding caustics wave propagation calculating interference rings across pre-computed droplet centers.
* **Mode 31: Horizontal Prismatic Aurora Waves:** Continuous non-wrapping wave undulation simulating atmospheric ion streams.
* **Mode 32: Organic Bioluminescent Slime / Mold Flow:** Continuous 16-bit coordinate noise drift modulated by trigonometric wobble uniforms.
* **Mode 33: Neon Cyber Lava Fluid Flow:** High-speed liquid wax convection featuring a molten hot-magenta body, electric-cyan rim lighting, and an amber thermal core.

### C. Dedicated Theme Flow Canvases (Modes 34–153)
* Any of the 120 color themes can be run as an independent background flow canvas ($34 + \text{themeIndex}$).
* Enables two-tone combinations (e.g., *Synthwave Neon* foreground bars moving over a subdued *Emerald Rain* or *Deep Gold* background canvas).

---

## 🔀 Complete 153-Mode Non-Repeating Shuffle Deck (`bgDeck[153]`)

When **Auto Bgrn** is enabled, the appliance manages background cycling via a hardware-seeded shuffle engine:

* **Full Catalog Cycle:** Shuffles **all 153 illuminated background modes** (Modes 1 to 153) using ESP32 silicon entropy (`esp_random()`).
* **Non-Repeating Guarantee:** Every background mode in the entire catalog is displayed once before any can repeat.
* **Black Screen Exclusion:** Mode 0 (Pure Pitch Black) is strictly excluded from the shuffle deck so the display never goes dark in auto mode.
* **Anti-Clash Swap Protection:** When a cycle completes and reshuffles, the engine verifies that the first mode of the new cycle is not identical to the last mode of the previous cycle.

---

## 🔴 3. Peak Dot Palette (120 Modes) & Real-Time Auto Match

Peak dots mark the apex of audio transients, falling under simulated gravity or launching upward as sparks.

* **Live Peak Dot Ribbon (`#peakGradientRibbon`):** Real-time CSS preview reflecting the applied peak dot color, dual-tone split, or tri-zone matching color.
* **Live Mode Indicator Sub-Label (`#peakColorSubLabel`):** Displays dynamic context (e.g., `Auto Match: Electric Yellow (#2)` when matching the theme, or the manual palette name).
* **✓ Match Theme: ON Button:**
  * When illuminated in **emerald green**, peak dots automatically select a contrasting color derived from the active color theme.
  * Tapping any manual color (1 to 119) disengages Auto Match.
  * Tapping the **✓ Match Theme** button re-engages automatic matching.

---

## ⚙️ 4. Dedicated Tuning & Peaks Drawer (`modalAcousticControls`)

Tapping **⚙️ Tuning & Peaks** opens acoustic sensitivity, background timing, and ballistic dynamics controls.

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                          TUNING, PEAKS & ACOUSTICS DRAWER                              │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ LIVE ACOUSTIC SENSITIVITY & MACRO FILTERS:                                             │
│ • Master Sensitivity (10–100) ──▶ Digital pre-amp software multiplier                  │
│ • Noise Gate Filter (0–100)   ──▶ Linear noise gate cutoff ($0 \to 5,000$ units)       │
│ • Band Bleed (Fill) (0%–100%) ──▶ Inter-column Gaussian smoothing (Default: 40%)      │
│ • 3-Band Macro EQ (0.20×–2.40×) Bass / Mids / Treble macro gain scalars               │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ BACKGROUND ILLUMINATION LOGIC:                                                         │
│ • Background Cycle Interval (3s–60s)                                                   │
│ • [Music Active / Always On Toggle]                                                    │
│    - Music Active: Shaders illuminate with audio, fade to black during silence.        │
│    - Always On:    Shaders illuminate 100% of the time, regardless of audio.           │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ PEAK DOT BALLISTICS & PROJECTILE PHYSICS:                                              │
│ • Peak Size: Thin (1 LED), Medium (2 LEDs), Chunky (3 LEDs)                            │
│ • Peak Behavior: Falling Gravity Dots vs. Shooting Cannon Sparks                       │
│ • Sparks Launch Speed (1–10)           • Bar Drop Rate (1–5)                           │
│ • Standard Peak Hang Time (0–30 frames)• Standard Peak Fall Delay (1–10)               │
│ • Dedicated Dots-Only Hang Time (0–30) • Dedicated Dots-Only Fall Delay (1–10)         │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### Acoustic Signal Conditioning Breakdown:
* **Master Sensitivity (10–100):** Adjusts overall pre-amp gain. Lower this value for high-volume PA environments to prevent clipping; raise it for quiet rooms.
* **Noise Gate Filter (0–100):** Multiplied internally by `50.0f` ($0 \to 5,000\text{ units}$). Audio frames falling below this energy threshold are zeroed out, preventing low-level room noise (such as fans or street traffic) from triggering bars. Default is `6` (300 units).
* **Band Bleed (Fill) (0%–100%):** Blends energy between adjacent frequency columns.
  * *High Bleed (70%–100%):* Smooth, rolling wave curves across the display.
  * *Low Bleed (0%–20%):* Highly isolated, needle-sharp spectrum spikes.
* **Dedicated Dots-Only Ballistic Timers:** Patterns 1, 2, 18, and 19 use separate hang time and fall delay timers, allowing slow-drifting constellation effects without altering the faster response of standard equalizer bars.

---

## 🧭 Navigation Quick Links

* ⬅️ **Previous Page:** [04. Column 2: Visual Effects & Kinetic Engines](04-Visual-Effects-and-Kinetic-Engines)
* ➡️ **Next Page:** [06. Ambient Relaxation Lamp Mode](06-Ambient-Relaxation-Lamp-Mode)