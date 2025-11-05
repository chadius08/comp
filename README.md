# AxisLocal — Ad Transparency Finder (No External APIs, USA-only, Insights)

This build uses **Playwright headless Chromium** against public transparency UIs (no third‑party APIs). It includes:
- Google Ads Transparency Center (region=US)
- Meta Ad Library UI (country=US)
- TikTok Ads Library UI (region=US)
- X returns [] for now (no public library)
- AxisLocal dark skin + **Insights** summary

## Quick Start (local)
```bash
npm install
npm run dev
# open http://localhost:3000
```

## Render setup
- Runtime: **Node**
- Build Command:
```bash
npm install && npx playwright install --with-deps chromium
```
- Start Command:
```bash
node ad-transparency-api/server.js
```
- Root Directory: *(leave blank)*

## Wix embed
Use an iframe on your Wix page:
```html
<iframe src="https://YOUR-RENDER-URL/" style="width:100%;height:1000px;border:0" loading="lazy"></iframe>
```
