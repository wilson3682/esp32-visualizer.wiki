# 🎛️ Global Header & Navigation Bar

The **Global Header & Navigation Bar** is pinned to the top of the web interface across all views. It provides real-time status indication, access to master hardware power, modal control drawers, operational mode toggles, flash memory persistence, and display brightness.

---

## 🧭 Header Overview & Button Layout

```
┌────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ [⏻] [🛋️ Lamp] [🌙 Sleep] [🎛️ EQ] [🎬 Show] [🎯 Calib] [⚙️ Config] [ℹ️ Info] [🖥️ PC]   [💾 Save] [☀️ ────] │
└────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

The header organizes primary actions into distinct clusters: system-level state toggles on the left, specialized modal drawers in the center, and persistence/luminance controls on the right.

---

## 🔘 Controls & Functions Reference

### 1. ⏻ Master Power Button
* **Visual States:** Enlarged circular status ring that illuminates in **glowing emerald green** when active and **crimson red** when in standby.
* **Functional Behavior:**
  * **Pixel Blanking:** Instantly sets all LED pixels to black across all channels.
  * **DSP & Physics Pause:** Pauses FFT sampling, mathematical transformations, and particle simulations to free CPU resources.
  * **Hardware Mains AC Relay Cutoff:** Immediately de-energizes the external relay GPIO line, cutting AC mains line power to external 5V/12V LED power supplies to eliminate idle coil whine and vampire draw.

---

### 2. 🛋️ Lamp Mode Toggle (`#lampModeBtn`)
* **Purpose:** Toggles the unit between **Audio Spectrum Visualizer Mode** and **Ambient Relaxation Lamp Mode**.
* **Behavior:**
  * Mutes the digital I2S audio stream.
  * Suppresses equalizer bars, floating dots, and projectile sparks.
  * Bypasses acoustic silence gating so the active ambient shader illuminates the matrix continuously.
  * Saves the current auto-background state to RAM and restores it when exiting Lamp Mode.

---

### 3. 🌙 Sleep / Auto-Standby
* **Purpose:** Opens the **Auto-Standby & Silence Detection** drawer.
* **Features:**
  * **Silence Timeout Slider:** Configures automatic power-down after 1 to 30 minutes of continuous audio silence.
  * **Manual Display Sleep:** Instantly triggers software sleep without cutting AC relay power.

---

### 4. 🎛️ Equalizer Studio (`/eq`)
* **Visibility:** Displayed on desktop screens (available via bottom navigation dock on mobile).
* **Purpose:** Opens the 1100px wide **Graphic Equalizer Studio** for 16, 32, and 64-band frequency response tuning, dynamic ceiling calibration, and preset storage.

---

### 5. 🎬 Master Show Sequencer
* **Purpose:** Launches the automated **Showcase Playlist Sequencer**.
* **Capabilities:** Configure and schedule up to 50 consecutive scenes with custom patterns, themes, backgrounds, speeds, and transition durations.

---

### 6. 🎯 Calib (Noise Floor Calibration)
* **Purpose:** Eliminates visual noise caused by ambient room hum, air conditioning, computer fans, or electrical ground noise.
* **Execution Process:**
  1. Flushes the FFT pipeline over a brief settling interval.
  2. Samples 32 consecutive frames of ambient audio data across the full frequency spectrum.
  3. Establishes per-band cutoff floors so the visualizer remains flat during silence.

> [!TIP]
> Run calibration when the room is in its typical resting state (e.g., HVAC running, no music playing).

---

### 7. ⚙️ Config (Configuration Hub)
* **Purpose:** Opens the 4-tab hardware setup drawer:
  * **📶 Wi-Fi & Device:** Network credentials, SoftAP configuration, and hardware licensing.
  * **📐 Matrix & Hardware:** Matrix dimensions, current limiter, bus channel routing, LED chipsets, and peripheral GPIO pins.
  * **🚀 Startup Intro:** On-screen boot text, typography styles, and intro animations.
  * **💾 Backup & Storage:** Complete configuration export/import (`.json`) and factory reset tools.

---

### 8. ℹ️ Info (Appliance Telemetry & Diagnostics)
* **Purpose:** Opens the live diagnostic HUD showing:
  * Hardware MAC address, station IP, and SoftAP address.
  * Wi-Fi RSSI signal quality badge (Green: $\ge -65\text{ dBm}$, Yellow: $-66\text{ to } -75\text{ dBm}$, Red: $< -75\text{ dBm}$).
  * Contiguous free RAM headroom and dynamic uptime counter.
  * OTA firmware update portal link (`/update`).
  * Dedicated software reboot button.
  * Real-time **Hardware GPIO Conflict Inspector**.

---

### 9. 🖥️ PC Mode / 📱 Phone View Toggle
* **Visibility:** Desktop monitors and wide displays.
* **Function:** Switches the UI between:
  * **🖥️ PC Mode:** Multi-column view with all 3 performance columns displayed side-by-side (zero outer page scrollbars).
  * **📱 Phone View:** Simulated mobile layout with a single active column and bottom navigation dock.

---

### 10. 💾 Save Config Button
* **Critical Operation:** The appliance operates on a **RAM-first architecture**.
  * Adjustments made to sliders, color themes, patterns, and speeds take effect immediately in high-speed RAM.
  * RAM changes are temporary and will be lost on reboot or power cycle.
  * Clicking **💾 Save Config** commits current parameters to non-volatile flash memory (NVS).

> [!IMPORTANT]
> Always click **💾 Save Config** once you have dialed in your preferred visual settings to ensure they persist across reboots.

---

### 11. ☀️ Master Matrix Brightness Slider
* **Range:** `0` (Off) to `255` (100% Full Luminance).
* **Behavior:** Directly controls foreground LED intensity (equalizer bars, peak dots, and particles).
* **Form Factor:**
  * **Desktop:** Extended 300px slider integrated into the right side of the header.
  * **Mobile:** Full-width slider docked beneath the status bar.

---

### 12. Dynamic Status Ribbon
* **Location:** Directly beneath the header buttons.
* **Function:** Displays contextual feedback in real time when settings change, presets load, noise calibration executes, or flash write operations complete.

---

## 🧭 Navigation Quick Links

* ⬅️ **Previous Page:** [Home (Documentation Portal)](Home)
* ➡️ **Next Page:** [02. Studio Console Layout & Operating Modes](02-Studio-Console-Layout-and-Operating-Modes)