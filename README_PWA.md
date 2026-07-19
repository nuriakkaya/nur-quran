# PWA files for Nur Quran

These files were added to enable a Progressive Web App experience. They are committed on branch `pwa/add-service-worker`.

Files added:
- manifest.json
- service-worker.js
- offline.html
- sw-register.js

Notes & next steps:
1. The repository currently contains a build ZIP `nur-quran-netlify_6.zip` which includes the built site (index.html + assets). To complete PWA integration you should replace the index.html inside that ZIP with a version that includes the manifest link and service worker registration script, or deploy the extracted build with these files present at the root.

Example additions to your site's HTML (insert into <head> & before </body>):

  <link rel="manifest" href="/manifest.json">
  <meta name="theme-color" content="#ffffff">

  <!-- at end of <body> -->
  <script src="/sw-register.js"></script>

2. If you want I can update the ZIP in the repo to contain the modified index.html; I didn't alter the ZIP itself because binary ZIP updates are sensitive. If you want me to update the ZIP too, respond and I'll replace it with a rebuilt ZIP containing the updated index.html.

3. To test locally:
   - Serve the files from a local HTTP server (service workers require HTTPS or localhost). Example: `npx http-server -c-1` or `python -m http.server`.

