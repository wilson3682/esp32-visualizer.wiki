# ℹ️ Appliance Telemetry, Live Diagnostics & Hardware Inspector

The **Appliance Telemetry & Diagnostics** modal drawer serves as the central diagnostic HUD for the visualizer. It provides real-time monitoring of Wi-Fi link quality, system uptime, contiguous memory headroom, active display topology, firmware OTA portals, and hardware GPIO pin conflicts.

---

## 🧭 Diagnostics Telemetry HUD Layout

Accessible via the header **`ℹ️ Info`** button:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        ℹ️ APPLIANCE TELEMETRY & HARDWARE SPECS                         │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ Firmware Version:     ver. 1.2                                                         │
│ Active Matrix Grid:   64×24 Grid (1-Ch Bus) • 64 Bands • 1 LED/Band                    │
│ Processor:            Dual-Core 32-Bit High-Performance Processor (240 MHz)           │
│ Flash Storage:        1.9MB Flash Memory (Wireless OTA Active)                         │
│ Dynamic Memory:       ~175KB Contiguous Free RAM                                       │
│ mDNS Address:         http://vumeter.local                                             │
│ Hardware MAC ID:      E0:72:A1:D5:27:B8                                                │
│ SoftAP Address:       192.168.4.1                                                      │
│ Station Network IP:   192.168.1.75                                                     │
│ Wi-Fi Signal (RSSI):  -64 dBm (Strong)                                                 │
│ Appliance Uptime:     135m 58s (or 2h 15m 58s)                                         │
│                                                                                        │
│                [OTA Update (/update)]      [🔄 Restart Appliance]                     │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ HARDWARE GPIO AVAILABILITY & CONFLICT INSPECTOR:                                       │
│ 🔴 Claimed Pins: GPIO 5 (Mic WS) • GPIO 18 (Relay) • GPIO 21 (Mic SCK) • GPIO 26 (SD) │
│ 🟢 Available Safe GPIOs: GPIO 4 • GPIO 13 • GPIO 14 • GPIO 17 • GPIO 22 • GPIO 23 ...  │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 📊 Telemetry Metrics & Diagnostic Indicators

### 1. Firmware & Matrix Topology
* **Firmware Version:** Displays active operating system build revision.
* **Active Matrix Grid:** Summarizes total matrix dimensions (e.g. `64×24`), the active DMA bus channel count, active acoustic band resolution (16, 32, or 64 bands), and column width (LEDs per band).

### 2. Processing & Memory Headroom
* **Processor Architecture:** Dual-Core 32-bit Tensilica LX6 clocked at 240 MHz (Core 0 handles I2S sampling and FFT calculations; Core 1 executes rendering and web serving).
* **Dynamic Memory Headroom:** Reports free contiguous heap RAM (typically `~175KB`). Monitoring this metric confirms system stability during high-demand particle and procedural shader execution.
* **Flash Storage Partition:** Displays available non-volatile flash memory and confirms the active dual-partition OTA table status.

### 3. Network Addressing & Signal Strength (RSSI)
* **mDNS Hostname:** Local discovery address (`http://vumeter.local`) for direct network access without knowing the DHCP IP.
* **Hardware Silicon MAC ID:** Permanent burned-in MAC address identifying the physical ESP32 module.
* **SoftAP Gateway Address:** Factory default gateway IP (`192.168.4.1`) for direct smartphone connection.
* **Station Network IP:** Router-assigned IP on your local network, or `"Not Connected (AP Only)"` when operating standalone.
* **Wi-Fi Signal Strength (RSSI):** Real-time RSSI signal quality badge:
  * 🟢 **Green ($\ge -65\text{ dBm}$):** Strong signal; optimal for low-latency web telemetry and wireless OTA updates.
  * 🟡 **Yellow ($-66\text{ to } -75\text{ dBm}$):** Moderate signal; reliable for dashboard control.
  * 🔴 **Red ($< -75\text{ dBm}$):** Weak signal; web updates may lag. It is recommended to relocate the unit closer to the router before running firmware updates.

### 4. Operational Uptime & System Actions
* **Appliance Uptime:** Real-time counter formatted dynamically into minutes/seconds (`135m 58s`) or hours/minutes/seconds (`2h 15m 58s`).
* **Wireless OTA Update Portal:** Direct link to the `/update` endpoint, enabling wireless over-the-air binary firmware uploads (`.bin`) without a USB cable.
* **🔄 Restart Appliance Button:** Direct software reboot trigger featuring a confirmation prompt to prevent accidental interruptions.

---

## 🔍 Hardware GPIO Availability & Conflict Inspector

The **Hardware GPIO Inspector** actively monitors pin assignments to prevent hardware contention and electrical bus collisions.

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ GPIO CONFLICT INSPECTOR ENGINE                                                         │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 🔴 CLAIMED PINS (Active Hardware Assignments):                                         │
│   • GPIO 5:  Microphone Word Select (WS)                                               │
│   • GPIO 18: AC Mains Power Relay Control                                              │
│   • GPIO 21: Microphone Serial Clock (SCK)                                             │
│   • GPIO 26: Microphone Serial Data (SD)                                               │
│   • GPIO 33: Infrared (IR) Receiver Data                                               │
│   • GPIO 2:  LED Matrix DMA Output Channel 1                                           │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 🟢 AVAILABLE SAFE GPIOs (Open for Additional Output Buses):                            │
│   • GPIO 4, GPIO 13, GPIO 14, GPIO 17, GPIO 22, GPIO 23, GPIO 27                       │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### Safety Features:
1. **Dynamic Pin Cross-Referencing:** Evaluates assignments across the 8-channel parallel LED bus, I2S microphone (WS, SD, SCK), IR sensor, and AC mains relay.
2. **Conflict Warning Banner:** If two peripherals are assigned to the same GPIO (for example, attempting to assign an LED channel to GPIO 18 while GPIO 18 is assigned to the Mains Relay), the inspector triggers a prominent red alert banner and blocks the invalid assignment to protect peripheral hardware.
3. **Safe Pin Enumeration:** Lists all unassigned pins safe for multichannel expansions, excluding strapping pins (GPIO 0, 12, 15) and input-only pins (GPIO 34–39) from output selections.

---

## 🧭 Navigation Quick Links

* ⬅️ **Previous Page:** [09. Configuration Hub & Safe Storage Management](09-Configuration-Hub-and-Safe-Storage)
* ➡️ **Next Page:** [11. Hardware Wiring, Cluster Topology & Relay Guide](11-Hardware-Wiring-Cluster-Topology-and-Relay-Guide)