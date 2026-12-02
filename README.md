# projects.kaufman.io

Simple static page that displays my public GitHub projects.

- Fetches repos via GitHub API (no auth required)
- Filters out archived and forked repos (and the profile README repo)
- Groups by year of last push, with name, description, language, stars, and live link
- Matches kaufman.io's design: Open Runde, stone + forest palette, light/dark/system toggle
- Caches the API response in sessionStorage for 10 minutes
- No build step — just HTML/CSS/JS

## Deploy

Push to `main` → Cloudflare Pages auto-deploys.

## Local Preview

```bash
npx serve .
# or just open index.html in a browser
```
