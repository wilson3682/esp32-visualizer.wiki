# 📖 Audio Spectrum Visualizer & Commercial Equalizer Appliance

Welcome to the official technical manual and operator's guide for the **Professional Audio Spectrum Visualizer & Commercial Equalizer Appliance**.

This documentation details the operation, electrical safeguards, acoustic digital signal processing (DSP), and hardware topology for both the responsive web dashboard and the underlying embedded hardware.

---

### 🗺️ System Architecture Quick Map

┌────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ GLOBAL MASTER HEADER BAR │
│ [⏻ Power] [🛋️ Lamp] [🌙 Sleep] [🎛️ EQ] [🎬 Show] [🎯 Calib] [⚙️ Config] [ℹ️ Info] [💾 Save] [☀️ Bright] │
└────────────────────────────────────────────────────────────────────────────────────────────────────────┘
│
┌──────────────────────────────────────────┼──────────────────────────────────────────┐
▼ ▼ ▼
┌─────────────────────────────────┐ ┌─────────────────────────────────┐ ┌─────────────────────────────────┐
│ COLUMN 1: THEMES & FLOW DYNAMICS│ │ COLUMN 2: EFFECTS & KINETICS │ │ COLUMN 3: BACKDROP & ACOUSTICS │
├─────────────────────────────────┤ ├─────────────────────────────────┤ ├─────────────────────────────────┤
│ • 360° Color Spectrum Wheel │ │ • 37 Reactive Visual Patterns │ │ • Dedicated Backdrop Brightness │
│ • Pure White Core Touch Hub │ │ • 16 / 32 / 64 Band Centering │ │ • 154 Universal Backgrounds │
│ • Tri-Zone Staging Swatches │ │ • Geometric Cymatics & Lasers │ │ • 153-Mode Silicon TRNG Deck │
│ • 120 Master Color Themes │ │ • Magma & Popcorn Cannon Engines│ │ • 120 Peak Dot Styling Modes │
│ • 24 Flow Motion Vectors │ │ • Plasma Aurora Flame Beds │ │ • 3-Band Live Macro Audio EQ │
└─────────────────────────────────┘ └─────────────────────────────────┘ └─────────────────────────────────┘

---

### 📑 Navigation Index

1. **[01. Header & Console Layout](01-Header-and-Console-Layout)** — Global navigation, Master Power, RAM vs. Flash persistence, Desktop vs. Mobile modes.
2. **[02. Column 1: Themes & Flow](02-Color-Themes-and-Flow)** — Interactive spectrum wheel, Tri-Zone staging, 120 curated themes, and 24 kinetic flow directions.
3. **[03. Column 2: Visual Effects & Kinetics](03-Visual-Effects-and-Kinetics)** — 37 visual engines, geometric cymatics, multi-axis lasers, and particle physics drawers.
4. **[04. Column 3: Backdrop, Peaks & Acoustics](04-Backdrop-Peaks-and-Acoustics)** — Front brightness slider, 154 background modes, TRNG shuffle engine, peak dot ballistics, and noise gating.
5. **[05. Ambient Lamp Mode](05-Ambient-Relaxation-Lamp-Mode)** — Turning the display into an acoustic-bypassed luxury mood lamp with 7 procedural relaxation shaders.
6. **[06. Equalizer Studio (`/eq`)](06-Equalizer-Studio-and-Tuner)** — The dedicated 1100px graphic equalizer rack, 22 voice/music profiles, and band-aware custom preset slots.
7. **[07. Master Show Playlist Sequencer](07-Master-Show-Playlist-Sequencer)** — Automated playlist scheduler managing up to 50 synchronized showcase scenes.
8. **[08. Configuration Hub & Storage](08-Configuration-Hub-and-Storage)** — Wi-Fi credentials, 5V power budget limits, 8-channel parallel output buses, and startup intro typography.
9. **[09. Telemetry & Live Diagnostics](09-Telemetry-and-Diagnostics)** — Live RSSI metrics, uptime, memory headroom, software reboot, and the Hardware GPIO Conflict Inspector.
10. **[10. Hardware Wiring, Clusters & Topology](10-Hardware-Wiring-and-Topology)** — Serpentine strips, modular $16\times16$ panels, high-current bus bars, and AC relay triggers.
11. **[11. Best Practices, Tips & Safety](11-Best-Practices-and-Safety)** — Acoustic calibration, power safety rules, and photosensitivity health disclaimers.

> [!TIP]
> **First-Time Quick Start:** Run the digital acoustic calibrator (**`🎯 Calib`**) while your room is quiet to establish an instant baseline noise floor before playing music.