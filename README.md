# FarmMaster - All Livestock

A mobile-friendly livestock management web app. It supports broilers, layers, noilers, pigs, rabbits, goats, cattle and catfish.

## Files

- `index.html` — the app interface and application logic.
- `manifest.webmanifest` — metadata used when installing the app to a compatible device.
- `sw.js` — caches the app shell so it can reopen offline after the first successful visit.
- `icons/farmmaster.svg` — app icon and favicon.
- `.nojekyll` — tells GitHub Pages not to run Jekyll processing.
- `README.md` — this guide.

## Publish with GitHub Pages

1. Upload all files and the `icons` folder to the **root** of your repository. Keep the names and folder structure unchanged.
2. Commit the files to your `main` branch.
3. Open your GitHub repository and choose **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then save.
6. Wait for GitHub Pages to publish. Open the Pages URL shown in Settings → Pages.

## Install on Android

1. Open the published HTTPS URL in Chrome.
2. Visit once while online so the service worker can cache the app shell.
3. Use Chrome's menu and choose **Install app** or **Add to Home screen** if offered.

## Important notes

- Farm records are saved in browser local storage on that device. They do not automatically sync between devices or users.
- Export a backup from inside the app regularly. Clearing browser data can erase locally stored records.
- Service workers require HTTPS (GitHub Pages provides HTTPS) or localhost.
- Offline mode caches the app files, but the first visit must be online.
- Browser notifications and reminders are not guaranteed while the browser is fully closed.
- Health and feed formulation schedules are planning aids. Confirm veterinary care and balanced feed rations with qualified professionals.
