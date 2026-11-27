# Sachin Sharma — Personal Academic & Research Portfolio

A responsive static website designed for GitHub Pages and the custom domain `sachinsharma.com`.

## Files
- `index.html` — page content and structure
- `styles.css` — responsive visual design
- `script.js` — mobile navigation, project filters and current year
- `CNAME` — GitHub Pages custom domain
- `assets/Sachin_Sharma_CV.pdf` — CV supplied for this portfolio
- `assets/favicon.svg` — site favicon

## Publish with GitHub Pages
1. Create a GitHub repository named `sachinsharma.github.io` (or another repository if you prefer project Pages).
2. Upload the contents of this folder to the repository's root. Keep `index.html` at the root.
3. In GitHub, open **Settings → Pages**. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. In the Pages custom-domain field, enter `sachinsharma.com`. The included `CNAME` file already contains this domain.
5. At your domain registrar, configure DNS:
   - Apex/root (`@`) A records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Optional AAAA records: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - `www` CNAME: `sachinsharma.github.io`
6. After DNS propagates, enable **Enforce HTTPS** in Settings → Pages.

DNS values and GitHub Pages instructions can change; verify against GitHub's current documentation before making DNS changes.

## Before publishing
- Review all project descriptions and publication statuses.
- Confirm the contact details you want publicly visible.
- The CV PDF is included for convenience; remove it if you do not want the phone number and other CV details publicly downloadable.
- Add project images, circuit diagrams or links to papers only where you have permission to publish them.
- The website uses Google Fonts from fonts.googleapis.com; it falls back to system fonts if unavailable.

## Local preview
Open `index.html` in a browser, or run a local static server from this folder, for example:

```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.
