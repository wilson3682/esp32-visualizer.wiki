# 🎛️ Global Header & Console Layout

The top-level header bar provides persistent access to primary appliance power, operating modes, live telemetry, and brightness controls across all devices.

```

┌────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ [⏻] [🛋️ Lamp] [🌙 Sleep] [🎛️ EQ] [🎬 Show] [🎯 Calib] [⚙️ Config] [ℹ️ Info] [🖥️ PC] [💾 Save] [☀️ ────] │
└────────────────────────────────────────────────────────────────────────────────────────────────────────┘

```

---

### 1. Header Control Reference

| Control Button | Element ID / Function | Purpose & Behavior |
| :--- | :--- | :--- |
| **⏻ Master Power** | Master Toggle | Toggles standby mode. Blanks LED pixels, halts animation loops, and de-energizes the hardware mains relay. |
| **🛋️ Lamp Mode** | `#lampModeBtn` | Swaps between **Audio Spectrum Mode** and continuous **Ambient Relaxation Lamp Mode**. |
| **🌙 Sleep** | Auto-Standby Drawer | Sets silence-detection countdown timers (1–30 min) or initiates immediate display sleep. |
| **🎛️ EQ Studio** | Desktop Route (`/eq`) | Opens the 1100px Graphic Equalizer Studio for 16, 32, and 64-band frequency tuning. |
| **🎬 Master Show** | Showcase Sequencer | Opens the playlist sequencer to orchestrate up to 50 automated scenes. |
| **🎯 Calib** | Digital Calibration | Samples 32 frames of room background noise (HVAC, fans) to set noise-floor cutoff thresholds. |
| **⚙️ Config** | Configuration Hub | Opens the 4-tab system management drawer (Wi-Fi, Matrix, Typography, Backups). |
| **ℹ️ Info** | Telemetry Drawer | Live diagnostics: IP/SoftAP addresses, RSSI signal, Uptime, and GPIO Conflict Inspector. |
| **🖥️ PC / 📱 Phone** | Layout Switcher | Switches interface between **Multi-Column Desktop Mode** and **Simulated Mobile Phone View**. |
| **💾 Save Config** | Flash Commit (`NVS`) | **Critical.** Commits active RAM parameters into non-volatile NVS flash memory. |
| **☀️ Brightness** | Master PWM (0–255) | Global foreground equalizer bar and particle brightness slider. |

> [!IMPORTANT]
> **RAM vs. Flash Endurance:** Adjusting sliders, themes, patterns, or speeds alters values in **high-speed RAM only**. This safeguards the microcontroller's NVS flash memory from write fatigue. You must click **`💾 Save Config`** to ensure your changes persist across a power cycle.

---

### 2. Operating Modes (Desktop vs. Mobile)

The dashboard is engineered to provide a responsive, zero-scroll appliance experience.

```

┌───────────────────────────────┬───────────────────────────────┬───────────────────────────────┐
│ COLUMN 1: THEMES & FLOW │ COLUMN 2: EFFECTS & KINETICS │ COLUMN 3: BACKDROP & PEAKS │
├───────────────────────────────┼───────────────────────────────┼───────────────────────────────┤
│ • Interactive Color Wheel │ • Visual Patterns Pill-List │ • Front Backdrop Brightness │
│ • Staged Tri-Zone Swatches │ • 3-Button Control Ribbon: │ • Background Modes Pill-List │
│ • Live Theme Gradient Ribbon │ [Auto] [⚙️ Kinetics] [Rnd] │ • Live Peak Dot Ribbon │
│ • Color Themes Pill-List │ │ • Peak Dot Colors Pill-List │
│ • 3-Button Control Ribbon: │ │ • 3-Button Control Ribbon: │
│ [Auto] [⚙️ Flow] [Rnd] │ │ [Auto] [⚙️ Tuning] [Rnd] │
└───────────────────────────────┴───────────────────────────────┴───────────────────────────────┘

```

#### Multi-Column Desktop Mode (`🖥️ PC Mode`)
* Renders all 3 performance columns simultaneously side-by-side.
* Locked to 100% of the viewport height (`100vh` / `100dvh`) with adaptive flex-height lists—**zero outer page scrollbars**.
* The mobile bottom navigation dock is hidden to maximize workspace.

#### Mobile Phone View (`📱 Phone View`)
* Displays a **single centered active column** (480px max-width) and activates the **60px bottom navigation dock**.
* Tapping bottom tabs (**🎨 Themes**, **✨ Effects**, **🌌 Backdrop**, **🎛️ Equalizer**) swaps columns smoothly without reloading the page.

---
[🏠 Home](Home) | [Next: Column 1 — Themes & Flow →](02-Color-Themes-and-Flow)
