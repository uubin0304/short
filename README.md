# GitHub Pages URL Shortener (Simple, No Server)

Use your GitHub Pages as a personal URL shortener:
- Short link format: `https://<username>.github.io/go/<slug>`
- All redirects are client-side (JS) using `redirects.json`
- Edit `redirects.json` in GitHub to add/remove links

## How it works
When you open `/go/<slug>`, `index.html` loads `redirects.json`, finds the slug, and performs `location.replace()` to the long URL.

## Quick Start
1. Create a new public repo, e.g., `short`
2. Upload these files to the repo root
3. In Settings → Pages: set **Deploy from a branch** and choose `main / root`
4. Visit: `https://<username>.github.io/go/test` (change username and slug)

## Add or edit links
- Open `redirects.json` in GitHub → Edit → add a new `"slug": "https://long.url"` pair
- Commit changes; the redirect will work immediately after Pages deploy

## Optional: Custom domain
- In Pages settings, set your custom domain (e.g., `s.yourdomain.com`), then create a CNAME DNS record to `username.github.io`