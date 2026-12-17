# Personal homepage

Static single-page academic homepage (no build step, no Jekyll required).

## Files
- `index.html` — all content. Replace every `YOUR NAME` / `XXX` / `#` placeholder.
- `assets/css/style.css` — styling (light + dark mode, responsive).
- `assets/img/photo.jpg` — profile photo (square crop, ~600×600 px).
- `assets/file/CV.pdf` — your CV.

## Preview locally
```bash
cd ~/Desktop/homepage
python3 -m http.server 8000   # then open http://localhost:8000
```

## Deploy to GitHub Pages
1. Create a repo named `<your-github-username>.github.io`.
2. From this folder:
   ```bash
   git init && git add -A && git commit -m "Initial homepage"
   git branch -M main
   git remote add origin git@github.com:<username>/<username>.github.io.git
   git push -u origin main
   ```
3. Add an empty `.nojekyll` file if you ever use folders starting with `_`.
4. The site goes live at `https://<username>.github.io/` within a minute or two.
