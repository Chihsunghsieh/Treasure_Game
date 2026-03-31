
# Deploy to GitHub Pages

This command builds and deploys the treasure game to GitHub Pages.

## Prerequisites

- Git repository initialized and pushed to GitHub
- `gh` CLI installed and authenticated (`gh auth login`)
- Repository settings: **Pages** > **Source** set to `gh-pages` branch

## Steps

```bash
# 1. Install gh-pages package (if not already installed)
npm install --save-dev gh-pages

# 2. Update vite.config.ts
# Set base: '/repo-name/' (replace with your GitHub repository name)

# 3. Build and deploy
npm run build
npx gh-pages -d build
```

## Verify

- GitHub Pages URL: `https://<username>.github.io/<repo-name>/`
- Check **Settings** > **Pages** > **Deployments** for status

## Rollback

```bash
git branch -D gh-pages
git push origin --delete gh-pages
```
