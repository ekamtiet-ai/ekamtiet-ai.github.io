# Ekam Walia – Portfolio

Personal portfolio site. Plain HTML, CSS and JavaScript, no build step.

- `index.html` is the whole site (pages switch with the URL hash, for example `#projects`).
- `files/` holds the résumé and report PDFs the download buttons point to.
- `.nojekyll` tells GitHub Pages to serve the files exactly as they are.

## Deploy with GitHub Pages
1. Create a public repository named `ekamtiet-ai.github.io` on your GitHub account.
2. Upload everything in this folder to the repository root (including `.nojekyll` and `files/`).
3. Open Settings, then Pages, and set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
4. After a minute the site is live at https://ekamtiet-ai.github.io

## Custom domain
1. In Settings, then Pages, type your domain under "Custom domain" and save. GitHub adds a `CNAME` file for you.
2. At your domain registrar, add four A records for `@` pointing to 185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153.
3. Add a CNAME record for `www` pointing to `ekamtiet-ai.github.io`.
4. Wait for DNS to update (up to 24 hours), then tick "Enforce HTTPS" in Settings, then Pages.
