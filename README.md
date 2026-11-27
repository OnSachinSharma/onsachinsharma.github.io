# Sachin Sharma, personal website

A single-page static site. No build step.

- `index.html`: all content, styles and the small menu script
- `assets/`: CV, favicon, and `og-image.png` (the picture shown when the link is shared)
- `robots.txt`, `sitemap.xml`: help search engines find the site

## Add your photo
Save a portrait (roughly 4:5, at least 600 px wide) as `assets/profile.jpg`. It appears in the hero automatically; until then your initials show.

## Deploy to GitHub Pages
Replace the files in the root of the `onsachinsharma.github.io` repository with these files and commit.
Delete the old `styles.css` and `script.js`; they are no longer used.

## Custom domain later
Add a file named `CNAME` containing your domain (e.g. `sachinsharma.com`), point the domain's DNS at GitHub Pages,
and replace `https://onsachinsharma.github.io/` with the new address in `index.html`, `robots.txt` and `sitemap.xml`.
