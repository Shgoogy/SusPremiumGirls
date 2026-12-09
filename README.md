# AFTERHOURS — fictional 18+ oddities directory

This is a static GitHub Pages website. It is **not a game store**: the entries are fictional oddities, media listings, imaginary places, and made-up services. Buttons are demo-only.

## Upload to GitHub Pages
1. Create a repository, for example `afterhours`.
2. Extract this ZIP.
3. Upload `index.html`, `detail.html`, `style.css`, `script.js`, and the `assets` folder to the repository root.
4. Open Settings → Pages.
5. Choose Deploy from a branch, branch `main`, folder `/(root)`, then Save.

## Your image
The uploaded cat image is saved as `assets/cat-gesture.webp` and used as the cover art for the first listing, THE CAT INCIDENT.

## Edit listings
Edit the `listings` array in `script.js`. Each listing gets a detail page at `detail.html?id=THE-ID`. To use another image, put it in `assets/` and set its `image` field to the relative path, such as `assets/my-image.webp`.
