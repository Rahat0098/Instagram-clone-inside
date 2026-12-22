# Instagram Clone Inside: Reel Insights Editor

This repository contains the standalone **Reel Insights Editor & Analytics** extracted from the Instagram clone project (`Instagram-clone`).

## What is included?
- **`/reel-insights/:id` Screen**: The complete, pixel-perfect Instagram Reel Insights screen with its 3 tabs (`Overview`, `Engagement`, `Audience`), live metric counters, interactive Recharts graphs, and custom thumbnail/video/stats editors.
- **Graph Editors (`Cw`, `va`)**: Full support for drawing custom curves freely on Views Over Time, Retention, and Engagement graphs with 25-point interpolation, Y-axis scale configuration, and date pickers.
- **Persistent Storage**: Local storage & IndexedDB synchronization supporting real-time editing of views, likes, comments, shares, saves, retention curves, audience demographics (countries, age groups, gender), and graph visibility toggles.
- **Global Recharts Scrubbing (`graph-scrub-07.js`)**: Finger-drag tooltips and interactive touch/mouse handlers for all charts.

## Running Locally

```bash
# Install a simple static server (e.g. python http.server or serve)
python3 -m http.server 8000

# Open in browser:
# http://127.0.0.1:8000/#/reel-insights/0?account=just4abhii
```

## Architecture & Design Tokens
- Built with React, Tailwind CSS, Radix UI primitives, and Recharts.
- Design tokens match Instagram's exact light/dark HSL themes (`--ig-blue: #0095F6`, `--ig-like: #FF3040`, pink curve `#E040FB`).
