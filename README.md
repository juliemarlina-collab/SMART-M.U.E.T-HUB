# SMART MUET HUB 2.1.1 — Organised repository

Root `index.html` is required for GitHub Pages. Learning pages are in `pages/` (homepage: `pages/home.html`), styles in `css/`, scripts in `js/`, image collections in `assets/images/`, audio in `assets/audio/`, favicon in `assets/hub/`, and legacy setup notes in `docs/`. Legacy notes may refer to original paths; use this README for the new structure. Deploy to the separate SMART-MUET-HUB repository.

# SMART MUET HUB 2.1 — Landing + Learning Homepage
Deploy this ZIP to a **new** repository (suggested SMART-MUET-HUB), not the existing MC@PolyCC repository. Extract contents into repository root and enable GitHub Pages from main / root.
- index.html: public landing page
- pages/home.html: learning homepage with eight module categories and browser-local visit history (not completion or marks)
- pages/orientation.html and other module pages: retained from V2.0, not redesigned
- assets/images/heroes and assets/images/icons: optimised supplied images; writing icon is a temporary inline SVG
- css/hub.css and js/hub.js: independent homepage motion and navigation
- Full-test external result submissions disabled in vault05-sync.js to avoid mixing production records. Review authentication, privacy and assessment security before enabling a separate endpoint. Existing learning content and question logic otherwise retained.
- The OG image uses a relative path until the final deployment URL is known; update it to the final absolute HTTPS URL for reliable social previews.
- The old MC@PolyCC repository is not modified by this package.
