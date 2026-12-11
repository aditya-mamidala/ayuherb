# AyuHerb — GitHub-ready CSE mini-project

A responsive, animated static website for documenting Indian medicinal-plant knowledge as an Indian Knowledge Systems (IKS) and Sustainable Development Goals (SDGs) mini-project.

## Files
- `index.html` — complete website structure
- `style.css` — responsive premium design, motion effects and reduced-motion support
- `script.js` — searchable/filterable plant library, profile popups and local knowledge explorer
- `assets/` — local SVG botanical illustrations and logo

## Publish directly with GitHub Pages
1. Create a GitHub repository named `ayuherb`.
2. Open the repository and choose **Add file → Upload files**.
3. Extract this ZIP on your device.
4. Upload `index.html`, `style.css`, `script.js`, and the entire `assets` folder (upload the contents, not the ZIP itself).
5. Commit the files to the `main` branch.
6. Go to **Settings → Pages**.
7. Under **Build and deployment**, select **Deploy from a branch**.
8. Select branch `main` and folder `/ (root)`, then click **Save**.
9. Wait for GitHub Pages to publish. Your site URL will look like `https://YOUR-USERNAME.github.io/ayuherb/`.

## Important technical note
This package is intentionally a static GitHub Pages version. It runs in the browser and does not require Python, Flask, a server or database setup. Search, category filters, profile popups and the knowledge explorer work using the bundled starter dataset. GitHub Pages cannot run Flask/Python or host SQLite as a live backend. To add accounts, persistent user data, a secure AI service or a real database later, deploy a backend separately and connect it through an API.

## Health and safety boundary
AyuHerb is an educational knowledge-preservation project, not a diagnostic or prescription system. The included plant entries describe traditional context and evidence limitations; they do not provide disease-specific prescriptions, doses or DIY medicinal recipes. Do not use the site to self-treat. Have all health content reviewed by qualified Ayurvedic and modern healthcare professionals before public deployment.

## Customisation
- Change plant records in `script.js` in the `plants` array.
- Replace or add local illustrations in `assets/`.
- Change colours, typography and animations in `style.css`.
- Footer credit is set to **Aditya**.
