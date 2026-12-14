PF & ESIC HRMS – GitHub Pages PWA
==================================

PACKAGE CONTENTS
- index.html
- manifest.json
- service-worker.js
- icons/icon-192.png
- icons/icon-512.png

GITHUB REPOSITORY
Repository: JackRana005/HR-Tracker
Branch: main
Publishing: GitHub Pages, /(root)

UPLOAD INSTRUCTIONS
1. Open https://github.com/JackRana005/HR-Tracker
2. Open the main repository page and choose Add file > Upload files.
3. Extract this ZIP on your computer.
4. Upload the CONTENTS of the extracted PF_ESIC_HRMS_PWA folder:
   index.html, manifest.json, service-worker.js, and the icons folder.
   Do not upload an extra PF_ESIC_HRMS_PWA folder inside the repository.
5. Commit changes to the main branch.
6. Wait for GitHub Pages to finish publishing.
7. Open https://jackrana005.github.io/HR-Tracker/

PWA INSTALLATION
- Open the published HTTPS website in Chrome or Edge.
- Use the browser Install app option (or the install icon in the address bar).
- On Android, use Chrome menu > Install app / Add to Home screen.

IMPORTANT
- Keep the icons folder name exactly as "icons".
- Keep icon filenames exactly as icon-192.png and icon-512.png.
- Keep manifest.json and service-worker.js at the repository root beside index.html.
- Excel import/export uses SheetJS from jsDelivr CDN. It needs internet for the first load.
  The service worker caches the library after a successful online load for later use.
- Open the published site over HTTPS. Service workers do not work from a local file:// path.
- Test with copied/sample payroll data before using real payroll data or submitting statutory files.
- This app prepares upload files; it does not submit returns or challans to EPFO/ESIC.
