# Ekam Walia – Portfolio

This portfolio uses plain HTML, CSS and JavaScript. No build step is required.

- `index.html` contains the pages, styles and scripts. Sections use URL fragments such as `#projects`. With JavaScript disabled, the site displays all seven sections on one page.
- `images/` contains project screenshots, the EW favicon and the social preview.
- `fonts/` contains the Latin IBM Plex Sans and Serif web fonts from Google Fonts and the SIL Open Font License.
- `files/` holds the résumé and report PDFs the download buttons point to.
- `.nojekyll` tells GitHub Pages to serve the files exactly as they are.

## Preview locally

Run `python -m http.server 3000` from the repository root and open <http://localhost:3000/>. Use the Jump button or Ctrl/Cmd+K to navigate. The slash shortcut can be disabled in the dialog.

## Deploy with GitHub Pages

Keep the asset folders beside `index.html`. In Settings → Pages, select **Deploy from a branch**, then `main` and `/ (root)`. After merging changes to `main`, check the Pages deployment and test the three downloads on <https://ekamtiet-ai.github.io/>. Review the PDFs for private information before replacing them.

If the domain changes, update the canonical and Open Graph URLs in `index.html`.

## Custom domain
1. In Settings, then Pages, type your domain under "Custom domain" and save. GitHub adds a `CNAME` file for you.
2. At your domain registrar, add four A records for `@` pointing to 185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153.
3. Add a CNAME record for `www` pointing to `ekamtiet-ai.github.io`.
4. Wait for DNS to update (up to 24 hours), then tick "Enforce HTTPS" in Settings, then Pages.
