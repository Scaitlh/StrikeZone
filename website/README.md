# StrikeZone website

This directory is the source of [scaitlh.github.io/StrikeZone](https://scaitlh.github.io/StrikeZone), the official StrikeZone website.

- Static HTML, CSS and JavaScript; no build step.
- `index.html` is the page entry point.
- `img/` contains public product screenshots only.
- Cloudflare Pages project: `strikezone`.

Deploy from the repository root after authenticating Wrangler:

```bash
npx wrangler pages deploy website --project-name strikezone --branch main
```

Do not add API keys, private reports, holdings, or local user data to this directory.
