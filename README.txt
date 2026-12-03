RAYYAN BIN WAJID — RESPONSIVE PORTFOLIO
=======================================

CONTENTS
- index.html: portfolio page
- styles.css: responsive desktop/tablet/mobile styling
- script.js: navigation and interactive effects
- START-LOCAL-SERVER.bat: private local preview on this PC
- .nojekyll: GitHub Pages static-site helper

1) PREVIEW ON YOUR WINDOWS PC (NO IP ADDRESS SHARING)
1. Extract this ZIP.
2. Open the extracted folder in VS Code (File > Open Folder).
3. Double-click START-LOCAL-SERVER.bat, or run it from File Explorer.
4. On this same PC, open http://localhost:9000
5. Keep the terminal window open while previewing. Press Ctrl+C to stop.

The local server binds only to 127.0.0.1. It is intended for this PC only;
other devices cannot use your localhost address. No LAN IP is displayed or shared.

2) USE THE SAME LINK ON PC AND MOBILE (RECOMMENDED)
To open the portfolio on your phone and computer with one identical link,
publish it using GitHub Pages:
1. Create/use the repository named: rayyan33288.github.io
2. Upload the CONTENTS of this extracted folder to the repository root.
   IMPORTANT: index.html must be at the root, not inside another folder.
3. On GitHub, open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select branch main and folder /(root), then Save.
6. Wait for deployment, then open: https://rayyan33288.github.io/

That public HTTPS URL works on phones, tablets and computers from anywhere.
It does not reveal your home/local IP address. GitHub Pages is public hosting;
anything in this repository/site should be treated as public. Do not upload
passwords, private keys, secret tokens, or personal documents.

3) BEFORE SHARING
- The portrait currently uses a placeholder. Add your own photo at
  assets/profile-photo.jpg if you want it displayed.
- Replace YOUR_EMAIL@example.com in index.html with the email you want public.
- Replace the LinkedIn/GitHub placeholder links with your profile URLs.
- Review all details before publishing.

TECHNOLOGY
Plain HTML, CSS and JavaScript. No HTML/CSS/JavaScript packages, npm install,
or build process is required. Python is used only for the local preview server.
