# Xin Wang | Academic Website

A standalone academic portfolio built with HTML, CSS and JavaScript. No Node.js, package installation, server, or build process is required.

## Deploy to GitHub Pages

1. Create a GitHub repository named `YOUR_USERNAME.github.io` (use your real GitHub username, lowercase). If you already have a user site, choose a separate project repository instead.
2. Upload **all files inside this archive** to the root of the repository, including `index.html`, `styles.css`, `app.js`, `Xin_Wang_CV.pdf`, `assets/`, and `.nojekyll`. Commit to the `main` branch.
3. Open the repository's Settings > Pages.
4. Under Build and deployment choose Deploy from a branch, then select `main` and `/(root)`. Save.
5. When the deployment succeeds, visit `https://YOUR_USERNAME.github.io/` (or the project URL shown by GitHub Pages).

Official instructions: https://docs.github.com/en/pages/quickstart

## Preview locally

Open `index.html` in your browser, or serve the folder:

    python -m http.server 8000

Then open http://localhost:8000.

## Update your site

- Edit `index.html` to update your bio, research, teaching and contact details.
- Edit the publications array in `app.js` to add or update publications.
- Edit `styles.css` to change the site's appearance.
- Replace `Xin_Wang_CV.pdf` with an updated CV of the same filename.

Review the original CV PDF and details before publishing: GitHub Pages typically makes your website publicly accessible. The archive includes the PDF as supplied, including the contact information and manuscripts listed in it.

Publication links are Google Scholar searches, not verified DOI links. The site intentionally does not use a placeholder portrait.

University logos are included in the assets folder. See assets/SOURCES.txt for origins, trademark notes, and brand guidelines. Review permissions before public hosting. HKUST uses a plain text identifier.
