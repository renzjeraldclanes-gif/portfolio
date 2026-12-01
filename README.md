# Renz Jerald Clanes — Portfolio

A responsive personal web portfolio for **CIT 240: Open Source Programming** (Final Capstone, Option 1: Vanilla Web Stack). Built with HTML5, CSS3 and vanilla JavaScript only: no frameworks, no build step. Hosted on GitHub Pages.

**Live site:** https://YOUR-USERNAME.github.io/ (update after deploying)

The visual direction is documented in [`DESIGN.md`](DESIGN.md).

## Features

- **Semantic HTML5:** `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, with a skip link and ARIA labels.
- **Responsive CSS3:** mobile-first, CSS Grid and Flexbox, a 12-column grid (cards are col-4, three per row on desktop), breakpoints at 768px and 1024px.
- **Vanilla JavaScript:** mobile menu overlay with hamburger-to-X toggle, smooth scrolling, persisted light/dark theme, project filter by technology, scroll reveals with `IntersectionObserver` (reduced-motion aware).
- **Sections:** About, Technical Skills, Featured Projects (4 cards), Open Source and Capstone, Contact, Footer.

## Structure

```
renz-portfolio/
├── index.html
├── style.css
├── script.js
├── DESIGN.md
├── README.md
└── assets/        # profile and project images
```

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Before you publish

1. Replace `your-username` (GitHub and LinkedIn links) and `renz@example.com` in `index.html`.
2. Replace the placeholder images in `assets/` with a real portrait and project screenshots, then update the `src` values.
3. Update the project cards and the Open Source section to match your real work.

## Deploy to GitHub Pages

```bash
git init
git add .
git commit -m "feat: initial portfolio build"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git branch -M main
git push -u origin main
```

Then in the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `/ (root)` → Save.** Wait 1 to 2 minutes and open the Pages URL. Name the repo `<username>.github.io` for a user site or `portfolio` for a project site; all asset paths are relative, so both work.

## Suggested commit history

```
feat: initial portfolio build
feat: add skills matrix and project cards
feat: add mobile menu and smooth scrolling
feat: add theme toggle and project filter
style: refine responsive breakpoints
docs: write README and deployment steps
```