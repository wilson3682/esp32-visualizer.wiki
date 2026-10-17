# 📘 Hardware Wiring, Cluster Topology & Relay Guide

This technical guide covers the physical assembly, signal routing, power distribution, and electrical safeguards required to construct and wire LED matrices for the audio visualizer appliance.

---

## 🎛️ Architecture Quick Links

Access this reference directly inside the web dashboard by navigating to **`⚙️ Config` $\to$ `📐 Matrix & Hardware` $\to$ `📘 Open Wiring & Cluster Guide`**.

---

## 1. Monolithic Continuous Strip Wiring (Vertical Serpentine)

When assembling a custom visualizer using continuous addressable LED strip rolls (e.g. 60 or 144 LEDs/m), strips are routed vertically in an alternating up-and-down serpentine zigzag:

```
[Top]     (15) ───▶ (16)     (47) ───▶ (48)
           ▲         │        ▲         │
           │         │        │         │
           │         ▼        │         ▼
[Bottom]  (0)       (31) ───▶ (32)     (63)
          DIN     [Col 1]   [Col 2]   [Col 3]
         [Col 0]
```

### Signal Progression:
1. **DIN (Data In):** Injected at bottom-left corner (`Pixel 0`, Column 0).
2. **Column 0:** Climbs vertically from bottom to top (`Pixels 0 to 15`).
3. **Column 1:** Bridges across at the top, descending from top to bottom (`Pixels 16 to 31`).
4. **Column 2:** Bridges at the floor, climbing from bottom to top (`Pixels 32 to 47`).
5. **Column 3:** Descends from top to bottom (`Pixels 48 to 63`).

*In the dashboard, configure this topology by setting **Panel Structure** to `Monolithic Sheet / Continuous Strip` with `Vertical Serpentine` layout.*

---

## 2. Modular $16\times16$ Panel Cluster Assembly (Horizontal Snake)

For commercial grid displays built from standard modular $16\times16$ WS2812B/WS2815 square tiles, panels are tiled horizontally and vertically:

```
Row 1 (Top):     [Panel 7] ◀── [Panel 6] ◀── [Panel 5] ◀── [Panel 4]
                                                              ▲
                                                              │ (Daisy-chain loop up)
Row 0 (Bottom):  [Panel 0] ──▶ [Panel 1] ──▶ [Panel 2] ──▶ [Panel 3]
                    ▲
                   DIN (From ESP32 GPIO)
```

### Assembly Guidelines:
* **Panel Data Chaining:** Connect the output port (`DOUT`) of Panel 0 to the input port (`DIN`) of Panel 1. Follow the snake route row by row.
* **Standard Supported Resolutions:**
  * **$16\times16$:** 1 Panel (256 LEDs)
  * **$16\times32$:** 2 Panels (512 LEDs)
  * **$16\times48$:** 3 Panels (768 LEDs)
  * **$32\times64$:** 8 Panels ($2\times4$ grid, 2,048 LEDs)
  * **$48\times64$:** 12 Panels ($3\times4$ grid, 3,072 LEDs)
  * **$64\times64$:** 16 Panels ($4\times4$ grid, 4,096 LEDs)
  * **$32\times128$:** 16 Panels ($2\times8$ grid, 4,096 LEDs)

---

## ⚡ 3. High-Current 5V Parallel Power Distribution

> [!WARNING]
> **FIRE & HARDWARE SAFETY WARNING:**  
> Never daisy-chain high-current 5V DC power in series across thin flexible PCB traces. Running full current through flexible copper tracks will cause severe voltage drop (dimming, flickering, and red-shifting at the end of the line) and can melt copper tracks or cause an electrical fire.

```
           ┌──────────────────────────────────────────────┐
  +5V ─────┼───────┬──────────────┬──────────────┬────────┤ (+5V Parallel Bus Bar)
           │       │ +5V          │ +5V          │ +5V    │
        [ESP32] [Panel 0]      [Panel 1]      [Panel 2]  ...
           │       │ GND          │ GND          │ GND    │
  GND ─────┼───────┴──────────────┴──────────────┴────────┤ (GND Parallel Bus Bar)
           └──────────────────────────────────────────────┘
```

### Power Injection Rules:
1. **Parallel Bus Bar:** Install a heavy-gauge copper bus bar or terminal distribution block fed by 14–16 AWG power wire from the main 5V DC power supply.
2. **Dedicated Feeds:** Run independent pairs of 5V and GND wires directly from the bus bar to **every individual $16\times16$ panel**.
3. **Common Ground:** The ESP32 ground pin **must** be connected directly to the LED power supply Ground (GND). A missing ground reference will cause erratic flickering and data corruption.

---

## 🔌 4. Hardware Mains AC Relay Wiring & Polarity

The firmware includes dedicated control logic for an external AC mains power relay. This allows the ESP32 to physically cut high-voltage AC power to the LED power supplies during standby, eliminating transformer hum, idle coil whine, and vampire power consumption.

```
  ESP32 GPIO 18 ─────────▶ Relay IN
  ESP32 3.3V / 5V ───────▶ Relay VCC
  ESP32 GND ─────────────▶ Relay GND

  Relay COM / NO ────────▶ Switches Live 120V/240V AC to LED Power Supplies
```

### Relay Trigger Polarities:
* **Active HIGH (Mode 1):** Configured for standard NPN transistor or logic-level MOSFET relay boards. Driving the GPIO to 3.3V closes the relay; 0V opens the relay.
* **Active LOW (Mode 2):** Configured for optically isolated relay boards. Pulling the GPIO to 0V ground closes the relay; 3.3V opens the relay.

---

## 🛡️ 5. Smart LED 4-Wire Dual-Data Backup Wiring (WS2813 / WS2815)

WS2813 (5V) and WS2815 (12V) chipsets feature redundant backup data channels. If a single LED pixel fails, downstream pixels continue to receive data without interruption.

```
ESP32 GPIO ────▶ [DIN] Panel 1 [DOUT] ────────▶ [DIN] Panel 2 [DOUT] ──▶ ...
GND ───────────▶ [BIN] Panel 1 [BOUT] ──┬─────▶ [BIN] Panel 2 [BOUT] ──▶ ...
                                        │
                       (Backup Data Jump)
```

### Wiring Instructions:
1. **First Panel Input:** Connect the ESP32 data pin to `DIN`. Connect the backup input line (`BIN`) on the first panel directly to **GND**.
2. **Subsequent Panels:** Wire `DOUT` of Panel 1 to `DIN` of Panel 2, and wire `BOUT` (Backup Data Out) of Panel 1 to `BIN` (Backup Data In) of Panel 2.

> [!CAUTION]
> **WS2815 12V VOLTAGE HAZARD:**  
> WS2815 and 12V WS2811 strips require **12V DC** on their power rails. Connecting 12V directly to the ESP32 (VCC or GPIOs) will permanently destroy the microcontroller. The ESP32 must be powered via a 5V buck converter or USB port, sharing only the Ground (GND) line with the 12V power supply.

---

## 🧭 Navigation Quick Links

* ⬅️ **Previous Page:** [10. Appliance Telemetry, Live Diagnostics & Hardware Inspector](10-Telemetry-Diagnostics-and-Hardware-Inspector)
* ➡️ **Next Page:** [12. Quick Tips, Best Practices & Acoustic Setup](12-Quick-Tips-Best-Practices-and-Acoustics)