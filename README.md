# NarmadaPulse Jabalpur — Project Narmada (Problem Statement 03)

> **Simulated Data Notice:** *Prototype using sample & simulated data — predictions and alerts are simulated.*

**NarmadaPulse Jabalpur** is a zero-dependency, offline-ready civic environmental intelligence web application built with clean HTML5, modern CSS, and vanilla JavaScript. Designed for **Problem Statement 03: Project Narmada (River Conservation & Environmental Intelligence)**, it empowers citizens, civic planners, and students to visualize river-health pressure points across Jabalpur’s Narmada stretch, model drain-diversion interventions, watch local conservation media, and report pollution hotspots anonymously.

---

## Problem Context
Along Jabalpur’s urban stretch of the Narmada River—from **Gwarighat** down to **Bhedaghat**—seasonal low flows, untreated urban drains (such as Khandari/Omti inflows), tributary organic loads (**Pariyat Nala**, **Gaur River**), dairy effluent, and ritual solid/plastic waste elevate Biochemical Oxygen Demand (BOD) and stress Dissolved Oxygen (DO). Citizens often lack an accessible bilingual interface to inspect hotspot trends, understand water metrics, or safely flag visible pollution without exposing personal data.

---

## Solution & Key Features

1. **Instant Bilingual Interface (English / हिंदी)**
   - Sticky top navigation bar toggle (`EN / हिंदी`) translates all headings, navigation, map labels, Canvas chart axes, simulator classifications, Eco-Assistant conversations, and citizen feed tags in real time.

2. **Hero & Live Virtual River Health Overview**
   - Radial SVG gauge showing the composite simulated **Narmada Health Score (0–100)**.
   - Four KPI cards tracking **Dissolved Oxygen (DO)**, **Biochemical Oxygen Demand (BOD)**, **Average River pH**, and **Active Drain Alerts** (dynamically updated as anonymous reports are added).

3. **Offline Interactive Jabalpur River Stretch & Hotspot Map**
   - Crisp inline SVG vector map (100% offline, zero external map tiles) covering **Gwarighat**, **Jilhari Ghat**, **Tilwara Ghat**, **Lamheta Ghat**, **Bhedaghat**, plus inflow points for **Pariyat Nala**, **Gaur River Confluence**, and **Urban Drains**.
   - Clicking or keyboard-activating any node updates the **Water Quality Panel** (`pH`, `DO`, `BOD`, `Turbidity`, risk badge, alert count) and an interactive **HTML5 Canvas** monthly trend chart with hover/tap inspection.

4. **Drain-Diversion & Conservation Impact Simulator**
   - Interactive sliders for **Untreated Drain Diversion (%)**, **Sewage Treatment Capacity (%)**, and **Dairy & Waste Control (%)**, plus policy presets (`Current Baseline`, `NGT Target Plan`, `Zero Untreated Discharge`).
   - Dynamically recalculates projected River Health Score, DO/BOD estimates, water safety class, and a visual river-clarity bar.

5. **Environmental Awareness Hub & 9:16 Video Showcase**
   - Embedded `./assets/narmada-awareness.mp4` in a 9:16 vertical framed player (`max-width: 340px`, `controls` and `playsinline` enabled, not muted or autoplayed).
   - Paired with a local bilingual **Narmada Eco-Assistant** powered by deterministic JS rules (zero paid APIs) answering questions on urban drains, NGT goals, safe ghat practices, and water quality metrics.

6. **Strictly Anonymous Citizen Pollution Reporting & Live Feed**
   - Zero-PII form (no name, email, phone, or tracking identifiers; includes accidental PII detection warning in the description field).
   - Validated submissions carry a **Simulated Citizen Report** badge, update hotspot & KPI alert counts immediately, support severity filtering, and persist locally in `localStorage`.

---

## Project Structure

```text
Prompt Wars Antigravity IDE/
├── index.html                  # Semantic civic dashboard & interactive sections
├── styles/
│   └── main.css                # Civic-tech palette, responsive grid & 9:16 video frame
├── js/
│   ├── i18n.js                 # English & Hindi dictionary + DOM translation engine
│   ├── data.js                 # Simulated Jabalpur hotspot metrics, trends & Eco-Assistant rules
│   ├── map-chart.js            # Inline SVG map handlers & HiDPI HTML5 Canvas trend chart
│   ├── simulator.js            # Drain-diversion & conservation model
│   ├── assistant-report.js     # Bilingual Eco-Assistant + Zero-PII localStorage reporting
│   └── app.js                  # Bootstrap, radial gauge, navigation & EN/HI state sync
├── assets/
│   └── narmada-awareness.mp4   # 9:16 conservation awareness video
├── README.md
└── PROMPTS.md
```

---

## Local Setup (Zero `npm install`)
This project requires **no build step, package installation, or backend API keys**.

### Option A: Open Directly
Double-click `index.html` in any modern browser (Chrome, Edge, Firefox, Safari). Scripts use ordered `<script defer>` loading rather than ES modules so everything works reliably over `file://`.

### Option B: Run a Local Static Server (Recommended for Video Seeking & Testing)
```powershell
# Using Python 3 built-in HTTP server
python -m http.server 8080
```
Then open `http://localhost:8080` in your browser.

---

## Privacy & Simulated Data Disclaimer
- **Zero Confidential Personal Information**: All citizen reports are strictly anonymous. No names, emails, phone numbers, or server logs are collected. Data lives exclusively in your browser's `localStorage`.
- **Simulated Data**: All river health scores, water quality metrics, seasonal trends, impact projections, and feed reports are sample/simulated values created for demonstration and civic planning education.
