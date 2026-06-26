# 🏁 NITRO RUSH — Arcade Street Racer

![NITRO RUSH](banner.svg)

A fast, **Asphalt 9-style arcade racer** built in a single HTML file with **Three.js** — no build step, no dependencies to install. Drift the corners to charge nitro, nail the perfect-nitro tap, blast rivals with shockwaves, hit ramps for barrel rolls, and climb a 100-event campaign collecting and starring up **30 different cars**.

## ▶️ Play

**[▶ Play in your browser](https://andrewvbro.github.io/nitro-rush/)** — runs instantly on GitHub Pages, no install.

## ⬇️ Download

**[Download (.zip)](https://github.com/andrewvbro/nitro-rush/archive/refs/heads/main.zip)** — unzip and open `index.html` in any modern browser. That's it.

## 🎮 Controls

| Key | Action |
|---|---|
| **← → / A D** | Steer |
| **↑ / W** | Throttle |
| **↓ / S** | Brake |
| **SPACE** | Drift (charges nitro) · double-tap = **Takedown / spin** |
| **SHIFT** | Nitro — tap to fire, tap again on the **blue zone** for **Perfect Nitro** (full bar = **Shockwave**) |
| **C** | Toggle camera — cockpit / chase |
| **ESC** | Pause / menu |

## ✨ Features

- **30 cars**, each a distinct low-poly shape, with rarities (common / rare / epic) and a star-rank system
- **Campaign** — 5 stages × 20 events, with branching 2-way routes
- **6 themed maps** with their own corners & hazards: Neon City, Sunset Coast, Desert Dunes, Glacier Cave, Volcano (falling rocks!), Tokyo Night
- **Asphalt-style nitro**: perfect nitro, shockwave, and a yellow boost bar
- **Ramps & barrel rolls**, nitro bottles, AI rivals that boost & drift, knockdowns
- **Economy**: coins, import parts (upgrades), unlock cards, card packs, and 🗝️ keys for the 3 best cars
- **First-person cockpit** view + chase cam, synthwave soundtrack, all saved to your browser

## 🛠️ Run locally

It's a static site — just serve the folder:

```bash
python -m http.server 5630
# then open http://localhost:5630
```

---

Built with [Three.js](https://threejs.org/). 🤖 Made with [Claude Code](https://claude.com/claude-code).
