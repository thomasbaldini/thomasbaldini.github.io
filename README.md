# Personal academic website

Plain HTML/CSS, served by GitHub Pages. No build step.

- `index.html` – all content. Look for `EDIT` comments.
- `style.css` – design (colors at the top).
- `assets/` – photo, CV PDF, slides, favicon.

## Update the site

1. Edit `index.html` (or drop a new file in `assets/`).
2. Preview locally: `python -m http.server 8000` then open http://localhost:8000
3. Publish:
   ```
   git add -A
   git commit -m "Update site"
   git push
   ```
   GitHub Pages refreshes within a minute or two.
