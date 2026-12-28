<div align="center">

# 🖨️ 3DP Tycoon

**Build your 3D printing empire from a single bedroom printer.**

![3DP Tycoon key art](assets/hero.png)

An idle incremental business simulator where you grow a home-based 3D printing operation into a full manufacturing empire.

![Version](https://img.shields.io/badge/version-1.14.0-00D4C8)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/-Node.js-339933?logo=node.js&logoColor=white)

<!-- tbj:badges:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
[![License](https://img.shields.io/badge/license-AGPLv3%20%2F%20Commercial-00E5FF)](LICENSE)
[![thebooleanjulian.dev](https://img.shields.io/badge/by-thebooleanjulian.dev-05060D)](https://thebooleanjulian.dev)
<!-- tbj:badges:end -->

### 🎮 [**Play it now → 3dp-tycoon.thebooleanjulian.dev**](https://3dp-tycoon.thebooleanjulian.dev/)

📄 [**Game Design Document**](docs/3DP-Tycoon-Game-Design-Document.pdf) — design pillars, every system, architecture, and roadmap in one PDF

⚠️ Saves are local to your browser by default — optional ☁ Cloud Save is available if the deployment has it configured. See the Save System section below.

</div>

---

## What it does

3DP Tycoon is a browser-based idle incremental game where you start with a single free printer in a cramped bedroom and scale up to a full manufacturing empire. You manage filament stock, research upgrades, automate printing and selling, hire staff, post marketing content, and eventually prestige for permanent multipliers. It's a plain HTML/CSS/JS game (classic `<script>`/`<link>` tags, no bundler) served via a minimal Node.js static server — no build step, no database, no npm install, just open and play. It even runs by double-clicking `index.html` directly (`file://`), no server required.

## 🎮 How to Play

1. **Start printing** — Select a product and hit ▶ PRINT on your Bender 3
2. **Sell your first prints** — LIQUIDATE a stack instantly to a wholesaler for cash, below market rate — this works from the very start, before any upgrades, and is your only income source until you can afford CraftBazaar Shop. Research it and customers start buying your inventory automatically at full price, based on demand and publicity
3. **Buy filament** — Stock up on different materials *and colours* — a printer loaded with red filament only draws from your red stock, not any colour of that material
4. **Upgrade** — Research speed, efficiency, quality, and business upgrades
5. **Automate** — Unlock auto-print, auto-liquidate overflow, and filament resupply — all reachable early and cheaply
6. **Expand** — Buy printers with different speed/quality/cost tradeoffs and unlock premium products
7. **Make room** — You start with space for 1 printer; research cheap shelving upgrades to grow to 8, then rent office/industrial space beyond that
8. **Finish** — Research the Post-Processing Kit to sand, smooth & paint prints for full value in the Studio tab
9. **Market** — Post timelapse clips or attend exhibitions for followers, value boosts, and a shot at going viral
10. **Staff up** — Hire workers (wages) or buy robot arms (one-time cost) to automate finishing and marketing
11. **Take custom orders** — Research 3D Modelling Service to receive custom commission requests, and upsell CAD design alongside the print itself
12. **Scale Up** — Prestige for a permanent earnings multiplier and 💠 Prestigium, a meta-currency that survives every reset and unlocks its own permanent tech tree

## Features

- **10 distinct printers** spanning free starter clones to $120k metal SLS machines, each with unique speed, quality, cost, and fail-rate tradeoffs
- **100 products** — 20 base categories (cheap novelties to aerospace components), each with 4 variant tiers (Mini, Glow-in-the-Dark, Deluxe, Custom Engraved), so almost no two products share the same stats
- **8 filament/resin materials and 11 colours, tracked discretely** — every material+colour combo is its own physical stock (shown as a simplified spool graphic that drains as you print), and every printed batch keeps its own material/colour/printer pricing instead of being blended into one shop-wide average
- **Passive, demand-driven sales** — once you've researched CraftBazaar Shop, customers discover and buy your listings automatically over time, scaled by your storefront reach and publicity. LIQUIDATE cashes a stack out instantly to a wholesaler below market rate whenever you need cash — including right at the start, before any upgrades, so there's always a way to turn prints into money
- **Workshop space system** — start with 1 printer slot, expand via shelving upgrades then rent offices, warehouses, and mega factories with ongoing rent costs
- **Finishing Studio** — post-processing (sanding, smoothing, painting) unlocked by research for full product value
- **Marketing system** — post timelapse clips or attend randomly triggered exhibitions (Maker Faire → International Expo) to gain followers, value boosts, and viral chances
- **Custom commissions** — customers periodically request a specific custom item; upsell your 3D Modelling Service alongside the print for extra revenue
- **More random events** — supplier discounts, equipment malfunctions, press features, rave reviews, and shipping delays swing your business beyond bulk orders/exhibitions/commissions
- **Workforce** — hire human workers (wages) or buy robot arms (one-time cost) to automate finishing and marketing
- **Full automation, reachable early** — auto-print, auto-liquidate overflow, and filament resupply are all cheap, tier-1 unlocks so the operation can go hands-off well before the late game
- **Achievements** — unlock tracking across prints, earnings, followers, and more
- **Prestige** — reset for a permanent earnings multiplier and replay with a head start, with a live progress bar toward the next Scale Up
- **💠 Prestigium meta-currency** — earned on every Scale Up (more for waiting longer past the requirement) and spent on its own 10-node permanent tech tree that survives every future reset
- **Save export/import** — clipboard-based base64 save codes alongside `localStorage` auto-save
- **☁ Cloud Save** (optional) — link a save to a short code and pick it up on any other browser/device, auto-syncing from then on; needs a Postgres-linked deployment, degrades gracefully to local-only saves otherwise
- **💾 SAVES** — save/export/import, a light/dark theme toggle, a UI scale slider, an in-game changelog, and a GitHub link, all persisted locally
- **📖 In-game guide** — a condensed how-to-play reference covering every system, opened straight from the HUD
- **Buffs & debuffs bar** — every active timed effect (viral/publicity boosts, random-event swings) shown live under the HUD with a countdown, instead of only appearing as a toast
- **Node-based tech tree** — Upgrades are laid out as connected nodes that branch rightward by prerequisite, across 34 research nodes in 5 trees
- **Always-visible printer sidebar** — every printer's current job and print progress, visible no matter which tab you're on
- **Scrolling customer feed** — a cosmetic marquee of customer comments/reviews under Marketing

## 📸 Screenshots

![Main menu](docs/screenshots/menu.jpg)

![Printers tab](docs/screenshots/printers.jpg)

![The Printers tab — a multi-printer workshop mid-print, each loaded with a different material and colour](assets/hero2.png)

![The Studio tab — Finishing Studio stations, Raw Inventory, Workforce, and Marketing all in one view](assets/hero3.png)

---

## 🖨️ Printers

Every printer trades off **speed**, **quality** (product value multiplier) and **cost** differently — there's no single best machine. Quality is priced per batch: whatever printer, material, and colour actually produced an item determines its sale price, so different printers in your fleet genuinely produce different-value stock rather than being blended into one average. Each printer also has its own filament efficiency and fail-rate modifier.

| Printer | Cost | Speed | Quality | Notes |
|---|---|---|---|---|
| Bender 3 Clone | Free | 1× | Baseline | Reliable starter |
| PrintPal Mini (Resin) | $150 | 1.3× | Low | Cheap but wasteful & finicky |
| Mambo Lab A1 | $800 | 2.5× | Above baseline | Solid all-rounder |
| Proton Mono M5S (Resin) | $2,200 | 3.5× | High | +60% miniature value |
| Mambo X1 Carbon | $3,500 | 5× | High | Fast, reliable, industry standard |
| Boron 2.4 350 | $9,500 | 9× | Below baseline | Extreme speed, DIY reliability issues |
| Gantry X9 Farm Unit | $18,000 | 14× | Below baseline | Built for volume, not finish |
| Helix CNC Precision Mill | $30,000 | 2× | Very high | Slow subtractive precision |
| Industrial FDM | $55,000 | 18× | High | Commercial-grade bulk production |
| Titan SLS Metal Printer | $120,000 | 4× | Highest | Best-in-class, slow & pricey |

## 📦 Products

100 products in total: 20 base categories from cheap novelties to aerospace-grade components — keychains, bottle openers, phone stands, coasters, cable organizers, desk organizers, miniatures, phone cases, jewelry boxes, planters, lamp shades, cosplay props, drone frames, RC car parts, architectural models, industrial parts, tooling jigs, prosthetic parts, automotive parts, and aerospace components.

Every base category also has 4 unlockable variant tiers (unlocked after the base itself), each with meaningfully different value/filament/print-time/unlock-cost — not just a flat multiplier:

| Variant | Value | Filament | Print time | Unlock cost | Flavor |
|---|---|---|---|---|---|
| Mini | 0.55× | 0.5× | 0.5× | 0.5× | Smaller, faster, cheaper — a quick early unlock |
| Glow-in-the-Dark | 1.35× | 1.15× | 1.15× | 1.4× + $150 | Novelty upsell |
| Deluxe | 1.9× | 1.6× | 1.5× | 2× + $400 | Premium finish, higher price |
| Custom Engraved | 1.6× | 1.1× | 1.3× | 2.5× + $600 | Personalised — biggest margins |

Across all 100 products, no two share the same combination of value, filament cost, print time, and unlock cost.

## 🧵 Materials & Colours

Each printer is loaded with its own **material** and **colour** — swap them any time from the printer card. Filament (FDM) printers and resin printers each pick from their own set of materials:

| Material | Class | Cost | Quality | Reliability |
|---|---|---|---|---|
| PLA | Filament | Baseline | Baseline | Baseline |
| PETG | Filament | +30% | +8% | Tougher, fewer fails |
| ABS | Filament | +15% | +3% | Warps more, fails more |
| TPU (Flexible) | Filament | +80% | +12% | Trickier to print |
| Nylon | Filament | +120% | +20% | Absorbs moisture, fails more |
| Carbon Fiber Composite | Filament | +200% | +35% | Slightly fussier |
| Standard Resin | Resin | +150% | +15% | Baseline |
| Tough Resin | Resin | +250% | +30% | More reliable |

Colour is purely cosmetic (Black, White, Brown, Red, Orange, Yellow, Green, Blue, Purple, Pink, Cyan) but still nudges sale value a little. Filament stock is tracked **per material and per colour** — a printer loaded with red PETG draws down your red PETG spool specifically, not just "PETG" in general, so buy the colours you actually intend to print. One exception: **Carbon Fiber Composite is only produced in black**, matching how it's actually sold — the colour picker on both the printer card and the filament shop locks to black for that material.

---

## 🏠 Workshop Space

You start in a cramped bedroom with room for just **1 printer**. A cheap, early Workshop Space upgrade line (its own tree in Upgrades) grows that:

| Upgrade | Cost | Capacity after |
|---|---|---|
| *(starting room)* | — | 1 |
| Wall-Mounted Shelving | $250 | 3 |
| Overhead Rack System | $900 | 5 |
| Mezzanine Storage | $3,000 | 8 |

Once you've maxed out the room at 8, rent external space to keep growing:

| Space | Furnishing (one-time) | Rent | Capacity |
|---|---|---|---|
| Small Office Unit | $15,000 | $0.06/sec | +10 |
| Industrial Warehouse | $80,000 | $0.28/sec | +30 |
| Mega Factory Complex | $400,000 | $1.20/sec | +100 |

Rent is deducted automatically like staff wages — fall behind and the space's capacity bonus pauses (existing printers keep working) until you catch up.

## 🎪 Exhibitions

Once you've researched Social Media Presence, random exhibition invitations pop up — Local Maker Faire, Comic Con Artist Alley, Regional Trade Show, or International Expo. Pay the booth cost to gain followers and a temporary value boost, or skip it for free.

---

## 🎨 Finishing Studio (Post-Processing)

Unlocked by the **Post-Processing Kit** upgrade. Raw prints sit in a Raw Inventory until they're run through a station:

| Stage | Icon |
|---|---|
| Sanding | 🧹 |
| Smoothing | 🪄 |
| Painting | 🖌️ |

- Fully finished items sell for full value; skipping the studio and selling raw pays only 65%.
- Build up to 4 stations (cost scales per station).
- Automate the whole pipeline by hiring a **Finishing Technician** or buying a **Finishing Robot Arm**.

## 🦾 Workforce (Workers & Robot Arms)

Automate the Studio and Marketing tabs without touching upgrades:

| Role | Worker (wage/sec) | Robot Arm (one-time) |
|---|---|---|
| Finishing Technician / Finishing Robot Arm | $0.15/sec | $4,000 |
| Social Media Manager / Autoposter Bot | $0.12/sec | $3,000 |

Workers get paid automatically from your balance each tick — if you run out of cash they pause until you can afford it. Robot arms cost more upfront but never need paying.

## 📲 Marketing (Timelapses & Followers)

Completed prints have a chance to capture a timelapse clip. Post clips from the Studio tab to gain followers and a temporary sell-value boost — with a chance to go viral for a much bigger payout. Followers also grant a small permanent value bonus (capped at +50%).

## 🖥️ Custom Commissions & 3D Modelling Upsell

Research the **3D Modelling Service** upgrade (Business tree) to start receiving custom commission requests — a customer asks for a specific product/material/colour combination and offers to pay for the print. Accept print-only for the base reward, or accept **with the modelling upsell** for an extra fee on top, representing the CAD design work behind a one-off custom part.

## 🎲 More Random Events

Beyond bulk orders, exhibitions, and commissions, your shop is also subject to periodic random swings: supplier bulk discounts (cheaper filament for a while), equipment malfunctions (temporary fail-rate spike), local press features (follower boost), customer rave reviews (temporary demand boost), and shipping delays (temporary demand slowdown).

---

## 🔑 Keyboard Shortcuts

| Key | Action |
|---|---|
| `` ` `` | Open debug console |
| `1–6` | Switch tabs (Printers, Products, Upgrades, Automation, Studio, Stats) |
| `Ctrl+S` | Save game |

## 🐛 Debug Codes

Open the debug console with `` ` `` and enter:

| Code | Effect |
|---|---|
| `HELP` | List all codes |
| `FILLAMENT` | +10kg of every material/colour combo |
| `MONEYBAGS` | +$10,000 |
| `FATSTACK` | +$1,000,000 |
| `SPEEDRUN` | 5× speed for 60s |
| `UNLOCKALL` | Unlock all products |
| `RESEARCHALL` | Apply all upgrades |
| `AUTOALL` | Install all automation |
| `GODMODE` | Everything |
| `PRINTFARM` | Spawn printer farm |
| `PHASE5` | Jump to Empire phase |
| `PRESTIGE1` | Apply first prestige |
| `GOVIRAL` | +5 timelapse clips, +500 followers |
| `EXPAND` | Unlock all workshop space & rentals |
| `EXPO` | Force an exhibition invitation |

---

## Tech Stack

| Layer | Choice |
|---|---|
| Frontend | Plain HTML + CSS + JavaScript — classic `<script src>`/`<link>` tags, no bundler, no framework |
| Server (production) | Cloudflare Worker (`worker/`): the game as static assets + the `/api/save/*` and `/api/admin/*` routes, hourly Cron Trigger for backups |
| Server (local) | Node.js (`server.js`: static file server + the same JSON API) |
| Cloud save DB (optional) | PostgreSQL — in production the `tycoon_3dp` schema of the shared Supabase project via Hyperdrive; only used if a connection is configured |

## Quick Start

```bash
git clone https://github.com/TheBooleanJulian/3dp-tycoon
cd 3dp-tycoon
node server.js
```

Then open `http://localhost:3000` (or whichever port `server.js` binds) in your browser. Alternatively, just double-click `index.html` to open it directly in a browser (`file://`) — no server needed.

## Project Structure

```
3dp-tycoon/
|-- index.html       # Markup only — links game.js and styles.css
|-- game.js          # Entire game — UI rendering, logic, state
|-- styles.css       # All styling
|-- shell/           # Main menu, settings, news and pause: copied from thebooleanjulian-games, never edited here
|-- news.json        # News shown in the menu; add an entry with every release
|-- server.js        # Static file server for local runs (also serves assets/*)
|-- worker/          # Production: Cloudflare Worker (cloud save API + daily backups) and its tests
|-- wrangler.jsonc   # Worker config; .assetsignore keeps everything but the game unserved
|-- assets/
|   |-- hero.png     # Key art — README cover image & boot loading-screen backdrop
|   |-- hero2.png    # Screenshot — Printers tab
|   `-- hero3.png    # Screenshot — Studio tab
|-- package.json
|-- .gitignore       # Ignores node_modules/ and local-only Claude Code settings
|-- docs/
|   `-- 3DP-Tycoon-Game-Design-Document.pdf   # Full game design doc — pillars, systems, architecture, roadmap
|-- LICENSE                                   # AGPLv3 full text
|-- NOTICE                                    # Copyright + license summary
|-- COMMERCIAL-LICENSE.md                     # Commercial licensing terms & how to request one
|-- COMMERCIAL-LICENSE-AGREEMENT-TEMPLATE.md  # Fill-in-the-blanks agreement sent to licensees
`-- TRADEMARKS.md                             # Project name/branding is not covered by either license
```

## 🚀 Deployment

### Live site
Hosted and playable at **[3dp-tycoon.thebooleanjulian.dev](https://3dp-tycoon.thebooleanjulian.dev/)** — no install needed.

### GitHub Pages
Push to GitHub and enable Pages for the `main` branch.

### Cloudflare Workers (production)
1. `npx wrangler deploy` (builds `worker/`, uploads the game files; `.assetsignore` keeps the server code, docs and licences unserved).
2. **☁ Cloud Save:** the schema lives in `thebooleanjulian-db` (`tycoon_3dp`). After `apply.mjs` and `provision.mjs … tycoon_3dp`, put the printed Hyperdrive id in the `hyperdrive` block of `wrangler.jsonc` and redeploy. Without it, the game runs and the ☁ buttons report that cloud save isn't configured, exactly as before.
3. **Optional — dev rollback tooling:** `npx wrangler secret put ADMIN_TOKEN`. The hourly Cron Trigger takes the daily backup (once per UTC day).
4. Tests: `cd worker && npm install && node --test`.

`server.js` still runs everything locally (`node server.js`), with Postgres optional as before (`POSTGRES_CONNECTION_STRING` / `DATABASE_URL`).

---

## 💾 Save System

- **Auto-saves** every 60 seconds
- **Auto-saves** on tab close / page hide
- Manual save with `Ctrl+S`, or **💾 SAVE** in the 💾 SAVES (HUD)
- Save data is stored in the browser's `localStorage` first, always — that part never needs a server
- ⚠️ **No cross-device/cross-browser sync by default.** A different browser, a different device, a private/incognito window, or clearing site data will not see an existing local save. Deploying new versions of the game is safe (it doesn't touch anyone's `localStorage`), but switching domains/ports, or the player clearing their browser data, will orphan it.
- Use **⬆ EXPORT** (💾 SAVES, or the `EXPORT` debug code) to copy a portable base64 save code to your clipboard, and **⬇ IMPORT** (💾 SAVES, splash-screen button, or `IMPORT` debug code) to restore it — a manual, one-off way to back up a save or move it to another browser/device
- **☁ Cloud Save** (optional, requires a Postgres-linked deployment — see Deployment above): **CREATE CLOUD SAVE** (💾 SAVES) uploads your current save and gives you back a short code (10 characters, e.g. `7WGD-DDWD-2U`-style but unhyphenated). Enter that code with **🔗 LOAD FROM CODE** (Settings, or **☁ Load Cloud Save** on the splash screen) on any other browser/device to pick it up — from then on, every save/autosave on that browser also pushes to the cloud automatically. **⚠️ Treat a cloud save code like a password** — anyone who has it can load *or overwrite* that save; there's no account/login layer behind it, by design (see the trade-offs below).
  - **Why a code instead of accounts:** no signup/login friction, no password to forget, and it keeps the project dependency-free of any third-party auth provider. The trade-off is that a leaked code is a full read/write credential with no recovery mechanism.
  - Cloud saves are stored as a single `cloud_saves` table (`code TEXT PRIMARY KEY`, `data JSONB`, `updated_at TIMESTAMPTZ`) — last write wins, same as local autosave.
  - The API (`/api/save/new` to create, `GET /api/save/:code` to fetch, `PUT /api/save/:code` to overwrite) is rate-limited per IP and caps upload size at 1MB.
- **Daily backups + dev rollback** (server-side, invisible to players): every cloud save is snapshotted once per UTC calendar day into a `cloud_save_backups` table, keyed by `(code, backup_date)`. The check runs hourly (a Cron Trigger on Workers; an in-process timer under `server.js`) but only actually snapshots once a day, and self-heals across restarts — if the server was down at its usual time, it just catches up on the next hourly tick. Backups older than `BACKUP_RETENTION_DAYS` (default 30) are pruned automatically.
  - Enable it by setting an **`ADMIN_TOKEN`** env var on the server — every `/api/admin/*` route 404s entirely if it's unset, so there's no accidental exposure on a deployment where you never configured one.
  - Authenticate with `Authorization: Bearer <ADMIN_TOKEN>`. Routes:
    | Route | Effect |
    |---|---|
    | `POST /api/admin/backup-now` | Force an immediate snapshot (in addition to the daily one) |
    | `GET /api/admin/backups` | List every backup date on file, with a row count each |
    | `GET /api/admin/backups/:date` | List every save code backed up on that date |
    | `GET /api/admin/backups/:date/:code` | Inspect one save's backed-up data before restoring it |
    | `POST /api/admin/restore/:code` | Roll **one** save back to a specific date — body `{"date":"YYYY-MM-DD"}` |
    | `POST /api/admin/restore-all` | Roll **every** save back to a specific date, replacing the live table wholesale — body `{"date":"YYYY-MM-DD","confirm":"ROLLBACK"}` (the confirm string is required, precisely so this can't fire by accident) |
  - Example: `curl -X POST https://your-deployment/api/admin/restore/ABCDEFGHJK -H "Authorization: Bearer $ADMIN_TOKEN" -H "Content-Type: application/json" -d '{"date":"2026-07-28"}'`

---

## 📋 Changelog

Versioning follows `MAJOR.MINOR.PATCH`: **major** bumps for breaking/structural changes (save format, core loop rework), **minor** bumps for new features (printers, products, systems), **patch** bumps for balance tweaks and bug fixes.

### Unreleased — hosting
- Moved from Zeabur to Cloudflare Workers (`worker/`): same game files, same cloud-save and admin API, backups on a Cron Trigger; cloud saves move to the shared Supabase project (`tycoon_3dp` schema). The server code and docs are no longer publicly downloadable from the site.
- No player-facing changes

### v1.14.0
- Main menu, pause and news from the shell shared by every TheBooleanJulian game; changelog, theme and UI scale moved there from the old Settings window, which is now **💾 SAVES**
- **☰ MENU** or Esc pauses the shop. Quitting to the menu saves it, and Continue carries on
- Says plainly whether a shop is saved in this browser only or in the cloud too, and when the last copy to the cloud failed
- Asks before a new shop, an imported code or a cloud save replaces the shop in this browser
- Fixed: a damaged save or save code could replace the current shop; RESET GAME could be undone by the save made while leaving the page

### v1.13.0
- Cloud saves are now backed up automatically once per UTC day into a `cloud_save_backups` table, with configurable retention (`BACKUP_RETENTION_DAYS`, default 30)
- Added a dev-only `/api/admin/*` rollback API (list backups, inspect a backed-up save, restore one save or the entire table to a given date) gated behind an `ADMIN_TOKEN` env var — entirely disabled if that var isn't set
- No player-facing changes

### v1.12.1
- Fixed the always-visible printer sidebar pushing the main gameplay area off-screen on narrow/mobile viewports — below ~720px wide it now stacks above the content as a compact horizontally-scrolling strip instead of sitting beside it at a fixed 230px width

### v1.12.0
- Added optional **☁ Cloud Save**: link your save to a short code (Settings menu → CREATE CLOUD SAVE) and load it on any other browser/device with LOAD FROM CODE — auto-syncs on every save/autosave from then on
- Backed by a small `/api/save/*` JSON API in `server.js` and a PostgreSQL table, only active when a DB is linked (e.g. via a Zeabur Postgres service) — falls back to local-only saves with a clear message everywhere else, including the file:// version
- Splash screen gained a **☁ Load Cloud Save** button alongside Import Save Code

### v1.11.0
- Added a progress bar toward the next Scale Up directly on the prestige card, alongside the existing required/current lifetime-earnings figures
- New meta-currency, 💠 **Prestigium**: earned every time you Scale Up (the longer you run past the requirement before cashing in, the more you earn), and never lost to a reset
- New 10-node **Prestigium tech tree** on the Upgrades tab, spent with Prestigium instead of cash — permanent starting-cash/filament bonuses, permanent value/speed multipliers, a lower Scale Up requirement, bigger future Prestigium payouts, and a capstone node — every node researched here survives every future Scale Up, unlike the regular tech tree

### v1.10.1
- Added an in-game 📖 GUIDE, opened from the top-right HUD — a condensed version of this README's Printers/Products/Materials/Workshop Space/Exhibitions/Finishing Studio/Workforce/Marketing/Commissions/Bulk Orders/Random Events/Keyboard Shortcuts sections, for players who never visit GitHub

### v1.10.0
- Multi-colour printing: Dual/Quad-Colour Nozzle Head upgrades let printers add accent colours to a print for a value bonus, drawing a smaller top-up of filament from each accent colour's own stock
- Filament Recycler upgrade recovers a percentage of filament from failed prints instead of wasting it outright (with a follow-up "High-Yield Regrind" upgrade improving the yield)
- Bulk orders reworked: accepting one no longer requires the stock to already exist — it becomes a standing goal shown under a new ACTIVE ORDERS panel (Products tab), auto-fulfilling the moment you've built enough, and expiring if you run out the clock
- Filament auto-resupply threshold and buy-batch size are now editable numbers in the Automation tab, instead of a fixed 600g/1000g — late-game products can burn through the old default in a single print
- Added a live print ETA (countdown) to every printer card and the always-visible sidebar
- Bender 3 Clone: additional units now cost $189 (your first one is still free) to close a $0-printer exploit
- 9 new tech tree nodes across Speed/Efficiency/Business/Quality, 2 new automation modules (Remote Fleet Monitoring, Demand Forecasting AI), and 2 new staff roles (Procurement Manager cuts filament cost, Floor Supervisor cuts fail rate)
- 10 new achievements, several deliberately hard to earn (full tech tree, all-robot workforce, one of every printer at max count, a 100-print flawless streak, and more)
- Followers now grow slowly on their own once Social Media Presence is researched, on top of posting timelapses
- Added 6 new random events (including new speed buffs/debuffs), and reworked exhibitions so the follower payoff scales with your progress instead of being capped by a fixed max — plus 4 new exhibition types
- Added a short first-time tutorial walkthrough shown once, on a brand-new game
- Splash screen buttons renamed to "START NEW CAREER" and "Continue as &lt;your shop name&gt;"; starting a new career over an existing save now warns before it can be overwritten

### v1.9.0
- Upgrades tab rebuilt as a node-based tech tree: each category is now a horizontally-scrolling lane of nodes connected by prerequisite lines that branch rightward, instead of a flat card grid
- Added 14 new upgrade nodes (34 total, up from 20) across all five trees, each branching off an existing node
- Filament Stock section moved above Buy Printers, and now shows a simplified coloured "spool" graphic (overall + per material) that visibly drains as stock depletes and refills when you buy more
- Added Pink and Cyan filament colours; Carbon Fiber Composite is now black-only (`allowedColors`), since that's how the real material is actually sold — printers and the filament shop both enforce it, and old saves are migrated to a valid colour automatically
- Added an always-visible sidebar (every tab) showing each printer's live print status and progress
- Floating value text now appears for every purchase too (red `-$`), not just sales (green `+$`), including passive/automatic sales
- Added a scrolling customer comments/reviews feed under the Marketing section (cosmetic flavour)
- Settings menu now includes an in-game changelog, a GitHub repo link, and a "Built by" credit
- Added a fixed "3DP TYCOON" game title next to your shop's own name in the HUD

### v1.8.0
- Added a live buffs/debuffs bar under the HUD showing every active timed effect (publicity/viral boost, and the three random-event multipliers) with an icon, description, and countdown, instead of only surfacing them as a one-off toast
- Removed the "+ FILAMENT" HUD quick-buy button — filament is bought from the per-material grid in the Printers tab, which already supports choosing a colour
- Moved SAVE, EXPORT, and IMPORT (and Reset Game) out of the HUD into a new 💾 SAVES
- Added a light/dark theme toggle and a UI scale slider (80–150%) to the new Settings menu, both persisted in `localStorage` independent of your save

### v1.7.1
- Lowered CraftBazaar Shop's cost ($150 → $75) so it's reachable with roughly 20 LIQUIDATE sales on top of starting cash, rather than requiring an extended liquidation grind first
- Fixed a rare boot-loading-bar crash: on its first animation frame, the timestamp `requestAnimationFrame` hands the callback could be marginally earlier than the `performance.now()` read that set the bar's start time (a real browser scheduling quirk), throwing and permanently freezing the splash screen before "START PRINTING" ever appeared

### v1.7.0
- **Fixed:** filament colour was cosmetic-only — a printer loaded with "red" could print using any colour's stock as long as the material had grams. Filament stock is now tracked per material *and* per colour; printers only draw down the specific colour they're loaded with, and you pick a colour when buying
- **Fixed:** all sold inventory of a product was lumped into a single stack priced off whichever material/colour/printer was most recently used. Inventory (and raw inventory) is now tracked as discrete stacks per product+material+colour+printer, each priced independently — a batch of red PETG off a Mambo X1 and a batch of black PLA off a Bender 3 are two separate, separately-priced stacks
- **Reworked selling:** manual instant "SELL" buttons are gone. Once you've researched CraftBazaar Shop, customers buy your inventory automatically over time, scaled by demand and publicity (followers/viral boosts) — no cash appears until a customer actually buys. A new LIQUIDATE action still lets you cash out a stack instantly to a wholesaler, at a discount, for players who need money right now
- Automation is reachable much earlier: CraftBazaar Shop, Auto Print Queue, and Filament Auto-Resupply are all substantially cheaper. `Auto-Sell System` is replaced by `Auto-Liquidate Overflow`, which automatically liquidates any variant once it exceeds 50 units so the warehouse doesn't pile up forever
- Added custom commission requests: research the new **3D Modelling Service** upgrade to receive periodic custom orders, with an option to upsell your 3D modelling/CAD service alongside the print for extra revenue
- Added more random events: supplier bulk discounts, equipment malfunctions, local press features, customer rave reviews, and shipping delays, on top of bulk orders and exhibitions
- Added lifetime cumulative print mass stats (successful vs. failed, in grams) to the Stats tab

### v1.6.1
- Added the actual license files this project's dual-license terms depend on: `LICENSE` (AGPLv3), `NOTICE`, `COMMERCIAL-LICENSE.md`, `COMMERCIAL-LICENSE-AGREEMENT-TEMPLATE.md`, and `TRADEMARKS.md`, based on [license-finder](https://github.com/TheBooleanJulian/license-finder)'s template. The README's License section now links to these local files instead of another repository

### v1.6.0
- Replaced blind `innerHTML =` rebuilds with a small DOM-morphing renderer (`morph()`): every tab's periodic re-render now patches only what actually changed instead of tearing down and recreating the whole panel. This fixes the underlying cause behind three related bugs — the first-print click sometimes not registering, dropdowns closing mid-interaction, and rapid repeated clicks (e.g. spamming SELL) occasionally being swallowed — all in one place, and covers every tab (Printers, Products, Upgrades, Automation, Studio, Stats) rather than one at a time
- Also fixes automation toggle switches not visually updating when their state changed from something other than a direct click (e.g. a debug code) — checkbox `checked` is a live property, not just an attribute, and needed the same explicit sync as `<select>`/`<input>` values

### v1.5.3
- Fixed dropdowns (job/material/colour selects on printer cards) getting yanked closed mid-interaction: the periodic structural rebuild was tearing down and recreating every `<select>`/`<input>` regardless of whether the player currently had one focused/open. Rebuilds now pause entirely while any dropdown or input is focused, and resume right after it's blurred

### v1.5.2
- Fixed choppy/stepped progress bars (Printers and Studio tabs) introduced by the previous render-throttling fix: the throttle stopped clicks from being swallowed, but rebuilding the whole progress bar element every 150ms made it visibly snap instead of animate. Progress bars now update via direct, per-frame DOM writes decoupled from the structural-rebuild throttle, so they're smooth again while clicks stay reliable

### v1.5.1
- Split `index.html` into `index.html` (markup only), `game.js`, and `styles.css` for readability — no gameplay changes. Uses classic `<script src>`/`<link>` (not ES modules), so `file://` access and the "just open `index.html`" workflow still work exactly as before
- `server.js` now serves `.css` with the correct content type

### v1.5.0
- Expanded from 20 to 100 products: every base category now has 4 unlockable variant tiers (Mini, Glow-in-the-Dark, Deluxe, Custom Engraved) with distinct value/filament/time/unlock-cost combinations — no two of the 100 products share identical stats
- Product catalogue reorganized into per-category groups (base + its variants) instead of one flat grid, since it's now 5x larger; a category's variants stay hidden until its base product is unlocked

### v1.4.1
- Export/Import save codes are now actually reachable in the UI (⬆ EXPORT / ⬇ IMPORT buttons in the HUD, plus an Import option on the splash screen) — previously the functions existed but weren't wired to anything
- Made the local-only, no-cloud-sync nature of saves explicit to players: a splash-screen notice, a tooltip on the SAVE button, and this README's Save System section all now call it out directly

### v1.4.0
- Filament materials: 6 FDM materials + 2 resins, each with its own cost/quality/reliability tradeoffs, loaded independently per printer
- Colours: 9 cosmetic colour options per printer, each with a small fleet-averaged value bonus
- Filament shop reworked into a per-material grid (stock, price, and quick-buy per material); auto-resupply now tops up whichever materials your printers actually use
- Boot loading screen: a hero screenshot backdrop with an animated (cosmetic) loading bar before revealing the start form
- `server.js` now serves real static files (previously it always returned `index.html`, which silently broke any image/asset the game references)
- Fixed a rendering bug where the entire active tab was rebuilt on every animation frame (60/sec), which could occasionally swallow a real mouse click — most noticeably on a new player's very first ▶ PRINT click

### v1.3.0
- Expanded to 20 products (from 7) spanning novelties to aerospace components
- 4 new printers with real speed/quality/cost tradeoffs (PrintPal Mini, Gantry X9 Farm Unit, Helix CNC Precision Mill, Titan SLS Metal Printer); printer buy cards show star ratings, fail risk & filament efficiency
- Fleet quality system: your printer roster's average quality now affects sale prices
- Workshop Space: start with a 1-printer room, grow it to 8 via 3 cheap shelving upgrades, then rent 3 tiers of office/industrial space with one-time furnishing + ongoing rent for further capacity
- Exhibition random events: attend a booth (Maker Faire → International Expo) for followers + a temporary value boost, or skip for free
- 3 new achievements (Machine Shop, Trade Show Regular, Factory Floor) and `EXPAND`/`EXPO` debug codes

### v1.2.0
- Finishing Studio: post-print sanding/smoothing/painting pipeline with sellable raw-vs-processed pricing
- Workforce system: hire wage-earning workers or buy one-time robot arms to automate finishing & marketing
- Marketing system: timelapse capture, follower count, viral posts, and temporary/permanent value bonuses
- 3 new achievements (Finishing Touches, Influencer, Went Viral) and `GOVIRAL` debug code

### v1.1.0
- Achievements system with unlock tracking
- Save export/import via clipboard (base64)

### v1.0.0 — Initial Release
- Core idle loop: print, sell, buy filament, research, automate, expand, prestige
- 6 printers (Bender 3 Clone → Industrial FDM), 7 product tiers
- Debug console with cheat codes
- Auto-save (interval + on tab close) and manual save

---

## 🗺️ Future Roadmap

- **Sound & music** — printer hum, sale chimes, ambient workshop track with a mute toggle
- **Mobile-friendly layout** — touch-sized controls and a responsive layout for phones/tablets
- **Leaderboards** — compare prestige count / net worth with other players (needs a backend)
- **Statistics dashboard** — per-product profit graphs, printtime breakdown
- **Themes/skins** — alternate UI palettes beyond the existing light/dark toggle
- **Mod/community recipes** — JSON-defined custom products or printers for self-hosters
- **Test coverage** — no automated tests currently exist for the game logic
- **`.env` configuration** — no runtime settings are configurable yet (e.g. server port is hardcoded with an env override)

---

<!-- tbj:license:start · managed by tbj-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->

<!-- tbj:footer:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
---

<div align="center">
<sub>Built by <a href="https://github.com/TheBooleanJulian">@TheBooleanJulian</a> · <a href="https://thebooleanjulian.dev">thebooleanjulian.dev</a></sub>
</div>
<!-- tbj:footer:end -->
