# Warframe Weekly Riven Market (PC)

A single-file, zero-dependency web viewer for Digital Extremes' official weekly Riven trade data (`https://www-static.warframe.com/repos/weeklyRivensPC.json`), ready to host on **GitHub Pages**.

## Features
- Live fetch from `weeklyRivensPC.json` (with automatic CORS proxy fallback for browser hosting)
- Instant search by weapon name or Riven category (Rifle, Melee, Shotgun, Pistol, Kitgun, Zaw, Archgun)
- Filter by **Unrolled** vs **Rerolled** state
- Sort by **Popularity**, **Average Price**, **Median Price**, **Max Price**, or **Weapon Name**
- Summary cards showing matching count, highest average price, most traded Riven, and filtered median price

## How to Host on GitHub Pages
1. Create a new repository on GitHub (or upload `index.html` to an existing repo).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select your branch (e.g., `main`) and `/ (root)`, then click **Save**.
4. Your live Riven viewer will be published at `https://<your-username>.github.io/<repo-name>/`.
