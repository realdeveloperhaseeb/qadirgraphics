# Qadirs Graphics

Static one-page site for **Qadirs Graphics** — a brand & design studio led by Hafiz Ghulam Qadir (Karachi, PK).

No build step. Pure HTML/CSS/JS with self-contained image assets.

## Structure
```
index.html        # the whole site
images/           # hero portrait + work/studio photography
vercel.json       # static deploy config
```

## Run locally
Just open `index.html` in a browser, or serve it:
```bash
npx serve .
```

## Deploy to Vercel
1. Push this folder to GitHub (repo: `qadirgraphics`).
2. In Vercel → **Add New… → Project** → import the repo.
3. Framework Preset: **Other**. Build command: *(none)*. Output dir: `./`.
4. Deploy. Vercel serves `index.html` as the root.

Or from the CLI:
```bash
npm i -g vercel
vercel
```

## Image credits
- `images/qadir-hero.jpg` — Hafiz Ghulam Qadir (brand-owned).
- Other `images/work-*.jpg` / `images/work-desk.jpg` — placeholder design photography from [Unsplash](https://unsplash.com) (free license). Swap with real exported project work when available.

## Contact
- WhatsApp: +92 331 2997282
- Instagram: [@qadirs_graphics](https://www.instagram.com/qadirs_graphics/)
- Email: qadirsgraphics.official@gmail.com
