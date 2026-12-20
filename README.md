# Daily Schedule

The calculator starts with today's local date and displays A or B. A is assigned to 20 December 2026 and every second day thereafter; B is the alternate day.

## Deploy on GitHub Pages
1. Create a repository and upload the five application files at its root.
2. Go to Settings > Pages > Build and deployment.
3. Select Deploy from a branch, choose main and / (root), and save.
4. Open the published HTTPS URL after deployment.

## Install on Android
1. Open the published URL in Chrome while connected to the internet.
2. Open the three-dot menu and choose Install app, Install and create shortcut, or Add to Home screen (the label depends on Chrome).
3. Complete installation and open the app from the home screen.
4. After the initial online load finishes, check offline operation using airplane mode.

The app uses relative file paths, so GitHub Pages project subdirectories work.
Opening index.html directly also calculates dates, but installation and service-worker offline caching require HTTPS (or localhost for testing).

To update cached assets in future, change the CACHE version in service-worker.js.
