# kaivalya-sahyadri

Kaivalya Sahyadri (कैवल्य) — Luxury Western Ghats trekking web application featuring real-time diurnal sky clock, Mia Kwan full-viewport...

![CI](https://github.com/zbirali52-art/kaivalya-sahyadri/actions/workflows/ci.yml/badge.svg) ![License](https://img.shields.io/badge/License-MIT-yellow.svg) ![Stack](https://img.shields.io/badge/Stack-JavaScript-blue)

## Problem & Use Case

Kaivalya Sahyadri (कैवल्य) — Luxury Western Ghats trekking web application featuring real-time diurnal sky clock, Mia Kwan full-viewport... Built and maintained by `zbirali52-art` as a focused, production-oriented tool — see the architecture and original notes below for the exact workflow it serves.

## Architecture & Features

- `.env.example`
- `.github`
- `.gitignore`
- `LICENSE`
- `README.md`
- `assets`
- `index.html`

```mermaid
flowchart LR
    User[User / Operator]
    envexample[.env.example]
    github[.github]
    gitignore[.gitignore]
    LICENSE[LICENSE]
    READMEmd[README.md]
    assets[assets]
    indexhtml[index.html]
    User --> envexample
    envexample --> github
    github --> gitignore
    gitignore --> LICENSE
    LICENSE --> READMEmd
    READMEmd --> assets
    assets --> indexhtml
```

## Tech Stack & Project Structure

- **Primary stack:** JavaScript
- **License:** MIT

```
.github/
  workflows/
    ci.yml
assets/
  images/
    andharban-misty-forest.jpg
    devkund-waterfall-plunge.jpg
    gallery
    harishchandragad-konkan-kada.jpg
    hero-starry-mountain.jpg
    journey-emerald-climb.jpg
    journey-first-light-dawn.jpg
    journey-misty-trailhead.jpg
    journey-office-grind.jpg
    journey-summit-ridge.jpg
    journey-traffic-gridlock.jpg
    kalsubai-dawn-summit.jpg
    lohagad-vinchu-kata.jpg
    rajmachi-starlight-skyscape.jpg
    sinhagad-lion-fort.jpg
    trail-kalavantin-durg.jpg
    trail-matheran-garbett.jpg
    trail-raigad-fort.jpg
    trail-torna-fort.jpg
    trail-visapur-waterfall.jpg
tests/
  structure.test.mjs
.env.example
.gitignore
index.html
index_dark.html
index_lite.html
LICENSE
README.md
```

## Quick Start

```bash
cp .env.example .env   # fill in your values; never commit .env
python3 -m http.server 8000   # then open http://localhost:8000
open index.html directly in a browser
node --test tests/   # run the test suite
```

## Configuration

All configuration is via environment variables. Copy `.env.example` to `.env` and fill in values — real secrets are never committed.

## Roadmap / Security Notes

- Keep dependencies pinned and environment-variable driven; rotate any credential that was ever committed.
- Run the test suite and CI on every change; keep entrypoints (`index.html`, `manifest.json`, deployment configs) intact.


## Original Project Documentation

# kaivalya-sahyadri

Kaivalya Sahyadri (कैवल्य) — Luxury Western Ghats trekking web application featuring real-time diurnal sky clock, Mia Kwan full-viewport scroll snapping, 6-stage journey progression, and 91 high-res summit photographs.

![CI](https://github.com/zbirali52-art/kaivalya-sahyadri/actions/workflows/ci.yml/badge.svg) ![License](https://img.shields.io/badge/License-MIT-yellow.svg) ![Stack](https://img.shields.io/badge/Stack-JavaScript-blue)

## Problem & Use Case

Kaivalya Sahyadri (कैवल्य) — Luxury Western Ghats trekking web application featuring real-time diurnal sky clock, Mia Kwan full-viewport scroll snapping, 6-stage journey progression, and 91 high-res summit photographs. Built and maintained by `zbirali52-art` as a focused, production-oriented tool — see the architecture and original notes below for the exact workflow it serves.

## Architecture & Features

- `.env.example`
- `.github`
- `.gitignore`
- `LICENSE`
- `README.md`
- `assets`
- `index.html`

```mermaid
flowchart LR
    User[User / Operator]
    envexample[.env.example]
    github[.github]
    gitignore[.gitignore]
    LICENSE[LICENSE]
    READMEmd[README.md]
    assets[assets]
    indexhtml[index.html]
    User --> envexample
    envexample --> github
    github --> gitignore
    gitignore --> LICENSE
    LICENSE --> READMEmd
    READMEmd --> assets
    assets --> indexhtml
```

## Tech Stack & Project Structure

- **Primary stack:** JavaScript
- **License:** MIT

```
.github/
  workflows/
    ci.yml
assets/
  images/
    andharban-misty-forest.jpg
    devkund-waterfall-plunge.jpg
    gallery
    harishchandragad-konkan-kada.jpg
    hero-starry-mountain.jpg
    journey-emerald-climb.jpg
    journey-first-light-dawn.jpg
    journey-misty-trailhead.jpg
    journey-office-grind.jpg
    journey-summit-ridge.jpg
    journey-traffic-gridlock.jpg
    kalsubai-dawn-summit.jpg
    lohagad-vinchu-kata.jpg
    rajmachi-starlight-skyscape.jpg
    sinhagad-lion-fort.jpg
    trail-kalavantin-durg.jpg
    trail-matheran-garbett.jpg
    trail-raigad-fort.jpg
    trail-torna-fort.jpg
    trail-visapur-waterfall.jpg
.env.example
.gitignore
index.html
index_dark.html
index_lite.html
LICENSE
README.md
```

## Quick Start

```bash
cp .env.example .env   # fill in your values; never commit .env
python3 -m http.server 8000   # then open http://localhost:8000
open index.html directly in a browser
node --test tests/   # run the test suite
```

## Configuration

All configuration is via environment variables. Copy `.env.example` to `.env` and fill in values — real secrets are never committed.

## Roadmap / Security Notes

- Keep dependencies pinned and environment-variable driven; rotate any credential that was ever committed.
- Run the test suite and CI on every change; keep entrypoints (`index.html`, `manifest.json`, deployment configs) intact.


## Original Project Documentation

# 🏔️ Kaivalya Sahyadri (कैवल्य) — Sacred Western Ghats Expeditions

> *"Climbing Silence, Framing Summits."*  
> An editorial, fine-art digital experience celebrating the ancient forts, mist-veiled ridges, and primeval cloud forests of the Maharashtra Sahyadri range between Mumbai and Pune.

---

## ✦ Key Features

1. **Celestial Diurnal Sky Engine**:
   - Real-time dynamic canvas cycling from dusk starlight through Brahma Muhurta dawn into daylight with an interactive temporal slider.
2. **The Journey to Stillness (6-Stage Narrative)**:
   - Interactive timeline progressing from urban gridlock and desk fatigue into cloud inversions, wildflower ridges, and mountain stillness.
3. **13 Documented Sahyadri Summits**:
   - Harishchandragad (Konkan Kada), Kalsubai Peak (highest summit in Maharashtra), Rajmachi, Andharban Cloud Forest, Devkund Waterfall, Lohagad, Sinhagad, Prabalgad & Kalavantin Durg (*Climb to Heaven* rock-cut needle), Matheran Garbett Plateau, Torna, Raigad, and Visapur Waterfall Staircase.
4. **Editorial Mia Kwan Full-Viewport Presentation**:
   - 100vh scroll snapping with dynamic right-hand numbered thumbnail rail (`01` to `13`) and floating corner pagination (`↑ 01 / 13 ‹ ›`).
5. **Interactive Expedition Drawer**:
   - 7 curated high-resolution photographs per summit in an editorial masonry gallery with full-screen lightbox.
   - Comprehensive trail lore (कथा), milestone route breakdowns (मार्ग), landmark highlights (विशेष), packing checklists (सामान), and difficulty telemetry meters.
6. **Fine-Art Monochrome to Radiant Hover**:
   - Defaults to museum-grade black & white photography, blossoming into hyper-saturated golden-hour color on cursor hover.

---

## 🛠️ Tech Stack & Architecture

- **Vanilla HTML5, CSS3, JavaScript (ES6+)**: Zero external CDNs or heavy frameworks; completely offline capable.
- **Hardware-Accelerated CSS Transitions**: Smooth 60fps animations for diurnal sky gradients and photo hover effects.
- **Responsive Layout**: Designed for 1920x1080 desktop viewports with responsive adaptations for mobile and tablet screens.

---

## 🚀 Quic

<!-- truncated in generated header pass -->
