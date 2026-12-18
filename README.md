# self

Single-page engineering portfolio and resume for Vishnu (Software Engineer · Senior SRE).

Plain HTML with inline CSS and one tiny script. No build step, no framework, no third-party requests, so it loads fast and has nothing to patch.

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Layout

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: markup, styles, print stylesheet |
| `README.md` | This file |

## Updating content

Everything lives in `index.html`, in this order: hero (`#about`), `#experience`, `#projects`, `#skills`, `#certifications`, `#focus`. Each experience or project is one `<article class="card">`. Copy an existing card to add a new one.

## Print / PDF

The **Print / Save PDF** button (or Ctrl/Cmd + P) switches to a light, ink-friendly layout, hides navigation and appends link URLs so the printed resume stays useful.

## Deploy

Any static host works. For GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

## Checks before merging

```bash
npx html-validate index.html
```

Also run Lighthouse (Chrome DevTools) for accessibility and SEO regressions.
