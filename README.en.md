<div align="center">

# Horoscope

**Look up signs, test compatibility, and check today's fortune — a pure-frontend zodiac site you can open and play**

[![License: MIT](https://img.shields.io/github/license/takajie6223-cloud/horoscope)](LICENSE)
[![Language](https://img.shields.io/github/languages/top/takajie6223-cloud/horoscope)](https://github.com/takajie6223-cloud/horoscope)
[![GitHub Stars](https://img.shields.io/github/stars/takajie6223-cloud/horoscope?style=social)](https://github.com/takajie6223-cloud/horoscope/stargazers)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen)](https://takajie6223-cloud.github.io/horoscope/)

[简体中文](README.md) | **English**

</div>

> Pure frontend, zero dependencies, works offline. No backend, no APIs, no sign-up — clone it and double-click to play.

<!-- Screenshots coming soon: contributions via Pull Request are welcome -->

## Quick Start

1. Click **Fork** at the top right of this repository, or simply download the ZIP;
2. Double-click `index.html` to start looking up signs and testing compatibility;
3. Want your own public site? Open **Settings → Pages**, choose `main / (root)`, and save.

## Features

- **Zodiac lookup**: Full profiles for all 12 signs — date range, element, ruling planet, personality traits, strengths and weaknesses, and a lucky profile (lucky color, lucky numbers, lucky gem). Click any card for details
- **Birthday lookup**: Pick a birth date and the site identifies the corresponding sign automatically
- **Compatibility matching**: Choose any two signs to get a percentage score, a compatibility level, and relationship advice. All 78 combinations (including same-sign pairs) use hand-written copy, with one-click copy-to-share
- **Daily fortune**: Love, career, wealth, and health scores plus an overall index, lucky color, lucky number, and a daily tip. Fully deterministic: a hash seed derived from date + sign feeds the mulberry32 generator, so everyone sees the same result on the same day and it refreshes the next day
- **Compatibility ranking**: See how your sign ranks against all 12 signs, sorted by score
- **Zodiac encyclopedia**: Beginner-friendly explainers on the four elements (fire / earth / air / water), yin-yang polarity, and the three modes (cardinal / fixed / mutable) — the logic behind the matching scores
- **Dark / light themes**: One-click toggle with remembered preference, plus a mobile-responsive layout
- **Zero-dependency offline use**: All data and copy are bundled locally; no external APIs are called

## Live Demo

👉 **https://takajie6223-cloud.github.io/horoscope/**

No installation needed — just open the link to try every feature.

## Deployment

No development tools required — suitable for complete beginners.

### Option 1: Local use

1. Click **Code → Download ZIP** on this repository page and unzip it (or use `git clone`);
2. Double-click `index.html` to open it in your browser;
3. If your browser restricts local files, serve the folder statically instead:

   ```bash
   python -m http.server 8080
   # Then open http://localhost:8080
   ```

### Option 2: Publish to GitHub Pages

1. Click **Fork** to copy the repository to your account;
2. Open **Settings → Pages**, under Build and deployment set Source to **Deploy from a branch**, Branch to `main` and folder to `/ (root)`, then Save;
3. After about a minute, visit `https://<your-username>.github.io/horoscope/`. Every later push to `main` redeploys automatically.

## Tech Stack

| Category | Technology |
| --- | --- |
| Frontend | Vanilla HTML / CSS / JavaScript (no framework, no build tool) |
| Data | Bundled locally: 12 sign profiles, 78 compatibility entries, fortune copy library |
| Fortune algorithm | FNV-1a hash seed + mulberry32 PRNG (deterministic) |
| Hosting | GitHub Pages |

## Project Structure

```
horoscope/
├── index.html            # Single-page app entry (five feature tabs)
├── css/
│   └── style.css         # Styles (dark / light themes)
├── js/
│   ├── data.js           # 12 signs + 78 compatibility pairs + fortune copy
│   ├── fortune.js        # Daily fortune algorithm (hash seed + mulberry32)
│   └── main.js           # UI logic (lookup, matching, ranking, wiki, theme toggle)
├── LICENSE               # MIT License
└── README.md             # This document (Chinese version)
```

## Implementation Notes

- **Compatibility data**: Built on standard astrological rules — same-element pairs (fire-fire, earth-earth, etc.) and complementary elements (fire-air, earth-water) score higher, opposite signs carry strong attraction with tension, and pairs sharing a ruling planet get special descriptions. All 78 entries are hand-written, not random. Levels: ≥90 "made for each other" · 80–89 "in perfect sync" · 70–79 "worth nurturing" · 60–69 "needs adjustment" · <60 "full of challenges".
- **Daily fortune**: The string "date + sign" is hashed with FNV-1a into a seed, then mulberry32 generates the four scores (45–99) plus lucky color, lucky number, and advice text. Results are fully deterministic: identical for everyone on the same day, automatically different the next day.

## Disclaimer

All zodiac, compatibility, and fortune content in this project is for entertainment only. Please do not use it as a basis for any real-life decisions.

## License

Released under the [MIT](LICENSE) License.

## Support

If this project helps you, a Star ⭐ is always appreciated — and feel free to Fork it to run your own zodiac site.

Questions or suggestions? Please open an issue via [GitHub Issues](https://github.com/takajie6223-cloud/horoscope/issues).

---

Author: Jason ([@takajie6223-cloud](https://github.com/takajie6223-cloud))
