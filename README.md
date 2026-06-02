# baavconsulting.com — apex redirect

Serves apex `baavconsulting.com` via GitHub Pages (free SSL) and issues a
path-preserving 301 to `https://www.baavconsulting.com`. www is on Cloudflare
Pages. index.html handles root; 404.html handles every deep link.

**Manual step (PAT can't enable Pages):** Settings → Pages → Deploy from a
branch → `main` / `/ (root)` → Save. Custom domain auto-fills from CNAME;
tick Enforce HTTPS once the cert provisions.
