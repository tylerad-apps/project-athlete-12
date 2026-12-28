# PROJECT ATHLETE 12 — Android installable web app

This is a Progressive Web App (PWA) project. It is designed for Android Chrome and can be installed to the home screen after it is hosted on an HTTPS address.

## Included
- Six sections: Home, Train, Fuel, Recipes, Recover, Progress
- Recipe cards with estimated calories, protein, carbohydrate and fat per serving
- Exercise and mobility demonstration links (YouTube search results)
- Recipe-specific cooking video search links
- Add a recipe's macros directly to the daily nutrition log
- Training checklists, workout notes, mobility checklists, back symptom check-ins
- Weight trend chart, waist/steps/sleep tracking, weekly review
- Local device storage and JSON backup export/import
- Offline caching after first successful load

## Video links
- Exercise, mobility and cooking buttons open YouTube search results in a new browser tab. Choose a clear, reputable demonstration and check that it matches your exercise variation and ability.
- These are search links, not a curated or hosted video library. Video presenters and clothing vary; the app does not currently provide a custom recurring presenter. An internet connection is needed to watch videos.

## Important
- Data is stored locally in the browser on the device. It is not synced to an account or cloud.
- Export a backup regularly. Clearing site data or uninstalling may erase locally stored data.
- This is a self-tracking tool, not a medical device or a substitute for advice from your GP/physio.
- Browser-based reminders and dependable notifications are not included in this build.
- The program content is a starting framework. Given the user's recurring lower-back episodes, speed, jumping and loaded movements should be progressed conservatively and with treating-clinician guidance.

## Publish it so Android can install it
A PWA must be served from HTTPS (or localhost). You cannot get full PWA installation/offline support by simply opening `index.html` from a downloaded ZIP.

One simple route is GitHub Pages:
1. Create a new repository on GitHub.
2. Upload all files in this folder to the repository root.
3. In repository Settings → Pages, enable deployment from the `main` branch and `/ (root)`.
4. Wait for GitHub Pages to provide the HTTPS site address.
5. Open that address in Chrome on your Android phone.
6. Use Chrome's menu → Install app (or Add to Home screen, depending on Chrome version).

After the site is hosted, you can install it. The ZIP is the complete site source bundle.
