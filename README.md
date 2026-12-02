# 香港地盤用語

Phone-first public dictionary of Hong Kong engineering-site jargon.

**Public URL:** https://justinksw.github.io/hk-site-jargon/

GitHub Pages serves the site from `docs/` on `main`. The app loads only `data.csv` from the same origin. Provenance files in the repository (`schema.md`, `sources.md`, `report.md`, `SUBSTANCE-REVIEW-v1.md`, `briefs/`, `mocks/`) are not fetched at runtime.

## Local development

From `docs/`:

```bash
python3 -m http.server 4173
```

Open http://127.0.0.1:4173/. Query parameters: `q`, `cat`, `char`, `term`, `id`, `sensitive`, `chars`.

Do not change `data.csv` without a substance review.