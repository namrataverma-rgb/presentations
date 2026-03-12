# FNPL Funded Loans Profile Chart

A single-page HTML chart of FNPL funded loans profile by month. Optimized for export as image and for [GitHub Pages](https://pages.github.com/).

## Push as GitHub Page

Run these in your terminal (from this folder or after `cd fnpl-funded-loans-chart`):

```bash
# 1. Create a new repo on GitHub named: fnpl-funded-loans-chart
#    (github.com → New repository → name it → Create)

# 2. Init git (if not already), add, commit
git init
git add index.html README.md .nojekyll
git commit -m "Add FNPL funded loans chart"

# 3. Add your repo as remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/fnpl-funded-loans-chart.git

# 4. Push (use main or master to match your default branch)
git branch -M main
git push -u origin main

# 5. Enable GitHub Pages
#    Repo → Settings → Pages → Source: Deploy from a branch
#    Branch: main, folder: / (root) → Save
```

Your chart will be live at:

**https://YOUR_USERNAME.github.io/fnpl-funded-loans-chart/**

## Local

Open `index.html` in a browser or run:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000
