# Block Shift — Terms & Privacy Website

Static website for **Block Shift** (`com.funmintgames.blockcolourpuzzle`) hosting:
- `index.html` — Legal overview & support hub
- `privacy.html` — Privacy Policy (AdMob, Google UMP EEA consent, Firebase Analytics/Crashlytics/Remote Config, IAP)
- `terms.html` — Terms of Service
- `styles.css` — Responsive dark-theme styling matching Block Shift

## Before Publishing
Search for `support@funmintgames.com` in `index.html`, `privacy.html`, and `terms.html` and replace it with your real support email address.

## Host on GitHub Pages (Quick Steps)
1. Create a new public repository on GitHub (for example `block-shift-legal`).
2. Upload the contents of this `tnp-website` folder (`index.html`, `privacy.html`, `terms.html`, `styles.css`) to the repository's `main` branch root.
3. In GitHub: open **Settings > Pages**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
4. Your site will be live at `https://<your-github-username>.github.io/block-shift-legal/`.
5. Copy that URL into Unity (`Gameplay.unity` -> `GameplayCanvas/Setting popup` -> `SettingsPopupController` -> `Terms And Privacy Url`) and into Google Play Console (`App content > Privacy policy` -> `.../privacy.html`).
