# Mateo Bertić / Markobrr GitHub Pages Portfolio

Static personal portfolio for `https://markobrr.github.io/`.

## Purpose

- Present Mateo Bertić as a full-stack developer and AI automation engineer.
- Keep current professional work separate from older public archive projects.
- Provide crawl-friendly metadata, canonical URL, sitemap, robots file, and structured data.
- Mark older archive entry pages as `noindex, follow` so crawlers focus on the root portfolio.
- Avoid fake proof, private screenshots, real client data, credentials, or unsupported claims.

## Public URLs

- Portfolio: `https://markobrr.github.io/`
- GitHub: `https://github.com/Markobrr`
- LinkedIn: `https://www.linkedin.com/in/mateo-berti%C4%87-127b2b1a2/`
- AIS tech: `https://ais-tech.ai/`

## Local Smoke

```powershell
python -m http.server 4177
```

Then open `http://127.0.0.1:4177/` and verify:

- one visible H1
- no horizontal overflow at mobile width
- no fake contact values
- archive links remain reachable
- `robots.txt` and `sitemap.xml` return 200
