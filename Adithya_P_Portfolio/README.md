# Adithya P — Personal Portfolio

A responsive personal portfolio built with plain HTML, CSS and vanilla JavaScript.

## Project structure

All files are kept directly in the project root. There are no asset or image subfolders.

- `index.html` — portfolio page
- `style.css` — responsive styling
- `main.js` — mobile navigation interaction
- `profile.webp` — supplied profile photograph
- `resume.pdf` — PDF generated from the supplied Adithya P resume document

## Run locally

Open `index.html` in a browser, or start a simple local server from this directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

The resume download links point to `./resume.pdf` and use relative paths. No build step or third-party JavaScript dependency is required. The font stylesheet references Google Fonts; the page uses system sans-serif fallbacks if the fonts are unavailable.
