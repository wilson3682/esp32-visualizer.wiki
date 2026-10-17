# 📖 Audio Spectrum Visualizer & Commercial Equalizer Appliance — Documentation Portal

Welcome to the official technical wiki and user manual for the **Professional Audio Spectrum Visualizer & Commercial Equalizer Display Appliance**. 

This comprehensive documentation details the purpose, operation, acoustic DSP pipeline, kinetic animation engines, electrical safeguards, and hardware configuration menus built into the web dashboard and appliance firmware.

---

> [!NOTE]
> All live visual adjustments (themes, patterns, background speeds, and EQ gains) operate in real-time within high-speed RAM to prevent flash memory wear. Remember to commit changes permanently using the **Save Config** (`💾`) button.

---

## 📚 Complete Wiki Page Directory

| Page # | Page File | Title & Description |
| :---: | :--- | :--- |
| **01** | `01-Global-Header-and-Navigation.md` | **[Global Header & Navigation Bar](01-Global-Header-and-Navigation):** Master power toggle, ambient lamp switch, sleep timers, noise floor calibration, config drawer, brightness slider, and RAM vs. NVS save operations. |
| **02** | `02-Studio-Console-Layout-and-Operating-Modes.md` | **[Studio Console Layout & Operating Modes](02-Studio-Console-Layout-and-Operating-Modes):** Desktop multi-column zero-scroll layout vs. mobile single-column view with bottom dock navigation. |
| **03** | `03-Color-Themes-and-Flow-Dynamics.md` | **[Column 1: Color Themes & Flow Dynamics](03-Color-Themes-and-Flow-Dynamics):** 120 color themes, interactive 360° color wheel, tri-zone staging (Lows, Mids, Highs), and 24 directional flow engines. |
| **04** | `04-Visual-Effects-and-Kinetic-Engines.md` | **[Column 2: Visual Effects & Kinetic Engines](04-Visual-Effects-and-Kinetic-Engines):** 37 visual patterns, DSP band resolution (16/32/64 bands), cymatics, particle engines, popcorn cannons, and sacred geometry. |
| **05** | `05-Backdrop-Peak-Dots-and-Live-Acoustics.md` | **[Column 3: Backdrop, Peak Dots & Live Acoustics](05-Backdrop-Peak-Dots-and-Live-Acoustics):** Independent front-panel backdrop brightness, 154 background modes, 120 peak colors, noise gating, and gravity ballistics. |
| **06** | `06-Ambient-Relaxation-Lamp-Mode.md` | **[Ambient Relaxation Lamp Mode](06-Ambient-Relaxation-Lamp-Mode):** Non-reactive procedural room lighting, 7 procedural relaxation shaders, silence-gate bypass, and automatic background state restoration. |
| **07** | `07-Equalizer-Studio-and-Frequency-Tuner.md` | **[Equalizer Studio & Frequency Tuner (/eq)](07-Equalizer-Studio-and-Frequency-Tuner):** 16/32/64-band graphic equalizer rack, 22 factory acoustic curves, 10 band-aware user preset slots, dynamic ceilings, and bin cutoffs. |
| **08** | `08-Master-Show-Playlist-Sequencer.md` | **[Master Show Playlist Sequencer](08-Master-Show-Playlist-Sequencer):** Multi-scene commercial showcase automation (up to 50 scenes) with custom durations, auto-cycle selectors, and boot playback. |
| **09** | `09-Configuration-Hub-and-Safe-Storage.md` | **[Configuration Hub & Safe Storage Management](09-Configuration-Hub-and-Safe-Storage):** Wi-Fi setup, matrix clustering, 8-channel parallel DMA output bus, pin assignments, startup intro typography, and JSON backups. |
| **10** | `10-Telemetry-Diagnostics-and-Hardware-Inspector.md` | **[Appliance Telemetry, Live Diagnostics & Hardware Inspector](10-Telemetry-Diagnostics-and-Hardware-Inspector):** Live system specs, Wi-Fi RSSI indicators, dynamic memory headroom, uptime, wireless OTA, and the Hardware GPIO Conflict Inspector. |
| **11** | `11-Hardware-Wiring-Cluster-Topology-and-Relay-Guide.md` | **[Hardware Wiring, Cluster Topology & Relay Guide](11-Hardware-Wiring-Cluster-Topology-and-Relay-Guide):** High-current 5V parallel bus bars, 16×16 modular cluster chaining, WS2813/WS2815 dual-data wiring, and AC mains relay isolation. |
| **12** | `12-Quick-Tips-Best-Practices-and-Acoustics.md` | **[Quick Tips, Best Practices & Acoustic Setup](12-Quick-Tips-Best-Practices-and-Acoustics):** Essential operation workflows, room acoustic calibration, USB current limits, and transient response optimization. |
| **13** | `13-Health-Advisory-and-Photosensitivity.md` | **[Health Advisory & Photosensitivity Disclaimer](13-Health-Advisory-and-Photosensitivity):** Visual health warnings, photosensitive seizure avoidance, strobe precautions, and limitation of liability. |
| **14** | `License-Activation-and-Pricing.md` | **[License Activation & Pricing](License-Activation-and-Pricing):** Free 2-minute demo mode, hardware MAC ID lookup, permanent unlock, and sales contact. |

---

## ⚡ System Architecture Highlights

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                SYSTEM CONTROL WORKFLOW                                 │
├────────────────────────────────────────────────────────────────────────────────────────┤
│  [Audio Input]  ──▶  [I2S Digital MEMS Mic]                                            │
│                             │                                                          │
│  [DSP Processing] ──▶  [FFT Real-Time Analysis] ──▶ [Dynamic Ceilings & 16-64 Band EQ] │
│                             │                                                          │
│  [Render Engine] ──▶  [Foreground Bars] + [Peak Ballistics] + [Background Shaders]     │
│                             │                                                          │
│  [Output Bus]    ──▶  [Dynamic 8-Channel Parallel DMA Bus] ──▶ [LED Panel Matrix]      │
│                             │                                                          │
│  [Web Dashboard] ──▶  [Zero-Scroll Responsive UI] ──▶ [Real-Time WebSocket / RAM-NVS]  │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

* **Core Processor:** Dual-Core 32-bit Tensilica LX6 microcontroller running at 240 MHz.
* **Audio Sampling:** Low-noise 24-bit/32-bit I2S digital audio bus sampling via INMP441 or commercial controller microphones.
* **Display Engine:** Fast parallel bit-banged / DMA multichannel engine driving WS2812B, SK6812, WS2813, WS2815, and WS2811 matrices.
* **Non-Volatile Storage (NVS):** Safe-write wear leveling memory architecture keeping live tuning in high-speed RAM until explicitly committed.

---

> [!TIP]
> Ready to configure? Head directly to **[01. Global Header & Navigation Bar](01-Global-Header-and-Navigation)** to learn about the master appliance controls.