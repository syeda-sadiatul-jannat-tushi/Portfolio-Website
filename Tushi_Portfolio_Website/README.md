# Tushi portfolio
A static HTML/CSS/JavaScript website based on the supplied CV. No npm, framework, server, database or API keys are required.

## Run locally
Open index.html in a browser, or open this folder in VS Code and use Live Server. Alternatively, with Python installed, run `python -m http.server 8000` in this folder and visit http://localhost:8000.

## Customize
- index.html: change content, add verified project links, update research responsibilities and dates when available.
- style.css: edit colors in :root, typography, spacing and layout.
- script.js: mobile menu behavior.
- Project showcases: `assets/projects/shopping-app.webp` and `assets/projects/mini-marvels.webp`. Award and event photographs: `assets/achievements/programming-champion.jpg` and `assets/achievements/neub-junior-iupc-2025.webp`. All are clickable and open full-size in a new tab. The existing profile image is `assets/profile.png`.
- The page includes the supplied LinkedIn profile and NEUB contest standings URLs, project repository links and profile photo. Verify external URLs and contest details before publishing.
- Your email and WhatsApp contact link are visible and will be public. The shopping showcase also contains example account details; review them before publication. To add a CV download, first remove private details from your PDF as desired, save it as assets/CV.pdf, then uncomment the Download CV anchor in index.html. A PDF is not included.

## Deploy on Vercel
1. Create a GitHub repository and upload these files at its root (index.html should be at the top level).
2. Sign in to Vercel with GitHub, choose Add New > Project, and import your repository.
3. Choose Other for Framework Preset, leave build command blank (enable override if necessary), and keep the root/output directory as the project root (.). No environment variables are needed.
4. Click Deploy, then open the URL Vercel provides. Future pushes to the production branch update your site.

Keep the assets folder and its subfolders when deploying the website.
