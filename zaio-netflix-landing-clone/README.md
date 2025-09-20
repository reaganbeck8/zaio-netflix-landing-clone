# Netflix ZA Landing Clone

This repository contains a static HTML/CSS clone of the Netflix landing page (South Africa / ZA region style) for learning and prototyping purposes.

## Project structure

- `index.html` — Main page markup. Semantic HTML with header, hero, features, FAQ (details/summary), and footer.
- `style.css` — Responsive stylesheet (flexbox + media queries). Includes comments and notes for maintainers.
- `assets/` — Local images and media (logo image can be placed here).

## Features

- Semantic, accessible markup using `<header>`, `<section>`, `<footer>`, `<details>`, and `<summary>`.
- Responsive hero and features sections with a TV mockup and autoplay looping video.
- CSS-only FAQ section using `<details>` elements.
- Client-side image transparency fix: a small script processes a local PNG logo and makes near-white pixels transparent in the browser; a text fallback is provided.

## How to run

Open `index.html` directly in your browser, or serve the folder with a static server for better CORS behavior (recommended when testing local assets):

```powershell
# from the project root
python -m http.server 8000
# then open http://localhost:8000
```

## Adding the original logo

If you have the original Netflix wordmark (PNG/SVG), place it at `assets/netflix-wordmark.png` (or replace the current file in `assets/`). The page will use it automatically; if the PNG includes a white background, a small client-side script attempts to remove near-white pixels for local testing.

## Accessibility notes

- Use a single `<h1>` per page. Keep content order semantic for screen readers.
- The FAQ uses native `<details>`/`<summary>` which provides keyboard access by default.
- Consider adding `prefers-reduced-motion` handling to disable autoplay video for users who opt out.

## Suggested improvements

- Replace inline client-side image processing with a pre-processed transparent PNG or SVG for production.
- Add unit/visual tests and a basic build script if this grows into a larger project.
- Externalize theme tokens into CSS variables.

## License & attribution

This project is a learning exercise and should not be used for commercial redistribution of copyrighted assets. Remove or replace copyrighted logos and media for any public use.

---

If you like, I've added a small `package.json` with a local dev server script.

## Contributor

- Reagan Beck

## Coding standards

- HTML:
	- Use semantic elements where appropriate (header, nav, main, section, footer).
	- Keep markup accessible: descriptive alt text, avoid empty links, single `<h1>` per page.
- CSS:
	- Prefer low specificity selectors and avoid !important.
	- Group layout-related rules, typography, and component styles.
	- Add CSS variables for color and spacing when theming is required.
- JavaScript:
	- Small, focused scripts only. Prefer progressive enhancement and avoid mutating global state.

## Changelog (complete session summary)

All changes were performed in the `zaio-netflix-landing-clone` folder during this session. Key edits and timeline:

- Created a semantic landing page structure in `index.html` (header, hero with CTA, features with TV demo, footer).
- Rewrote `style.css` with a cleaned, responsive stylesheet (flexbox layout, hero overlay, media queries at 900px and 480px).
- Fixed a malformed CSS wrapper and moved the Google Fonts `@import` to the top of the stylesheet.
- Added a text-based NETFLIX fallback logo and support for an optional local wordmark image (placed in `assets/`).
- Implemented client-side PNG background cleanup: a canvas-based script in `index.html` attempts to make near-white pixels transparent for local testing; includes a text fallback when processing fails.
- Adjusted header, navbar, and sign-in button spacing; increased logo size and enforced a 148×40 display box for both image and text fallback.
- Integrated a TV mockup with a looping, muted, autoplay video and tuned CSS to position the video within the TV frame.
- Added a semantic, CSS-only FAQ section using `<details>`/`<summary>`, initially as a two-column grid then updated to stack vertically for all breakpoints.
- Added senior-developer comments throughout `index.html` and `style.css` describing intent, accessibility notes, and future improvements.
- Created `README.md` describing the project and added contributor, coding standards, and a complete changelog.
- Added `package.json` with a `start`/`dev` script using `npx http-server` for local development. 

Author is `Reagan Beck`.

