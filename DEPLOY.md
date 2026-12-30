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

## Keeping the site light for 3G phones
- Fonts are served from fonts/ (no Google Fonts requests). lexend.woff2 is Lexend's Latin set, weights 400 to 800 only.
- Each lesson's reading and quiz are in lessons/<id>.json and load only when that lesson opens. index.html keeps a short entry per lesson in `const LES` (video, textbook line, rf, nq = number of questions).
- YouTube loads only when the student taps the video; until then the page shows the video's thumbnail.
- fonts/noto-ethiopic.woff2 is Noto Sans Ethiopic cut down to the letters Amharic uses (weights 400 to 700, 25 KB). The browser fetches it only when Amharic text is on the page. noto-ethiopic-menu.woff2 holds just the four letters of the language button.

## Logo
- img/s-icon.webp (1x) and img/s-icon@2x.webp: the blue S cut out of "Scietex Logo.png" with a transparent background, used in the header and footer (about 2 to 5 KB).
- img/icon-32.png and favicon.ico are the browser tab icons; img/apple-touch-icon.png (on the logo's navy) is used when the site is added to a phone's home screen.
