# belongly-legal

Static legal pages for the Belongly iOS app.

## Pages

- `index.html` — landing with links
- `privacy.html` — Privacy Policy (English, GDPR)
- `impressum.html` — Impressum (German, § 5 TMG)
- `support.html` — Support page (English)

## Setup GitHub Pages

1. Push this repo to GitHub as **public** repository
2. Repo settings → **Pages** → Source: `main` branch, folder: `/ (root)`
3. URLs will be:
   - `https://belongly-app.github.io/belongly-legal/`
   - `https://belongly-app.github.io/belongly-legal/privacy.html`
   - `https://belongly-app.github.io/belongly-legal/impressum.html`
   - `https://belongly-app.github.io/belongly-legal/support.html`

## App Store Connect

- **Privacy Policy URL:** privacy.html
- **Support URL:** support.html
- **Marketing URL (optional):** index.html
- **License Agreement:** leave empty → Apple's Standard EULA applies

## Before going live

- [ ] Fill in `[DATUM EINFÜGEN]` in `privacy.html`
- [ ] Verify Impressum address is current
- [ ] Test all pages on mobile
