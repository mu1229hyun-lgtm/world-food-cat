# 🌍 World Food Cat War 🧀🐱

One-tap arcade game where every run adds points to your country.
Pick your nation, dodge the kitchen, grab buffs, fill the gauge and go MEGA.

**Play:** https://mu1229hyun-lgtm.github.io/world-food-cat/

## Features

- One-tap jump / double jump, 8 languages (ko · en · ja · zh · es · fr · de · pt)
- Country hero transformations and world events every 10 seconds
- World board (country totals), Top 10 players, community comments
- 📢 Share with Friends button (native share sheet on mobile, clipboard + toast fallback)
- Static build: no server needed

## Data backend

`index.html` talks to a tiny JSON API (`api/leaderboard`, `api/score`, `api/nickname`,
`api/comments`). On GitHub Pages there is no server, so the game automatically falls
back to a **localStorage** backend with the same response shapes (per-browser
leaderboard, country totals and comments).

To plug in a cloud DB later (for example Supabase), serve the same JSON contract
and point the page at it with `window.WFC_API_BASE = 'https://your-endpoint'`
before the main script runs. See the "Backend adapter" section in `index.html`.

## Files

- `index.html` — the whole game (HTML + CSS + JS)
- `cheese_cat_master_v2.png` — title / social preview image
