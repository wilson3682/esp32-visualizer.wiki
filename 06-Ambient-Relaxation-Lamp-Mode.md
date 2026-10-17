# 🛋️ Ambient Relaxation Lamp Mode

**Ambient Relaxation Lamp Mode** transforms the visualizer into a luxury architectural mood lamp. When you are not playing music, the appliance shifts from reactive audio spectrum analysis to continuous, soothing ambient illumination suitable for studio backdrops, living spaces, and bedroom nightlights.

---

## 🧭 Operational State Architecture

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        AMBIENT RELAXATION LAMP MODE (🛋️)                               │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ • Digital MEMS Audio Stream Muted & Bypassed                                           │
│ • Equalizer Bars, Peak Dots, and Projectile Sparks Suppressed                          │
│ • Acoustic Silence Gating Bypassed (Full-Panel Continuous Illumination)                │
│ • 7 Procedural Relaxation Shaders: Fire, Snow, Fireflies, Caustics, Aurora, Slime, Lava │
│ • 120 Flowing Theme Canvases Available as Relaxation Light                             │
│ • Auto-Background Memory (Restores Spectrum Setup upon Exiting)                        │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

Lamp Mode can be engaged at any time via:
* The **`🛋️ Lamp`** button in the global header bar (`#lampModeBtn`).
* The serial/API ASCII character command `'%'`.
* The WebSocket / HTTP REST JSON command `{"cmd": "toggle_lamp"}`.

---

## ⚙️ Core Architectural Features

### 1. Zero Audio Sensitivity & Muted I2S Stream
In standard spectrum mode, high-gain microphones pick up ambient conversation, computer keyboards, footsteps, or television audio, causing distracting needle spikes. 
* Entering Lamp Mode immediately mutes the I2S digital audio pipeline.
* FFT processing and bar rendering are paused, preventing ambient room sounds from triggering the display.

### 2. Silence-Gate Bypass (Continuous Illumination)
Standard spectrum visualizer backgrounds are tied to audio transients—when the music stops, the background layer gently decays to pitch black.
* Lamp Mode completely bypasses silence gating.
* The selected procedural shader or flowing theme canvas remains illuminated at all times regardless of acoustic silence.

### 3. Pitch-Black Protection
If the visualizer background was set to **Mode 0 (Pure Pitch Black)** prior to activating Lamp Mode:
* The firmware automatically elevates the display to **Mode 1 (Active Theme Flow Canvas)** or your previously selected relaxation shader.
* This ensures the appliance never turns on into total darkness when the user requests light.

### 4. Background State Memory Restoration
When transitioning between party/music sessions and ambient relaxation, you do not need to reconfigure your background settings manually:
* When Lamp Mode is activated, the appliance caches your previous `autoChangeBg` state and active spectrum background ID in RAM.
* When you exit Lamp Mode to resume music visualization, the firmware automatically restores your previous background preferences and auto-cycle timers.

---

## 🌌 Procedural Relaxation Shaders (Modes 27–33)

While all 154 background modes can run in Lamp Mode, seven specialized procedural shaders were engineered specifically for non-reactive relaxation lighting:

| Mode ID | Shader Name | Algorithm & Visual Experience | Ideal Use Case |
| :---: | :--- | :--- | :--- |
| **27** | **Convective Thermal Fire** | Fixed-point integer heat map simulating a high-speed convective draft (`nowMs/5`). Produces organic licking flames rising **75% to 85% of total matrix height** above a glowing bed of floor embers. | Fireplace mantle simulation, cozy evening relaxation, warm studio fill. |
| **28** | **Winter Blizzard & Snow** | Dual-layer particle simulation with independent falling snowflake velocities, simulated wind gusts, and floor frost accumulation. | Calming cool white/blue winter ambience; gentle nightlight. |
| **29** | **Bioluminescent Fireflies** | Non-colliding harmonic wander paths with organic acceleration, executing Gaussian radial glow stamping directly into the framebuffer with zero floating-point overhead. | Subtle bedroom lighting, organic meditative backdrop. |
| **30** | **Concentric Water Caustics** | Trigonometric interference rings simulating raindrops falling onto calm water, producing expanding wave caustics. | Deep focus, reading, calm ambient background. |
| **31** | **Prismatic Aurora Waves** | Continuous non-wrapping multi-sine wave displacement simulating the Northern Lights across polar geomagnetic skies. | Atmospheric mood lighting for modern gaming setups and creative spaces. |
| **32** | **Organic Slime / Mold Flow** | Continuous 16-bit noise field with smooth coordinate drift, producing evolving biomorphic cellular forms. | Abstract chill-out lounges, low-key background motion. |
| **33** | **Neon Cyber Lava Fluid** | Viscous fluid convection simulation featuring hot-magenta fluid blobs, bright electric-cyan boundary sheens, and an amber thermal core. | Vibrant retro-synthwave accent lighting and creative studios. |

---

## 🎨 120 Flowing Theme Canvases (Modes 34–153)

In addition to procedural shaders, any of the **120 Color Themes** can be deployed as an ambient room lamp.

* Selecting Modes 34 through 153 projects the corresponding color theme across the full panel ($34 + \text{themeIndex}$).
* The lamp utilizes the active **Flow Direction Engine (0–23)**, allowing you to project static color gradients, gentle horizontal washes, diagonal drift, or slow radial blooms.

---

## 💡 Recommended Settings for Relaxation Lighting

1. **Backdrop Luminance:** Keep the **Backdrop Brightness Slider** set between `5` and `15` for a soft ambient glow that won't overwhelm a dark room.
2. **Master Brightness:** Adjust the **☀️ Master Brightness Slider** down to roughly `20%–40%` when using Lamp Mode as a bedside nightlight.
3. **Cycle Through Canvases:** Turn **Auto Bgrn** ON with **Order: Random** and set the **Background Cycle Interval** to `30s` or `60s` to slowly morph between ambient scenes throughout the evening.

---

## 🧭 Navigation Quick Links

* ⬅️ **Previous Page:** [05. Column 3: Backdrop, Peak Dots & Live Acoustics](05-Backdrop-Peak-Dots-and-Live-Acoustics)
* ➡️ **Next Page:** [07. Equalizer Studio & Frequency Tuner (/eq)](07-Equalizer-Studio-and-Frequency-Tuner)