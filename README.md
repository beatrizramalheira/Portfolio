# Beatriz Ramalheira — Portfolio (GitHub Pages)

Static desktop-first portfolio matching the Figma file. Hosted on **GitHub Pages**.

## Before you publish

1. **Contact links** — In `index.html`, `about.html`, and the footer, replace:
   - `YOUR_EMAIL@example.com`
   - `https://www.linkedin.com/in/YOUR-LINKEDIN`
2. **CV** — Copy your PDF to `assets/cv.pdf`:
   ```bash
   cp ~/Desktop/Beatriz_Ramalheira_CV_EN.pdf assets/cv.pdf
   ```
3. **Remove** the grey helper text under Contact on `index.html` once links work.

## Publish on GitHub (first time)

From this folder:

```bash
cd "/Users/lemosbea/Portfolio Test"

git add -A
git commit -m "Add static portfolio for GitHub Pages"

# Create repo on GitHub (pick a name, e.g. portfolio)
gh repo create portfolio --public --source=. --remote=origin --push
```

If you prefer the site at `https://YOUR_USERNAME.github.io/portfolio/` (project site), you're done after enabling Pages (next step).

### Enable GitHub Pages

1. GitHub → your repo → **Settings** → **Pages**
2. **Build and deployment** → Source: **Deploy from a branch**
3. Branch: **main** → folder: **/ (root)** → Save
4. Wait 1–2 minutes; open the URL GitHub shows (e.g. `https://username.github.io/portfolio/`)

### Optional: user site (`username.github.io`)

Rename the repo to **`YOUR_USERNAME.github.io`** (must match your GitHub username). Pages will serve at `https://YOUR_USERNAME.github.io/` with no `/portfolio` path.

## Local preview

```bash
cd "/Users/lemosbea/Portfolio Test"
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080)

## Next steps (content)

Case pages are **V1** (overview + banner). To match Figma desktop fully:

- Export remaining screenshots from Figma into `assets/images/`
- Expand `work/*.html` with Process, Discover, and Conclusion sections (copy from Figma)
- Add hero leaf vectors later if desired

## Structure

```
index.html          Home + projects + contact
about.html          About
work/fly-out.html   Case study
work/downtime.html
work/ctas.html
css/styles.css      Tokens + layout (1440 / 128 gutter)
assets/images/      Project thumbnails and banners
```