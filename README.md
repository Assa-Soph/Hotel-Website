# Hotel Project

Static website for a hotel. This repository contains HTML and image assets for a small static site.

How to publish to GitHub Pages

1. Initialize git, commit files, and push to a new GitHub repository (commands below).
2. By default this repo is configured so pushing to the `main` branch will trigger a GitHub Actions workflow that deploys the site to GitHub Pages.

Quick commands (PowerShell):

```powershell
cd "c:\Users\USER\OneDrive\Documentos\VS.Hotel Project"
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/<REPO_NAME>.git
git push -u origin main
```

If you prefer the web UI, create a new repo on GitHub and push your code there. Then enable Pages in the repo settings (Pages -> branch: main / folder: root).

If you want the site to be served directly at the repository root without redirects, rename `Hotel.html` to `index.html` or replace `index.html` with the site content.
