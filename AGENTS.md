# Free-lance-Projects

## Cursor Cloud specific instructions

This repository is a static personal portfolio website. The application code lives on
the `feature-portfolio-website` branch (the base `master` branch only contains a
`README.md`). Work that needs to run or modify the site should be based on that branch.

### Project layout
- `index.html` — single-page portfolio (hero, about, skills, projects, contact).
- `css/styles.css` — all styling (responsive, mobile burger menu).
- `js/script.js` — mobile nav toggle + smooth-scroll for in-page anchor links.

There is no build step, package manager, framework, or backend — it is plain
HTML/CSS/JS. External Google Fonts are loaded from a CDN, so the styled font requires
network access (the site still renders and works fully offline with fallback fonts).

### Run it (development)
Serve the repo root with any static file server, e.g. the pre-installed Python:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. There is no hot-reload; refresh the browser after
editing files.

### Lint / test / build
There is no configured lint, automated test suite, or build command in this repo.
