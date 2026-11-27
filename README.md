# Sachin Sharma, personal website

A single-page static site. No build step.

- `index.html`: all content, styles and the small menu script
- `assets/`: CV, favicon, and `og-image.png` (the picture shown when the link is shared)
- `robots.txt`, `sitemap.xml`: help search engines find the site

## Add your photo
Save a portrait (roughly 4:5, at least 600 px wide) as `assets/profile.jpg`. It appears in the hero automatically; until then your initials show.

## Research help and collaboration
The "Research help" and "Collaborate" buttons open a short form (name, email or phone, message) that is emailed to you the same way as CV requests.

## CV requests
The "Download CV" button asks visitors for their name and an email or phone number before showing the CV.
Their details are emailed to sachinsharmace@gmail.com through FormSubmit (formsubmit.co, free, no account).
The very first request triggers a one-time "Activate form" email from FormSubmit: click the link in it, or later requests won't reach you.
To use a different inbox, change FORM_ENDPOINT near the bottom of index.html.
The CV lives at an unlisted file name (assets/cv-sachin-sharma-8f3k2q.pdf) so it isn't easy to guess; this is a polite gate, not real security.

## Gallery
Photos live in `assets/gallery/<album>/` named `1.jpg`, `2.jpg`, ... The section and its menu link
stay hidden until at least one photo exists. Captions and new albums are set in the `GALLERY` list near
the bottom of `index.html` (copy the APCCAS entry and change the folder, title and place).

## Deploy to GitHub Pages
Replace the files in the root of the `onsachinsharma.github.io` repository with these files and commit.
Delete the old `styles.css`, `script.js` and `assets/Sachin_Sharma_CV.pdf` (the old public CV link); they are no longer used.

## Custom domain later
Add a file named `CNAME` containing your domain (e.g. `sachinsharma.com`), point the domain's DNS at GitHub Pages,
and replace `https://onsachinsharma.github.io/` with the new address in `index.html`, `robots.txt` and `sitemap.xml`.
