# Kasey Mick — Resume Site

**Live:** https://kasey-mick.pages.dev

A fast, zero-build static resume site for Kasey Mick — Automation Analyst at
Applied Fiber and Industrial & Systems Engineering student at the University
of Florida.

![Hero](assets/screenshot-hero.png)

## Stack

- Plain HTML + CSS — no framework, no build step
- Automatic light/dark theme via `prefers-color-scheme`
- Fully responsive (mobile through desktop)
- Deployed on Cloudflare Pages (free tier)

## Full page

![Full page](assets/screenshot-full.png)

## Local development

```bash
python -m http.server 4338
```

Then open http://localhost:4338.

## Deploy

The site is deployed with Cloudflare Pages direct upload. Any static host
works — the entire site is `index.html`, `styles.css`, and `assets/`.
