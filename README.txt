GOOFY APP — LILIAN'S MINISTRY OF NONSENSE
Made for Lilian by Alex

QUICK PREVIEW (NO INSTALLATION)
Extract the ZIP. Double-click index.html in a browser. The six activities and duck work without a server; the install/offline PWA feature requires localhost or HTTPS.

RUN ON WINDOWS
1. Install Python 3 from https://www.python.org/downloads/ if needed. Select "Add Python to PATH" if prompted.
2. Extract the ZIP.
3. Double-click Start_Goofy_App.bat, leaving its terminal open.
4. If the browser opens too early, refresh http://localhost:8000.
5. Close the terminal to stop the server.

OR MANUALLY
Open a terminal in the extracted folder (on Windows, type cmd in File Explorer's address bar).
Run: python -m http.server 8000
On Windows you may use: py -m http.server 8000
On macOS/Linux you may use: python3 -m http.server 8000
Open http://localhost:8000.

DEPLOY ON VERCEL
1. At github.com/new, create a repository (private is fine). Upload the extracted files, not the ZIP. Put index.html, manifest.webmanifest, sw.js and the icons in the repository root.
2. Go to vercel.com/new and sign in with GitHub. Import the repository.
3. Framework Preset: Other. Root Directory: repository root. Build and Install Commands: blank. Output Directory: . (the root).
4. Deploy. Share the generated HTTPS vercel.app URL with Lilian.
Vercel's Hobby tier is for personal, non-commercial use, subject to its limits.

INSTALL ON A DEVICE
Visit the HTTPS deployed URL (or localhost on the same computer). On Chrome/Edge desktop, look for Install in the address bar/browser menu. On Android Chrome, tap menu > Install app or Add to Home screen. On iPhone Safari, Share > Add to Home Screen. Browser support varies.
The app supports offline use after the service worker has finished caching the site. For a phone on the same Wi-Fi, a local network HTTP address may work to preview, but HTTPS is normally required for PWA installation. A deployed Vercel URL is easiest.

PRIVACY
No analytics, accounts, external APIs, database, microphone or camera. Giggle points and high score are stored only in the browser. The virtual hug is just an animation; it does not transmit a message. The humour is fictional and affectionate. The app is not password-protected, so anyone with a deployed link could view it; avoid publishing sensitive personal information.

CUSTOMISE
Open index.html in Notepad or VS Code. Edit the jokes, roasts, duckLines, headlines, court, prizes, or secret message in the script section. Re-upload the changed file to GitHub for Vercel to redeploy.
If updating the app later, increase the service-worker CACHE version if you change the cached assets.

Files: index.html, manifest.webmanifest, sw.js, icons, Start_Goofy_App.bat, README.txt.
