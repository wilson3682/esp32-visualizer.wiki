# 💡 Quick Tips, Best Practices & Acoustic Setup

This operational guide provides essential workflows, troubleshooting techniques, and acoustic tuning recommendations to help you get the most out of your audio spectrum visualizer.

---

## 🧭 Core Workflow Summary

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              RECOMMENDED SYSTEM WORKFLOW                               │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 1. Zero Noise Floor ──▶ Run Room Noise Calibration [🎯 Calib] in a quiet room          │
│ 2. Set Gain Limits  ──▶ Dial Master Sensitivity & Dynamic Ceilings to avoid clipping   │
│ 3. Style & Test     ──▶ Select Visual Pattern, Color Theme, and Flow Direction in RAM  │
│ 4. Commit to Flash  ──▶ Press [💾 Save Config] to write parameters permanently to NVS  │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## ⚡ Essential Best Practices

### 1. Committing Looks to Non-Volatile Flash Memory
* **High-Speed RAM Staging:** As you explore patterns, themes, backgrounds, or animation speeds, adjustments apply immediately in high-speed RAM without delay.
* **Flash Wear Protection:** The microcontroller avoids writing every slider tick to flash memory, protecting the NVS partition from memory degradation.
* **Saving Preferences:** Once you dial in a look you like, click the **`💾 Save Config`** button in the global header (or **`💾 Save General Settings to Flash`** under Tab 4 of the Configuration Hub). Saved settings load automatically on boot.

---

### 2. Room Acoustic Calibration & Noise Gate Tuning
* **Eliminating Idle Bounce:** If the equalizer bars bounce when no music is playing, ambient room noise (such as computer fans, air conditioning, or traffic) is crossing the audio threshold.
* **One-Touch Calibration:** Ensure the room is quiet and click the **`🎯 Calib`** button in the header. The system analyzes ambient background noise across 32 digital audio frames and establishes baseline cutoff thresholds for every band.
* **Manual Noise Gating:** If occasional low-level hum persists, navigate to **Column 3 $\to$ ⚙️ Tuning & Peaks** and increase the **Noise Gate Filter** slider (default is `6`, representing 300 digital units).

---

### 3. USB Current Limiting & Electrical Protection
* **Preventing Brownouts:** Addressable LED matrices can draw significant power when displaying bright white content. Powering a large matrix from a standard 500 mA computer USB port or low-power phone charger can cause brownout crashes.
* **Smart Current Limiter:** Navigate to **`⚙️ Config` $\to$ `📐 Matrix & Hardware`** and adjust the **Smart 5V Power Limiter**:
  * Set to **`1000 mA (1.0A)`** or **`500 mA (0.5A)`** when powered strictly via USB.
  * Increase up to **`20,000 mA (20A)`** only when connected to a dedicated high-current external power supply.

---

### 4. Acoustic Signal Conditioning for Different Genres

| Genre / Audio Type | Recommended Sensitivity | Noise Gate | Band Bleed | Suggested Visual Engine |
| :--- | :---: | :---: | :---: | :--- |
| **High-Energy Electronic / Club** | `30–45` | `8–10` | `20%–35%` | *Center-Out Bars (3)* or *Popcorn Cannons (13)* with sharp transients. |
| **Acoustic Guitar & Vocal Jazz** | `65–85` | `4–6` | `50%–65%` | *Standard Bars (0)* or *Liquid Silk Waves (30)* with high bleed. |
| **Podcasts & Dialogue** | `50–70` | `10–14` | `40%` | *Broadcast Radio* EQ profile with *Falling Gravity Peak Dots*. |
| **Ambient / Meditation** | `40–60` | `4` | `70%–85%` | *Bioluminescent Bubbles (12)* or *Cymatics (27)* with slow orbital drift. |

---

### 5. Physical Microphone Isolation
* **Mechanical Decoupling:** MEMS digital microphones (like the INMP441) are sensitive to physical enclosure vibrations. If your visualizer is mounted inside the same chassis as a subwoofer or studio monitor, acoustic bass energy will couple mechanically through the chassis into the microphone silicon.
* **Remedy:** Mount the microphone breakout board using a small strip of closed-cell foam or silicone tape to isolate it from physical cabinet vibration.

---

### 6. Using Simulated Phone View on Large Screens
* When monitoring the display from a laptop or desktop monitor, you can switch the interface from the expanded 3-column studio layout into a compact mobile app view.
* Click **`🖥️ PC Mode`** in the header to toggle into **`📱 Phone View`**. This constrains the layout to a centered 480px column and enables the 60px bottom navigation dock for compact operation.

---

## 🧭 Navigation Quick Links

* ⬅️ **Previous Page:** [11. Hardware Wiring, Cluster Topology & Relay Guide](11-Hardware-Wiring-Cluster-Topology-and-Relay-Guide)
* ➡️ **Next Page:** [13. Health Advisory & Photosensitivity Disclaimer](13-Health-Advisory-and-Photosensitivity)