# Anvy Brand Hub 🐾

Personal brand website for Anvy — home of **Cats in This Economy**, **Catizens of India**, and the future Kondapur boarding space. Built with plain HTML/CSS/JS (no build step needed).

## Structure
- `index.html` — the entire website (styles and scripts included)
- `images/` — put photos here (e.g. `toothless.jpg`, `duchess.jpg`)

## Deploy (one-time setup)
1. Upload this folder's contents to a GitHub repository
2. Go to [netlify.com](https://netlify.com) → **Add new site** → **Import an existing project** → **GitHub**
3. Pick this repo. Build settings: leave everything blank/default (no build command, publish directory = root)
4. Deploy — your site is live on a `*.netlify.app` URL
5. Custom domain: Netlify → **Domain settings** → **Add custom domain** → follow the DNS instructions from your registrar

## Editing with Claude Code
1. Install Claude Code: https://claude.com/claude-code
2. Clone this repo to your laptop: `git clone <your-repo-url>`
3. Open a terminal in the folder and run `claude`
4. Ask for any change in plain English. Claude edits, commits, and pushes — Netlify redeploys automatically in ~60 seconds.

## Connecting live Instagram feeds
The bottom of `index.html` has a `loadFeed()` function ready for the Instagram Graph API. Once you have long-lived access tokens for each account, uncomment the two `loadFeed(...)` lines and paste the tokens in. Until then the feed grids show styled placeholder tiles.
