# ⚙️ Configuration Hub & Safe Storage Management

The **Configuration Hub** manages appliance hardware settings, network credentials, display orientation, multichannel LED output buses, digital audio microphone pinouts, startup sequences, and flash backup/restore operations.

---

## 🧭 Hub Interface & Pinned Sub-Navigation

Accessible via the header **`⚙️ Config`** button. The sub-navigation tabs are anchored as a **fixed, pinned sub-header** that remains visible while scrolling:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [📶 Wi-Fi & Device]    [📐 Matrix & Hardware]    [🚀 Startup Intro]    [💾 Backup & Storage]   │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 📶 Tab 1: Wi-Fi & Device Management

Configures local network communication and device identity:

* **Connection Mode:**
  * **Access Point Only (`ESP32_VU_METER`):** Creates an isolated direct Wi-Fi network with a static gateway at `192.168.4.1`.
  * **Connect to Home Wi-Fi (AP + Station Mode):** Connects to your home or studio WLAN while maintaining the backup AP network for failover access.
* **Home Wi-Fi Credentials:** Input fields for network **SSID** and **Password** (supports standard WPA/WPA2/WPA3-Personal security).
* **Network Status:** Displays the active IP address assigned by your local router's DHCP pool.
* **Hardware Identity & Activation:**
  * **Silicon MAC Address:** Displays the permanent factory silicon MAC address with an instant **📋 Copy** button.
  * **Activation Key:** Input box for cryptographic device license activation keys.

---

## 📐 Tab 2: Matrix & Hardware Settings

Houses the core electrical, architectural, and signal distribution settings for the LED panels.

### 1. Matrix Geometry & Power Limiting
* **Grid Dimensions:** Configurable Columns (**16, 32, 48, 64, or 128**) and Row Height (**8 to 64 rows**). Total LED count is calculated and displayed dynamically.
* **Smart 5V Power Limiter:** Sets maximum system current budget from **500 mA (0.5A)** up to **20,000 mA (20A)** in 250 mA increments. Protects thin matrix traces, USB ports, and external power supplies from thermal over-current events by scaling global brightness dynamically when high white/saturated content is drawn.

### 2. Panel Architecture & Mounting Orientation
* **Panel Structure:**
  * *Monolithic Continuous Strip / Sheet:* Continuous zigzag or linear tape installations.
  * *Modular $16\times16$ Panel Cluster:* Modular square tiles chained horizontally or vertically.
* **Mounting Orientation (4-Way Transformation):**
  * `Normal (Floor)`: Default upright configuration.
  * `Flip Vertical (Ceiling)`: Inverts display for ceiling drops without rewiring.
  * `Flip Horizontal (Mirrored)`: Mirrored horizontal axis for teleprompter or mirror backing glass.
  * `Rotate 180°`: Dual-axis inversion for inverted chassis setups.
* **Modular Panel Cluster Settings:**
  * *Panel Interconnect:* Horizontal Snake, Horizontal Progressive, or Vertical Snake.
  * *Internal 16×16 Tile Wiring:* Horizontal Serpentine or Vertical Serpentine.

### 3. LED Chipset Protocol & Color Order
* **Supported Protocols:**
  * **WS2812B / SK6812:** 5V 3-wire single-data lines.
  * **WS2813:** 5V 4-wire dual-data lines with backup data channel.
  * **WS2815:** 12V 4-wire dual-data lines with backup data channel.
  * **WS2811:** 12V / 5V 3-wire external IC systems.
* **Color Order Dispatcher:** Supports `GRB`, `RGB`, `BGR`, `RBG`, `BRG`, and `GBR`. Defaults automatically to **GRB** for WS2812B/WS2813 and **RGB** for WS2815/WS2811.

### 4. Dynamic 8-Channel Parallel DMA Output Bus
Distributes frame rendering across multiple ESP32 hardware output pins:
* Configure anywhere from **1 to 8 hardware parallel output lines**.
* Assign custom GPIO pins and independent LED strip counts per channel.
* **⚖️ Auto-Split Lengths Button:** Calculates and distributes the total LED count evenly across all assigned channels with one touch.

### 5. Digital Audio Microphone Interface
* **Profile 1 — Standard I2S (INMP441 / Prototype):** `WS: GPIO 15`, `SD: GPIO 32`, `SCK: GPIO 14`.
* **Profile 2 — Commercial Controller Unit:** `WS: GPIO 5`, `SD: GPIO 26`, `SCK: GPIO 21`.
* **Custom Definition:** Enables manual assignment of any available ESP32 GPIO.

### 6. Hardware Peripherals
* **Mains Power Relay:** Configurable relay control pin (Default `GPIO 18`) with 3-state control logic:
  * `Disabled`
  * `Active HIGH` (3.3V closes relay; for NPN/MOSFET modules)
  * `Active LOW` (0V ground closes relay; for optocoupler boards)
* **IR Remote Receiver:** Configurable IR sensor pin (Default `GPIO 33`) with master enable/disable toggle.

---

## 🚀 Tab 3: Startup Intro & Typography

Customizes the boot-up sequence executed on display power-on:

* **Typography Engine:**
  * **Standard (5×7 Font):** High-detail font optimized for wide displays (64 or 128 columns).
  * **Compact (3×5 Micro Font):** Ultra-condensed pixel font engineered for 16 and 32-column displays.
* **Custom Greeting Messages:** Two independent 32-character lines (Line 1 Top, Line 2 Bottom) for custom branding or room identifiers.
* **Text Scroll Direction:** Scroll Left, Scroll Right, Scroll Up, Scroll Down, or Centered Static Lock.
* **7 Intro Animation Engines:** *Circular Radial Bloom, Matrix Digital Rain, Dual Laser Sweep, Hyperspace Warp Jump, Plasma Spiral Vortex, Diamond Prism Shutter, and Firework Mortar Explosion.*
* **Timing & Motion Controls:** Text inverted flip, text enable, animation enable, center pause enable, pause duration (1–5s), text scroll speed, and animation execution velocity.
* **Preview Intro Now:** Immediately triggers the startup sequence live on the matrix without rebooting the controller.

---

## 💾 Tab 4: Backup & Safe Flash Storage (`cfgBackup`)

Provides persistence and configuration portability:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        BACKUP & STORAGE ACTIONS                                        │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ [💾 Save General Settings to Flash]                                                   │
│   • Commits sensitivity, noise gate, bleed, active pattern, theme, speeds, and timers │
│   • Writes directly to NVS partition without rebooting the appliance                  │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ CONFIGURATION BACKUP FILE MANAGEMENT:                                                  │
│ [💾 Export Backup (.json)]  ──▶  Downloads spectrum_general_config.json               │
│ [📁 Import Backup (.json)]  ──▶  Restores parameters atomically directly to RAM/Flash  │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ [🔴 Reset All to Factory Defaults]                                                    │
│   • Restores all general spectrum settings and auto-cycle preferences to defaults      │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Context-Aware Reboot Button (`#cfgRebootBtn`)

The Configuration Hub features an intelligent, context-aware reboot trigger:

* **Selective Visibility:** The **`💾 Save Configuration & Reboot`** button appears **only** on tabs that modify low-level hardware registers (*Wi-Fi & Device* and *Matrix & Hardware*). It is hidden on *Startup Intro* and *Backup & Storage*.
* **Guaranteed Pin Persistence:** When clicked, modified hardware variables are committed directly to active RAM before writing to NVS, ensuring that GPIO pins (`relayPin`, mic pins, IR pin, bus routing) and orientation settings never revert to defaults during system restarts.

---

## 🧭 Navigation Quick Links

* ⬅️ **Previous Page:** [08. Master Show Playlist Sequencer](08-Master-Show-Playlist-Sequencer)
* ➡️ **Next Page:** [10. Appliance Telemetry, Live Diagnostics & Hardware Inspector](10-Telemetry-Diagnostics-and-Hardware-Inspector)