# DATAmazin Website

Source for [www.datamazin.com](https://www.datamazin.com), the site for DATAmazin, a Power BI, Microsoft Fabric, and applied-AI consultancy for small and medium businesses.

It's a plain static site: hand-written HTML, one shared stylesheet, and vanilla JavaScript. There's no framework, no build step, and no backend.

## Project structure

```
.
├── index.html              # Home page
├── services.html           # Service offerings
├── ai-insights.html        # Live in-browser AI insight demos (Currency Risk Monitor, MLB leaders)
├── case-studies.html       # Illustrative case studies
├── resources.html          # Live tools and external links
├── about.html              # Mission, vision, team
├── blog/
│   ├── index.html          # Post list (newest first)
│   └── posts/              # One HTML file per post
├── mlbapi/                 # MLB Stats API pages: today's scores, scores by date, schedule, standings
├── assets/
│   ├── css/style.css       # Shared stylesheet
│   ├── js/main.js          # Shared script (footer year)
│   └── images/
├── sitemap.xml, robots.txt
├── CNAME                   # Custom domain for GitHub Pages
└── .github/workflows/deploy.yml
```

The live demos call public, keyless APIs straight from the browser: [Frankfurter](https://frankfurter.dev) for exchange rates and the [MLB Stats API](https://statsapi.mlb.com).

## Running locally

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

Use a local server instead of opening files directly, so the pages behave the same way they do on the live site.

## Deploying

Pushing to `main` runs `.github/workflows/deploy.yml`, which:

1. **verify**: serves the site and loads every page in headless Chromium, failing on console errors, uncaught exceptions, or failed requests (`.claude/skills/static-site-ship-check/scripts/check-pages.js`).
2. **deploy**: publishes the site to GitHub Pages. The `.git`, `.github`, and `.claude` folders are left out of the published copy.

You can run the same check locally before pushing:

```bash
npm install --no-save playwright && npx playwright install chromium
python3 -m http.server 8080 &
node .claude/skills/static-site-ship-check/scripts/check-pages.js --base http://localhost:8080
```

## Editing notes

- **There's no templating.** The header, nav, and footer are copied into every page. When you change one, change it everywhere, and use the right relative prefix (`../` in `blog/` and `mlbapi/`, `../../` in `blog/posts/`). Mark the current page's nav link with `aria-current="page"`.
- **New blog post:** add a file under `blog/posts/`, add an `<article>` entry at the top of `blog/index.html`, and add the URL to `sitemap.xml`.
- **New page:** include a `<meta name="description">` and the Open Graph tags (copy them from an existing page), and add the page to `sitemap.xml`.
