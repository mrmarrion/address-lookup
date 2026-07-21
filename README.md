# Small web apps

Single-file, no-build web apps served with GitHub Pages.

| App | File | Pages URL (once Pages is enabled) |
|---|---|---|
| FC Address Lookup | `index.html` | https://mrmarrion.github.io/address-lookup/ |
| Nats Farm System | `natsfarm.html` | https://mrmarrion.github.io/address-lookup/natsfarm.html |

## Nats Farm System

A live dashboard of every Washington Nationals affiliate — hitters and pitchers from the majors down through the complex/DSL leagues. Data comes straight from MLB's public Stats API (`statsapi.mlb.com`, the same feed mlb.com uses), fetched in the browser; there is no backend and nothing to deploy beyond the HTML file.

Features:

- **Org board** sortable by any column, with skills columns (K%, BB%, ISO, BABIP, K-BB%) and small-sample rows faded
- **Splits**: full season, rolling last 30 days, or any single month
- **Tap a player** for their line at every level this season (promotions show up here), a month-by-month trend, and their current level highlighted
- **Depth by position** view stacking the org ladder at each spot
- Age-vs-level flags (young/old for the level), current-level badges
- Auto-refreshes when you return to a stale tab; data is never served from cache

### Hosting note

The page must be served from a normal web host (GitHub Pages works, as does opening the file locally). Sandboxed viewers such as claude.ai artifacts block requests to MLB's API, so the page cannot load or refresh data there.

To enable GitHub Pages: repo **Settings → Pages → Deploy from a branch → `main` / (root)**.
