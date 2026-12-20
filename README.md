# Space Parasites: Earth Defense — Website

Static **3D** site for GitHub Pages. No build step, no trackers.

## 3D homepage
- Three.js scene (vendored at `assets/js/three.min.js`, MIT — no CDN dependency): rotating Earth with atmosphere + defense rings, 6 game ships orbiting, spiky viruses, 3 layers of particle stars, nebula glows and floating shards.
- Mouse/touch parallax, scroll-driven camera (Earth sweeps across as you scroll), scroll-reveal panels, 3D tilt ship cards with cursor glow.
- Performance/mobile: capped pixel ratio, fewer particles on small screens, pauses when tab hidden; `prefers-reduced-motion` renders one static frame; WebGL failure falls back to a gradient background. Content stays fully readable without WebGL.

## Developer info (filled 2026-12-20)
- Developer: TRAN VAN KHOA · Contact: support@tokucolle.com · Website: https://www.tokucolle.com/
- Privacy effective date: 20/12/2026
- `[PUBLISHER ID]` in `app-ads.txt` (Unity LevelPlay publisher ID) — the seller line is commented out until then, so the file is safe to publish as-is; uncomment it only with the real ID
- Google Play button link in `index.html` when the store listing is live

## Push to GitHub
1. Create a new repository, e.g. `space-parasites` (public).
2. In this folder:
   ```bash
   git init
   git add .
   git commit -m "Space Parasites website"
   git branch -M main
   git remote add origin https://github.com/Khoameow/space-parasites.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → main / (root)** → Save.
4. Site goes live at `https://khoameow.github.io/space-parasites/`
   - Privacy policy URL for Play Console: `https://khoameow.github.io/space-parasites/privacy.html`
   - app-ads.txt: `https://khoameow.github.io/space-parasites/app-ads.txt`
     (note: ad networks usually require app-ads.txt on the developer website root domain listed in the store; a custom domain is recommended for production)

## Custom domain (optional)
Settings → Pages → Custom domain, add e.g. `spaceparasites.tokucolle.com`, then create the DNS CNAME record GitHub shows. GitHub will create a `CNAME` file in the repo.
