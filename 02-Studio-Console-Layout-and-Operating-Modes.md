# 🖥️ Studio Console Layout & Operating Modes

The web dashboard is engineered as a high-speed, zero-scroll appliance console. It adapts seamlessly across desktop monitors, studio mixing displays, tablets, and smartphones, ensuring immediate control over all audio and visual parameters without layout shift.

---

## 📐 Console Architecture Overview

The interface is structured into three functional columns flanked by a persistent top control header and an adaptive mobile navigation dock:

```
┌───────────────────────────────┬───────────────────────────────┬───────────────────────────────┐
│ COLUMN 1: THEMES & FLOW       │ COLUMN 2: EFFECTS & KINETICS  │ COLUMN 3: BACKDROP & PEAKS    │
├───────────────────────────────┼───────────────────────────────┼───────────────────────────────┤
│ • Interactive Color Wheel     │ • Visual Patterns Pill-List   │ • Front Backdrop Brightness   │
│ • Staged Tri-Zone Swatches    │ • 3-Button Control Ribbon:    │ • Background Modes Pill-List  │
│ • Live Theme Gradient Ribbon  │   [Auto] [⚙️ Kinetics] [Rnd]  │ • Live Peak Dot Ribbon        │
│ • Color Themes Pill-List      │                               │ • Peak Dot Colors Pill-List   │
│ • 3-Button Control Ribbon:    │                               │ • 3-Button Control Ribbon:    │
│   [Auto] [⚙️ Flow] [Rnd]      │                               │   [Auto] [⚙️ Tuning] [Rnd]    │
└───────────────────────────────┴───────────────────────────────┴───────────────────────────────┘
```

---

## 🖥️ Desktop Multi-Column Mode (`🖥️ PC Mode`)

Desktop mode is designed for wide computer monitors, studio displays, and wall-mounted control tablets.

### Core Desktop Characteristics:
* **Simultaneous 3-Column Display:** Renders Column 1 (Themes), Column 2 (Effects), and Column 3 (Backdrop & Peaks) side-by-side, giving the operator full visual telemetry and real-time control at a glance.
* **Zero-Scroll Viewport Lock:** The entire console locks to 100% of the active viewport height (`100vh` / `100dvh`). There are **no outer browser scrollbars**.
* **Synchronized Baseline Alignment:** Each column dynamically sizes its internal scroll container so all three columns terminate at the exact same bottom line.
* **Independent Column Scrolling:** Long lists (such as the 120 color themes or 154 background shaders) scroll smoothly inside their respective column containers without shifting the header or adjacent columns.
* **Hidden Bottom Dock:** The mobile navigation dock is hidden on desktop to maximize screen space for sliders, gradient ribbons, and lists.

---

## 📱 Mobile Phone View (`📱 Phone View`)

When accessed directly from a smartphone—or when simulated on a desktop via the header toggle—the console transforms into a touch-optimized, single-column workflow.

```
┌──────────────────────────────────────────┐
│             GLOBAL HEADER                │
├──────────────────────────────────────────┤
│                                          │
│        SINGLE ACTIVE COLUMN VIEW         │
│  (Column 1, Column 2, or Column 3)       │
│                                          │
├──────────────────────────────────────────┤
│       60px BOTTOM NAVIGATION DOCK        │
│   [🎨 Themes] [✨ Effects] [🌌 Backdrop]  │
└──────────────────────────────────────────┘
```

### Mobile Layout Details:
* **Single Active Column:** Focuses on one functional column at a time with a centered layout (max-width `480px`) to prevent clutter on small screens.
* **Persistent 60px Bottom Dock:** A fixed, thumb-accessible navigation bar provides instant column switching:
  * **🎨 Themes:** Switches view to Column 1 (Color Themes, Staging Swatches, and Flow Dynamics).
  * **✨ Effects:** Switches view to Column 2 (Visual Patterns and Kinetic Engines).
  * **🌌 Backdrop:** Switches view to Column 3 (Backdrop Shaders, Peak Dots, and Acoustic Tuning).
  * **🎛️ Equalizer:** Direct shortcut to open the Graphic Equalizer Studio drawer.
* **Zero Page Reloads:** Column transitions execute instantly in client-side JavaScript without fetching new HTML or interrupting live audio visualizer telemetry.

---

## 🔄 Desktop vs. Mobile Comparison

| Feature | Desktop Mode (`🖥️ PC`) | Mobile View (`📱 Phone`) |
| :--- | :--- | :--- |
| **Visible Columns** | All 3 columns side-by-side | 1 active column at a time |
| **Outer Page Scroll** | Locked (`100vh` / zero outer scroll) | Fluid container scroll |
| **Bottom Dock** | Hidden (max workspace) | Pinned 60px dock |
| **Master Brightness Slider** | Extended 300px header slider | Full-width dedicated slider |
| **Equalizer Studio Launch** | Top action button & direct URL | Dedicated bottom dock tab |
| **Best Suited For** | Studio monitors, laptops, large tablets | iPhone, Android, small handheld displays |

---

## 🛡️ Telemetry Scroll Protection (Zero-Scroll Snapping)

A common issue in live streaming web dashboards is "scroll hijacking," where periodic telemetry updates force lists to jump back to the top while the user is browsing.

The dashboard uses isolated scroll containers combined with intelligent telemetry decoupling:
1. **Background Polling Isolation:** Incoming status packets (such as auto-cycling themes or backgrounds) update background states in RAM without forcing DOM focus resets.
2. **Deselect on Auto-OFF:** Toggling an auto-cycle off sets selection state to neutral (`selectedIndex = -1`), allowing you to freely browse and inspect styles without the list jumping to the previously active index.
3. **Touch-Target Sizing:** All pill-list buttons, color swatches, and ribbon controls feature a minimum 44px tap target for comfortable mobile operation.

---

## 🧭 Navigation Quick Links

* ⬅️ **Previous Page:** [01. Global Header & Navigation Bar](01-Global-Header-and-Navigation)
* ➡️ **Next Page:** [03. Column 1: Color Themes & Flow Dynamics](03-Color-Themes-and-Flow-Dynamics)