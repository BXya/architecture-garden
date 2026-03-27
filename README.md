# Architecture Digital Garden

A Morphosis-inspired architecture theory site with animated ASCII background, deployed on GitHub Pages.

## Features

- **Animated ASCII background** — generative Morphosis-style perforated facade pattern using canvas
- **Static ASCII facade panel** — drawn facade section of Caltrans District 7 HQ
- **Interactive resolution cube** — hover architect nodes to see F/S/M signatures
- **Zero dependencies** — pure HTML/CSS/JS, no build step needed

## Deploy to GitHub Pages

### Option A — Automatic (recommended)

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Under **Source**, select **GitHub Actions**
4. The `.github/workflows/deploy.yml` will handle everything on every push to `main`
5. Your site will be live at `https://YOUR-USERNAME.github.io/REPO-NAME/`

### Option B — Manual (classic)

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Under **Source**, select **Deploy from a branch**
4. Choose `main` branch, root `/` folder
5. Click Save — site goes live in ~60 seconds

### Option C — Deploy from CLI

```bash
# Install gh CLI if needed: https://cli.github.com
gh repo create architecture-garden --public --source=. --push
# Then enable Pages in Settings → Pages → GitHub Actions
```

## Local development

No build step — just open `index.html` in a browser, or serve locally:

```bash
# Python
python -m http.server 8000

# Node
npx serve .

# VS Code
# Install Live Server extension, right-click index.html → Open with Live Server
```

## Customise

All content is in `index.html`. Key areas to edit:

- **Hero text** — `.hero h1` and `.hero-meta p`
- **Entry cards** — `.entry-card` blocks in the `#notes` section
- **Site title & nav** — `.site-header`
- **Footer** — `.site-footer`
- **ASCII density/speed** — `morphosisNoise()` and `t += 0.008` in the script
- **Color palette** — CSS custom properties in `:root`

## File structure

```
.
├── index.html              ← entire site (self-contained)
├── .github/
│   └── workflows/
│       └── deploy.yml      ← GitHub Actions Pages deployment
└── README.md
```
