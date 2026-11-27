# Deploy SHABZY to GitHub Pages (free)

The site is already live at https://bigopeforce-bit.github.io/shabzy-website/ — this file documents how it is set up and how to update it.

## Stack
- Static site: `index.html`, `styles.css`, `script.js` (no build step, no server).
- Hosting: GitHub Pages, free for a public repo.
- Deployment: the open-source action `peaceiris/actions-gh-pages` (MIT) in `.github/workflows/deploy.yml`.

## How it works
1. Files live on the `main` branch.
2. Every push to `main` triggers the workflow.
3. The workflow publishes the site files to the `gh-pages` branch.
4. Repo Settings > Pages is set to Source: **Deploy from a branch**, Branch: **gh-pages** / **/(root)**.

## Making changes
- Edit the file in GitHub (or push a commit), then wait for the Actions tab to show a successful run.
- The live site updates a minute or two after the build finishes.
- You can also trigger a rebuild manually from Actions > Deploy to GitHub Pages > Run workflow.

## Before you promote the site
- Confirm the WhatsApp number in `script.js` (`WHATSAPP_NUMBER`) and `index.html` is yours.
- Replace the placeholder product symbols with real photos if you have them.
- Add your delivery/rental terms to the site.
- Optional custom domain: add a `CNAME` file with your domain and set DNS to GitHub Pages.
