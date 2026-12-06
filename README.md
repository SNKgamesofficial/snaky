# Snakyxy portfolio

Static site, no build step. Everything you need is in this folder:

- `index.html` – the whole site (HTML, CSS and JS)
- `favicon.png` – browser tab icon
- `images/` – your profile picture and the Merge & Defend screenshots

## Publish on GitHub Pages
1. Create a repo (for a clean address name it `YOUR-USERNAME.github.io`).
2. Upload everything from this folder to the repo root (keep the `images` folder).
3. Repo > Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/`.

## Edit
Open `index.html`. The block marked `EDIT ME` at the top has:
- `LINKS` – Roblox, Discord, community, X
- `BUILDS` – one block per game. Put screenshots in `images/` and list them, e.g. `imgs:['images/castle.jpg','images/shop.jpg']`
- `RATING`, `PACKAGES` (prices), `AUTO_OPEN`
