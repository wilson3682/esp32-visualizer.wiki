# 🎛️ Equalizer Studio & Frequency Tuner (`/eq`)

The **Equalizer Studio & Frequency Tuner** is a dedicated 1100px wide studio rack interface for laboratory-grade acoustic signal conditioning. It provides granular control over individual frequency band gains, dynamic range ceilings, and FFT bin boundary cutoffs across 16, 32, and 64-band configurations.

---

## 🧭 Studio Rack Interface Layout

Accessible via the header **`🎛️ EQ`** button or directly via browser path `http://<device-ip>/eq`:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [💾 Save to Flash]  [🎯 Calibrate]  [🟡 Revert]  [🔴 Reset]  │ Active: 32 Bands │ Saved: vocal_air │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 🎤 VOCAL PROFILES: [Vocal Clarity Pro] [Warm Acoustic] [Pop Lead] [Vocal Air & Breath] ... │
│ 🎵 GENRE PROFILES: [Club Deep Bass] [R&B/808s] [Rock Attack] [Lo-Fi Chill] [EDM Synth] ... │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ ⭐ USER CUSTOM PRESETS: [⭐ Custom 1] [⭐ Custom 2] [☆ Custom 3] ... [💾 Save Slot] [Export] │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ GRAPHICAL FREQUENCY SLIDERS: [1. bandEQ] [2. minBandCeilings] [3. bandCutoffs]         │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## ⚡ 1. Studio Action Bar & Real-Time Telemetry

* **💾 Save to Flash:** Commits live EQ gain curves, ceiling arrays, and frequency bin boundaries directly into non-volatile NVS flash memory (`bEQ_<bands>`, `bCeil_<bands>`, and `bCut_<bands>`). Curves persist permanently across restarts.
* **🎯 Calibrate Noise Floor:** Initiates a 32-frame room acoustic sample following a settling flush, automatically calculating baseline noise floors per band.
* **🟡 Revert:** Discards unsaved RAM adjustments and restores all sliders to the last state saved in flash memory.
* **🔴 Reset:** Restores all band curves to the factory-calibrated `"vocal_air"` baseline.
* **Active Band Badge:** Indicates the active DSP resolution (**16 Bands**, **32 Bands**, or **64 Bands**), determined by the *LEDs per Band* column width in Column 2.
* **Saved Profile Indicator:** Displays the name of the currently loaded profile or user slot.

---

## 🎤 2. Pre-Calibrated Acoustic Profiles (22 Presets)

The studio rack includes 22 factory curves tuned for vocal playback, spoken word, and specific musical genres:

### Vocal & Spoken Word Profiles (11 Profiles)
| Profile Name | Acoustic Character & Application |
| :--- | :--- |
| **Vocal Air & Breath** | *(Factory Default)* Adds high-shelf brilliance and harmonic presence, highlighting vocal air and acoustic details without clipping. |
| **Vocal Clarity Pro** | Studio broadcast tuning; gentle low-end attenuation with a boosted mid-band presence for crisp, clear vocal lines. |
| **Warm Acoustic** | Gentle warmth emphasizing wood resonance for acoustic guitars, cellos, and intimate singer-songwriter arrangements. |
| **Pop Diva Lead** | High-energy center-forward curve tuned for modern commercial pop vocals and bright synthesizers. |
| **Crisp Speech** | High speech intelligibility profile with steep low-cut filtering, designed for podcasts, audiobooks, and talk radio. |
| **Punchy Rap** | Aggressive vocal attack profile balanced against heavy low-end kick-drum separation. |
| **Female Lead** | High-mid peaking curve tuned around 1.5 kHz to 4.5 kHz to follow soprano and mezzo-soprano fundamentals. |
| **Baritone Male** | Warm chest-resonance emphasis tuned to capture 120 Hz to 350 Hz vocal weight without muddying the mix. |
| **Intimate Whisper** | High-sensitivity curve designed to visualize quiet ASMR, soft voice recordings, and delicate acoustics. |
| **Broadcast Radio** | Classic FM radio limiter curve: compressed dynamic range, crisp top end, and rounded low-mids. |
| **De-Esser** | Notch profile reducing harsh 6 kHz to 8 kHz sibilance frequencies to prevent visual flickering on cymbal crashes. |

### Music & Genre Profiles (11 Profiles)
| Profile Name | Acoustic Character & Application |
| :--- | :--- |
| **Video Match** | Balanced multi-media curve designed for YouTube, movies, and gaming dialogue. |
| **Flat Sweep (1.0)** | Pure scientific reference line ($1.0\times$ linear gain across all bands) with zero EQ coloration. |
| **Club Deep Bass** | Steep sub-bass boost peaking at 40 Hz to 80 Hz, optimized for high-energy house, techno, and club sound systems. |
| **R&B / 808s** | Tuned for modern trap and R&B, providing maximum excursion on low-frequency 808 sub-bass drops. |
| **Rock & Metal** | Mid-scooped profile with boosted kick and cymbal bands for aggressive guitar riffs and drum solos. |
| **Lo-Fi Chill** | Rolled-off sub-bass and mellowed high frequencies simulating vintage analog tape warmth. |
| **Classical** | Wide dynamic range curve allowing symphonic crescendos to soar while maintaining sensitivity during quiet violin passages. |
| **EDM Synthwave** | Multi-band emphasis designed to track aggressive saw-wave synth leads and sidechained kick transients. |
| **Fingerstyle** | Delicate response profile capturing string snaps, fingernail harmonics, and acoustic guitar tap transients. |
| **Sub Monster** | Extreme low-end enhancement for testing subwoofers and showing deep bass movement. |
| **Tube Warmth** | Simulates vacuum-tube audio saturation curves, adding analog harmonic depth across the mid frequencies. |

---

## ⭐ 3. Band-Aware Custom User Presets (10 Slots per Tier)

The appliance provides 10 independent user-programmable preset slots per band resolution tier.

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ 16-Band Tier (10 Slots)  │  32-Band Tier (10 Slots)  │  64-Band Tier (10 Slots)        │
│ [⭐ Slot 1: Rock Live ]   │ [⭐ Slot 1: EDM Club  ]   │ [⭐ Slot 1: Hi-Res Studio]      │
│ [⭐ Slot 2: Podcast   ]   │ [☆ Slot 2: (Empty)    ]   │ [⭐ Slot 2: Symphonic   ]      │
│ [☆ Slot 3: (Empty)    ]   │ [☆ Slot 3: (Empty)    ]   │ [☆ Slot 3: (Empty)      ]      │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

* **Isolated Memory Tiers:** Curves for 16, 32, and 64-band modes are saved into separate flash arrays. Tuning a 32-band curve will never overwrite a saved 64-band profile.
* **Visual Status Indicators:** Active slots containing saved data display a filled star (`⭐`), while unassigned slots display an outline (`☆`).
* **Custom Slot Renaming:** Select a slot (1–10), type a personalized name into the text box (e.g., `"Subwoofer Rig"`), and click **💾 Save Slot**.
* **💾 Export Presets (`.json`):** Downloads all 10 presets for the active band count into an external backup file (e.g., `custom_presets_32bands.json`).
* **📁 Import Presets (`.json`):** Restores saved curves directly into flash memory from an exported backup file.

---

## 🎚️ 4. Graphical Frequency Slider Matrix

The frequency matrix contains three sub-tabs that control the DSP processing chain:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ [ Sub-Tab 1: bandEQ ]       [ Sub-Tab 2: minBandCeilings ]   [ Sub-Tab 3: bandCutoffs ]│
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### Sub-Tab 1: Acoustic EQ Gains (`bandEQ`)
* **Gain Adjustment:** Provides individual gain sliders ranging from **$0.2\times$ (attenuation) to $3.0\times$ (boost)** per band.
* **Frequency Band Readouts:** Each slider displays its specific frequency coverage (e.g., `24-48Hz`, `125-250Hz`, `4.5-6.2kHz`).
* **Color-Coded Acoustic Zones:**
  * 🔴 **Red Sliders:** Bass & Sub-Bass (Lows).
  * 🟡 **Yellow Sliders:** Vocal Fundamental & Instrument Core (Mids).
  * 🔵 **Cyan Sliders:** Percussion, Air & Harmonics (Highs).

### Sub-Tab 2: Dynamic Ceilings (`minBandCeilings`)
* **Range:** Configurable from **$2,000$ to $28,000$ ADC units** per band.
* **Purpose:** Sets the ceiling threshold required for a column to reach 100% matrix height.
* **Audio Balance:** High frequencies naturally carry less acoustic energy than low frequencies. Dynamic ceilings allow you to lower the required energy threshold on treble bands so cymbals dance at full height without boomy bass pinning low-end bars to the ceiling.

### Sub-Tab 3: Frequency Bin Cutoffs (`bandCutoffs`)
* **FFT Bin Assignment:** Defines the exact fast Fourier transform bin boundaries dividing each column.
* **Strict Monotonic Safety:** Sliders enforce strictly increasing values to guarantee bands cannot overlap or invert.
* **High-Frequency Cap:** Boundaries are capped at **Bin 216 ($5,062.5\text{ Hz}$)**, concentrating the visualization across the musical spectrum where audio energy is most active.
* **Smooth UI Dragging:** Slider movements use throttled event dispatches without rebuilding DOM elements, maintaining pointer capture and responsive adjustments.

---

## 🧭 Navigation Quick Links

* ⬅️ **Previous Page:** [06. Ambient Relaxation Lamp Mode](06-Ambient-Relaxation-Lamp-Mode)
* ➡️ **Next Page:** [08. Master Show Playlist Sequencer](08-Master-Show-Playlist-Sequencer)