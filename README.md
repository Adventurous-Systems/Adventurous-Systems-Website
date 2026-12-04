# Adventurous Systems website

Source for [www.adventurous.systems](https://www.adventurous.systems/): a static,
multi-page site built with Vite and hosted on GitHub Pages.

## Where things live

| What | Where |
|---|---|
| Pages | `*.html` in the repo root, each listed in `vite.config.js` (`build.rollupOptions.input`) |
| Repeating content (blog, featured platforms, partners, projects, team) | `src/components/data/*.json` |
| Header and footer | `src/components/header.js`, `src/components/footer.js` |
| Page scripts and styles | `src/js/`, `src/styles/` |
| Images, `sitemap.xml`, `robots.txt`, `llms.txt` | `public/` (copied into the build as is) |
| Site checks | `scripts/check_site.py`, `scripts/validate_jsonld.py` |
| Background docs (redesign brief, GEO audit, colours) | `docs/` |

## Work locally

Needs Node 22 or later.

```bash
npm ci
npm run dev        # local preview with live reload
npm run build      # production build into dist/
npm run check      # JSON-LD validation and site checks against dist/
```

Run `npm run build && npm run check` before opening a pull request. CI runs the same steps.

Without a `.env` file the contact forms and analytics do nothing. That's fine for content
work. `.env.example` lists the variables. Real values live only in the repository secrets.

## Adding a page

1. Create the HTML file in the repo root.
2. Add it to `build.rollupOptions.input` in `vite.config.js`.
3. Add its URL to `public/sitemap.xml`. The check fails if the sitemap and the built pages differ.
4. Give it a canonical URL and social metadata like the existing pages, and add it to
   `public/llms.txt` if it should be discoverable by AI search.

## Publishing

- `main` is protected. Every change goes through a pull request, and the `build` check
  (build plus site checks) must pass before it can merge. This applies to admins too.
- **Merging to `main` publishes the site.** The `Deploy to GitHub Pages` workflow builds
  `dist/` and deploys it to the custom domain.
- To redeploy without a code change, run the workflow manually on `main` (Actions →
  Deploy to GitHub Pages → Run workflow), for example after changing a secret.

## Analytics

Privacy-conscious [Umami](https://umami.is/) analytics, self-hosted at
`umami.adventurous.systems`. `src/js/analytics.js` is the only integration point. It
loads only when `VITE_UMAMI_SCRIPT_URL` and `VITE_UMAMI_WEBSITE_ID` are set at build time.
Event data must never include personal details or form contents; see `privacy.html`.
