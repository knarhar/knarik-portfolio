# CLAUDE.md

Personal portfolio for Knarik Harutyunyan, live at https://portfolio.lirare.cc/.

## Stack

Plain static site: hand-written HTML, CSS and vanilla JS. No framework, no build step,
no package.json, no tests. Everything that ships lives in `site/`.

- `site/index.html`: the whole page. Sections in order: hero, marquee, `#work`,
  `#experience`, `#stack`, `#education`, `#contact`, footer.
- `site/styles.css`: all styles. Design tokens are CSS variables in `:root`
  (dark background, pink `--accent`, violet `--accent-2`, Onest body / Unbounded display fonts).
  The header comment lists the type and spacing scales; stick to them.
- `site/script.js`: scroll reveal (`.reveal` → `.in`), active nav link + gliding nav pill,
  footer year, and the sticky "deck" of project cards (`.project-stack .project`,
  driven by `--top`, `--p`, `--y`, `--clip` custom properties).
- `site/assets/`: CV PDF, Open Graph image (`og.png`, 1200×630), project screenshots.
- `site/CNAME`: custom domain. Do not remove it.

## Run locally

```bash
python3 -m http.server 8000 --directory site
```

Then open http://localhost:8000. (Also configured in `.claude/launch.json` as `site`.)

## Deploy

Every push to `main` deploys `site/` to GitHub Pages via `.github/workflows/deploy.yml`.
There is no staging, so pushing to `main` is publishing.

## Conventions

- **Cache busting:** `index.html` loads `styles.css?v=N` and `script.js?v=N`. When you change
  either file, bump its `v` number.
- **Project cards:** each is an `<article class="project">` in `.project-stack` with
  `project-head` (num, label, year), title, paragraph, optional `.shots` (two screenshots,
  1280×800 JPG, `loading="lazy"`, descriptive `alt`), `.points`, `.tags`, `.links`.
  Keep the `num` sequence (01, 02, …) in order after adding or removing cards.
- External links use `target="_blank" rel="noopener noreferrer"`.
- Keep `<title>`, meta description, Open Graph and Twitter tags consistent with each other.
- Scroll reveal (`.reveal`) is for section headings only. Content blocks stay visible from the start;
  `.reveal` only hides once `script.js` has added `.js` to `<html>`.
- The project card deck runs only at 768px and up (CSS media query plus `deckQuery` in `script.js`);
  on phones the cards scroll normally. Keep the two breakpoints in sync.
- Respect `prefers-reduced-motion` (handled at the bottom of `styles.css`) for any new motion.
- Copy style: plain, concrete, first person; no buzzwords.
- Commit messages: short imperative summary (e.g. "Add Hashvich project card with live-site screenshots").
