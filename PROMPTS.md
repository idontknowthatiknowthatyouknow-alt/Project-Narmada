# PROMPTS.md — Antigravity Engineering & Iteration Log

Structured log documenting planning, asset integration, implementation, and verification iterations for **NarmadaPulse Jabalpur** (Problem Statement 03: Project Narmada).

---

## Iteration 1: Architecture & `/plan` Blueprint
- **Objective**: Design a zero-dependency (`no npm`, `no paid APIs`) civic-tech prototype with English/Hindi parity, offline SVG + Canvas visuals, impact modeling, 9:16 video showcase, local Q&A, and zero-PII reporting.
- **Key Architectural Decisions**:
  - Chose ordered `<script defer>` scripts under `window.NarmadaPulse` instead of ES modules (`type="module"`) so `index.html` runs cleanly on both `file://` and local static HTTP servers.
  - Defined a civic-tech design system (`#0B4F6C` deep teal, `#14919B` water cyan, `#F4F7F6` warm ivory, `#E07A2E` alert amber, `#C93B3B` critical red, `#102A43` slate text) paired with `Space Grotesk`, `Inter`, and `Noto Sans Devanagari`.
  - Confirmed presence of `./assets/narmada-awareness.mp4` prior to code generation.

---

## Iteration 2: Core UI, Bilingual Dictionary (`i18n`) & Simulated Data
- **Files Created**: `index.html`, `styles/main.css`, `js/i18n.js`, `js/data.js`
- **Highlights**:
  - Built sticky navigation with instant `EN / हिंदी` toggle (`aria-pressed`) and persistent compliance banner (`Prototype using sample & simulated data — predictions and alerts are simulated.`).
  - Authored complete English & Hindi translations covering static markup, SVG labels, placeholders, simulator tiers, chart axes, Eco-Assistant rules, and feed badges.
  - Modeled 8 Jabalpur monitoring nodes (`Gwarighat`, `Gaur Confluence`, `Urban Drains`, `Jilhari Ghat`, `Pariyat Inflow`, `Tilwara Ghat`, `Lamheta Ghat`, `Bhedaghat`) with 12-month seasonal sample arrays for DO, BOD, and Turbidity.

---

## Iteration 3: Interactive Visuals, Simulator & Media Integration
- **Files Created**: `js/map-chart.js`, `js/simulator.js`, `js/assistant-report.js`, `js/app.js`
- **Video Integration (`./assets/narmada-awareness.mp4`)**:
  - Embedded in a responsive `9:16` vertical container (`max-width: 340px`, rounded corners, subtle `#14919B` glow border).
  - Configured with `controls` and `playsinline` enabled, explicitly omitting `muted` and `autoplay` for user-controlled audio/playback accessibility.
- **Interactive Logic**:
  - Wired SVG hotspot nodes + accessible quick-select pills to update the Water Quality Panel and HiDPI HTML5 Canvas trend chart (with hover/tap point inspection).
  - Built the 3-slider Drain-Diversion & Conservation Impact Simulator with policy presets and live river-clarity bar transitions.
  - Built the local bilingual rule-based Eco-Assistant and Zero-PII citizen reporting form (with accidental email/phone regex guard, live alert counter sync, severity filtering, and `localStorage` persistence).

---

## Iteration 4: QA & Verification Log
- **Checks Executed**:
  - [x] Verified all files and `./assets/narmada-awareness.mp4` path resolution.
  - [x] Verified zero console/runtime JavaScript errors in browser testing.
  - [x] Verified `EN / हिंदी` toggle translates UI, SVG map labels, Canvas chart, simulator, Eco-Assistant, and feed items.
  - [x] Verified SVG hotspot clicks & keyboard activation update metrics and Canvas trend chart.
  - [x] Verified simulator sliders & presets dynamically update projected score, safety classification, and clarity bar.
  - [x] Verified 9:16 video player renders with `controls` and `playsinline` (unmuted, non-autoplaying).
  - [x] Verified anonymous form validation, zero PII fields, live feed append, alert counter increment, and `localStorage` persistence.
