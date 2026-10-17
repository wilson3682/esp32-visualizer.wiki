# 🎬 Master Show Playlist Sequencer

The **Master Show Playlist Sequencer** is an automation engine designed for commercial retail environments, exhibits, stage installations, and hands-off home demonstrations. It coordinates automated scene changes with custom transitions, durations, patterns, color themes, backgrounds, and kinetic parameters.

---

## 🧭 Sequencer Interface Layout

Accessible via the header **`🎬 Show`** button:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [Master Show: ON/OFF]  [▶️ Resume Show]  [Boot: Show ON/OFF]  │ Active Scenes: [1-50]    │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ SCENE CARDS:                                                                           │
│ ┌────────────────────────────────────────────────────────────────────────────────────┐ │
│ │ Scene #1  [▶️ Playing / ⏸️ Paused]                [▶️ Test Scene]     [🗑️ Delete]   │ │
│ │ Pattern: [Pattern Dropdown / ⚡ Auto]  Theme: [Theme Dropdown / ⚡ Auto]            │ │
│ │ Backdrop: [Backdrop / ⚡ Auto]         Flow:  [Flow Direction (0-23)]              │ │
│ │ Duration: [ 30s ─────── ]              Adaptive: [Bar Width, Speeds, Particles]   │ │
│ └────────────────────────────────────────────────────────────────────────────────────┘ │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ [➕ Add New Scene]              [💾 Save Show to Flash]           [🔴 Restore Defaults]│
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## ⚡ Master Sequencer Controls

* **Master Show Toggle (ON / OFF):** Globally starts or halts automated scene playback. Turning this ON hands full control over to the playlist timeline.
* **▶️ Resume Show Button:** If the sequencer is running and you manually adjust a slider or select a theme from the main console, the sequencer temporarily pauses to let you inspect changes. A prominent **▶️ Resume Show** button appears in the header and sequencer drawer to return to the active scene with one click.
* **Boot: Show Toggle (`showB`):** When enabled, the visualizer bypasses standard standby on boot and immediately launches the Master Show sequence upon hardware power-up.
* **Playlist Length Slider (1–50 Scenes):** Expands or contracts the total number of scenes in the playlist sequence. The system ships preloaded with a curated 10-scene factory showcase.

---

## 📋 Context-Aware Scene Cards

Each scene card in the playlist represents an atomic visual presentation and contains independent parameter selectors:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ Scene Card Configuration Architecture                                                 │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ • Scene Header:       Scene ID, Playback Status Tag, [▶️ Test Scene], [🗑️ Delete]       │
│ • Visual Pattern:     Specific Pattern (0–36)  — OR —  ⚡ Auto Cycle Patterns (255)   │
│ • Color Theme:        Specific Theme (0–119)   — OR —  ⚡ Auto Cycle Themes (255)     │
│ • Background Layer:   Specific Mode (0–153)    — OR —  ⚡ Auto Cycle Backdrops (255)  │
│ • Flow Direction:     Direction 0 (Static) through Direction 23 (Beams/Vortex)         │
│ • Scene Duration:     Configurable from 3 seconds to 180 seconds (3 minutes)           │
│ • Adaptive Modals:    Dynamic parameter exposure based on active pattern engine       │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### 1. Scene Header Actions
* **Status Badge:** Displays `▶️ Playing` when active on the matrix or `⏸️ Paused` when idling.
* **▶️ Test Scene:** Instantly transmits and applies the scene's exact parameters to the physical display for live evaluation without waiting for the playlist timeline.
* **🗑️ Delete Button:** Removes the scene card and shifts subsequent scenes up in sequence order.

### 2. Auto-Cycle Delegation (`255`)
In addition to selecting specific patterns, themes, or backgrounds, each selector provides a special **Auto-Cycle (`255`)** option:
* **⚡ Auto Cycle Patterns (`255`):** The scene relies on the appliance's internal pattern cycling engine while keeping other parameters fixed.
* **⚡ Auto Cycle Themes (`255`):** The scene cycles through color palettes dynamically throughout the scene duration.
* **⚡ Auto Cycle Backgrounds (`255`):** The scene pulls procedural background shaders from the non-repeating shuffle deck.

### 3. Adaptive Scene Parameters
The scene card automatically exposes context-specific controls depending on the visual pattern selected:

| Selected Pattern Category | Dynamically Exposed Scene Parameters |
| :--- | :--- |
| **Equalizer Bars (0, 3, 4, 5, 20...)** | Column Width (1–4 LEDs per band), Peak Dot Enable/Disable, Peak Size, and Gravity Ballistics. |
| **Wave Bars (16, 17)** | Wave Scroll Rate and Horizontal Direction (Left / Right). |
| **Radial Spokes (6, 10)** | Spoke Count (16, 21, 32, 64) and Sway Orbit Velocity. |
| **Harmonic Engines (27–36)** | Cymatics rotation speed, knot count, laser rate, mandala hubs, or warp zoom rate. |
| **Particle Systems (11, 12, 13, 22)** | Bubble count/size, popcorn count/size, or volcano caldera count and magma ember volume. |

---

## 💾 Playlist Persistence & Factory Restore

* **➕ Add New Scene:** Appends a new scene card to the end of the timeline (up to the 50-scene maximum).
* **💾 Save Show to Flash:** Commits the full playlist array, scene durations, and parameters to NVS flash memory. Playlists persist across firmware reboots and power cuts.
* **🔴 Restore Defaults:** Restores the factory-calibrated 10-scene commercial showcase, overwriting custom changes.

---

## 🎬 Factory Curated Showcase Overview

The preloaded 10-scene sequence demonstrates the hardware's range across different musical styles:

1. **Scene 1 (Classic Studio VU):** Standard Floor Bars, Classic Studio Green-Yellow-Red, Pure Black Background, 30s.
2. **Scene 2 (Neon Outrun):** Center-Out Bars, Neon Cyber Theme, Cyber Blue Aura Background, 20s.
3. **Scene 3 (Bioluminescent Depths):** Floating Bubbles Engine, Ocean Abyss Theme, Bioluminescent Slime Background, 25s.
4. **Scene 4 (Chladni Resonance):** Cymatic Kaleidoscopes, Prismatic Theme, Rotating Vector Grid, 30s.
5. **Scene 5 (Volcanic Surge):** Caldera Volcanic Cannons, Molten Caldera Theme, Convective Thermal Fire Bed, 25s.
6. **Scene 6 (Laser Harmonograph):** Lissajous Laser Ribbons, Synthwave Flow, Concentric Caustics, 30s.
7. **Scene 7 (Minimal Constellation):** Floating Peak Dots (Upward), Midnight Silver Theme, Starfield Sky, 20s.
8. **Scene 8 (Hyperspace Warp):** Hypnotic Warp Tunnel, Prismatic Spectrum, Drifting Winter Blizzard, 25s.
9. **Scene 9 (Aurora Borealis):** Plasma Flame Bed, Electric Lavender, Prismatic Aurora Waves, 30s.
10. **Scene 10 (Dynamic Spectrum Finale):** 4-Way Spectrogram Waterfall, Auto-Theme Sweep, Theme Flow Canvas, 35s.

---

## 🧭 Navigation Quick Links

* ⬅️ **Previous Page:** [07. Equalizer Studio & Frequency Tuner (/eq)](07-Equalizer-Studio-and-Frequency-Tuner)
* ➡️ **Next Page:** [09. Configuration Hub & Safe Storage Management](09-Configuration-Hub-and-Safe-Storage)