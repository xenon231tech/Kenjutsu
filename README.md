# Kenjutsu

<p align="center">
  <img src="https://kenjutsu-official.netlify.app/assets/logo-knj.png" alt="Kenjutsu KNJ logo" width="160" />
</p>

<p align="center">
  <strong>7,777 anime samurai retainers on Base.</strong><br />
  One face, ten traits, four ranks of the blade — Shoden, Chuden, Okuden, Kaiden.
</p>

<p align="center">
  <a href="https://kenjutsu-official.netlify.app/">Live Website</a> ·
  <a href="https://opensea.io/collection/kenjutsu">OpenSea</a> ·
  <a href="https://x.com/Kenjutsu7777">X (@Kenjutsu7777)</a> ·
  <a href="https://t.me/kenjutsuoffical">Telegram</a> ·
  <a href="https://kenjutsu-official.netlify.app/assets/kenjutsu-whitepaper.pdf">Whitepaper (PDF)</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/chain-Base-0052FF" alt="Chain: Base" />
  <img src="https://img.shields.io/badge/supply-7%2C777-1a1a1a" alt="Supply: 7,777" />
  <img src="https://img.shields.io/badge/mint-0.00001%20ETH-D4A853" alt="Mint: 0.00001 ETH" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License: MIT" />
</p>

---

## About

Kenjutsu is a collection of **7,777 samurai retainers** on [Base](https://www.base.org/).
Every retainer is drawn from the same master face — only the headgear, kimono,
crest, weapon, and expression change. Ten trait slots, four ranks, one line of
the blade.

- **3,888 male / 3,889 female** retainers, drawn as chest-up busts in the
  classic PFP style.
- **Four ranks:** Shoden (3,889) · Chuden (2,722) · Okuden (933) · Kaiden (233).
- **Mint:** 0.00001 ETH each, on Base. Mint opened 3 December 2026 and is live now.

## The Website

This repository holds the source of the official website, live at
**https://kenjutsu-official.netlify.app/**.

### Features

- **Gallery** — browse all 7,777 retainers with rank filters and full trait sheets.
- **The Ten Rarest** — the rarest Kaiden, ranked by rarity score.
- **Rarity Checker** — enter a retainer number (1–7,777) to see its rank,
  score, and traits.
- **Retainer Finder** — answer three questions and get a matched retainer.
- **My Retainers** — enter a wallet address to see the retainers it holds.
- **Activity** — recent mints and top holders, live from the chain.
- **Live mint counter** — minted count and progress, read on-chain.
- **$KNJ Token** — 10,000,000,000 supply, allocation, and holder claim details.
- **How to Mint** — four steps to mint on OpenSea.
- **Whitepaper** — the full 7-page whitepaper, readable on the site or as a [PDF](https://kenjutsu-official.netlify.app/assets/kenjutsu-whitepaper.pdf).
- **Roadmap** — eight stops, from the forge to the DAO.
- **Two languages** — English and 日本語, switchable from the nav.
- **Responsive** — built to look right on phone and desktop.

## $KNJ Token

| Allocation | Share | Amount |
| --- | --- | --- |
| Holders (claim) | 50% | 5,000,000,000 |
| Staking rewards | 20% | 2,000,000,000 |
| Liquidity | 15% | 1,500,000,000 |
| Team | 10% | 1,000,000,000 |
| Treasury / DAO | 5% | 500,000,000 |
| **Total supply** | **100%** | **10,000,000,000** |

Every holder claims their share — about 642,921 $KNJ per retainer.
$KNJ launches on Base in Phase 03 of the roadmap, after the mint.

## Roadmap

1. **The Forge** — 7,777 retainers drawn, one master face, ten traits, four ranks.
2. **The Mint** — 7,777 mint on Base, 0.00001 ETH each.
3. **The Token** — $KNJ launches on Base. Holders claim their share.
4. **Holder Perks** — $KNJ unlocks early access to the next drop and holder-only rewards.
5. **Staking** — lock your retainer, earn $KNJ over time.
6. **The Next World** — a second collection, voted on by holders.
7. **The Game** — the gaming website goes live, retainers become playable.
8. **The DAO** — holders vote on the project's direction with $KNJ.

## Project Structure

```text
Kenjutsu/
├── index.html          # the official website — markup, styles, and scripts
├── gallery.html        # the full gallery — all 7,777 retainers, searchable
├── gallery-data.json   # ranks, scores, and traits for all 7,777 retainers
├── assets/
│   ├── logo-knj.png    # KNJ crest logo (og:image, README)
│   ├── logo.svg        # KNJ text logo (SVG)
│   ├── master-male.webp# creator portrait (Behind the Blade section)
│   └── kenjutsu-whitepaper.pdf # the 7-page whitepaper (PDF)
├── deploy-vercel.py    # old Vercel deploy script (no longer used for the live site)
├── LICENSE
└── README.md
```

The site is static files with no build step. `gallery-data.json` feeds the
rarity checker, the finder, and the gallery; only the files in `assets/` are
loaded as separate requests.

## Run Locally

```bash
# from this directory
python3 -m http.server 8000
# open http://localhost:8000/
```

## Deploy

The live site runs on Netlify at `https://kenjutsu-official.netlify.app/`.
Deploy it by uploading a zip of this directory (with `index.html` at the
root) to the `kenjutsu-official` Netlify site. `deploy-vercel.py` is the old
Vercel deploy script and is no longer used for the live site.

## Links

- Website: https://kenjutsu-official.netlify.app/
- Collection: https://opensea.io/collection/kenjutsu
- X: https://x.com/Kenjutsu7777
- Telegram: https://t.me/kenjutsuoffical

## License

MIT — see [LICENSE](LICENSE). Created by Xannrz.
