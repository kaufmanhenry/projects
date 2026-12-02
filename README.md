# projects.kaufman.io

Simple static page that displays my public GitHub projects.

- Fetches repos via GitHub API (no auth required)
- Filters out archived and forked repos (and the profile README repo)
- Groups by year of last push, with name, description, language, stars, and live link
- Matches kaufman.io's design: Open Runde, stone + forest palette, light/dark/system toggle
- Caches the API response in sessionStorage for 10 minutes
- No build step — just HTML/CSS/JS

## Deploy

The Cloudflare Pages project (`projects`) is **not** connected to Git — pushing
to `main` does not deploy. Deploy manually with Wrangler, uploading only the
site files:

```bash
DIST=$(mktemp -d) && cp -R index.html favicon.svg fonts "$DIST"/ && \
  npx wrangler pages deploy "$DIST" --project-name projects --branch main \
    --commit-hash "$(git rev-parse HEAD)"
```

If your Wrangler login can see more than one Cloudflare account, set
`CLOUDFLARE_ACCOUNT_ID` in your shell first (`npx wrangler whoami` lists them).
Add any new site files to the `cp` list.

## Local Preview

```bash
npx serve .
```

Use a local server rather than opening `index.html` directly — fonts and the
favicon load from root-relative paths (`/fonts/…`).
