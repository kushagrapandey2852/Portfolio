# Deployment plan: Portfolio from GitHub

## Information gathered
- Repo contains a single static page: `index.html`.
- Site has no build step (pure HTML/CSS/JS, including external CDN for `three.js`).

## Plan (GitHub Pages)
1. Ensure the folder is a git repo (init, add, commit).
2. Create/push to a GitHub repository.
3. Set GitHub Pages source to `Deploy from a branch` and folder `/ (root)`.
4. Wait for Pages to publish and confirm the live URL.

## Commands to run locally (Windows)
### 1) Initialize + push
- In `d:/CODING/Portfolio`:
```bat
git init
git add index.html
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git
git push -u origin main
```

### 2) Check status
```bat
git status
```

## GitHub Pages settings
- Repo → Settings → Pages
- Build and deployment:
  - Source: **Deploy from a branch**
  - Branch: **main**
  - Folder: **/(root)**
- Save.

## Followup steps
- Open the Pages “published site” URL.
- If any assets break (e.g., relative paths), ensure `index.html` is at the repository root.

