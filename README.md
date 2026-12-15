# Sun Sang Die-casting Metal Manufactory – Website

Static trilingual website (English / 普通话 / 粵語). No build step, no dependencies.

## Files
- `index.html` – the whole site (HTML, CSS, JavaScript, and all translations)
- `images/` – logo, certificates and photos
- `.nojekyll` – tells GitHub Pages to serve files as-is

## Publish on GitHub Pages
1. Create a new repository on GitHub (e.g. `sunsang-website`).
2. Upload the **contents** of this folder to the repository root (so `index.html` is at the top level).
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

Custom domain: add it under Settings → Pages → Custom domain, then point your DNS to GitHub Pages.

## Editing
- Text: edit `index.html`. English is the text in the HTML; Mandarin and Cantonese are in the `T` object near the bottom (match the `data-k` keys).
- Photos: replace files in `images/` using the same file names.
