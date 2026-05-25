# Mateo Bertić / Markobrr GitHub Pages Portfolio

Static personal portfolio for `https://markobrr.github.io/`.

## Purpose

- Present Mateo Bertić as a software developer focused on AI automation, data systems, internal tools, and practical web systems.
- Keep current professional positioning separate from older public archive projects.
- Provide crawl-friendly metadata, canonical URL, sitemap, robots file, Open Graph image, and structured data.
- Keep older exercise folders in the repository for historical links, but do not surface them in the main public portfolio.
- Avoid private screenshots, credentials, client data, unsupported claims, or fake proof.

## Public URLs

- Portfolio: `https://markobrr.github.io/`
- GitHub: `https://github.com/Markobrr`
- LinkedIn: `https://www.linkedin.com/in/mateo-berti%C4%87-127b2b1a2/`
- AIS Tech: `https://ais-tech.ai/`

## Local Smoke

```powershell
python -m http.server 4177
```

Then open `http://127.0.0.1:4177/` and verify:

- one visible H1
- hero image loads from `images/portfolio-system-map.png`
- no horizontal overflow at mobile width
- `robots.txt` and `sitemap.xml` return 200
