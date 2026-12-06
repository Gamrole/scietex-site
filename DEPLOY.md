# Putting Scietex Academy on scietex.com

The site is static files (index.html, 404.html, robots.txt, CNAME). Any static host works.
robots.txt currently asks search engines not to index the site while it is a prototype.

## Option A: GitHub Pages (recommended, Claude can push updates)
1. Create a repository (for example scietex-site) and push these files to the main branch.
2. Settings > Pages: source "Deploy from a branch", branch main, folder /. Custom domain: scietex.com. Tick "Enforce HTTPS" once offered.
3. At your DNS provider, add:
   - A records for scietex.com (host "@"): 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - AAAA (optional): 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
   - CNAME for www: <your-github-username>.github.io
4. Optional: verify the domain under GitHub account Settings > Pages (adds one TXT record).
Free Pages needs a public repository on a free GitHub plan.

## Option B: Cloudflare Pages or Netlify (drag and drop, no GitHub)
Upload this folder, then add scietex.com as a custom domain and follow the records the host shows.

## Do not touch
Leave your MX, SPF/DKIM TXT and any other email records as they are, so email at scietex.com keeps working.
Only change the "@" A/AAAA/CNAME records and "www". Note the old values first so you can roll back.
