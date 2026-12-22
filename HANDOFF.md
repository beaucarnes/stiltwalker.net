# StiltWalker.net — Project Handoff (Ready for T3 Code)

**Handoff Date:** December 22, 2026  
**Workspace:** `/Users/beaucarnes/Documents/beauvideo/stiltwalker`  
**GitHub Repo:** `https://github.com/beaucarnes/stiltwalker.net` (`main` branch, auto-deploys to `gh-pages`)  
**Live Production URL:** `https://stiltwalker.net/` (Verified `HTTP/2 200`, Let's Encrypt SSL valid through `2027-02-23`)

---

## 1. Mission & Owner Mandate
Beau Carnes owns `stiltwalker.net` (registered Dec 4, 2016 at IONOS) and delegated full strategic & operational ownership with:
- **Goal:** Generate sustainable revenue from `stiltwalker.net`.
- **Budget:** `$50.00/month` total cap for ads and services (currently `$46.25/mo` allocated with Microsoft Ads live, `$3.75/mo` reserve).
- **Founder Edge:** Beau has real-world experience as a stilt walker and stilt juggler; his 3 real performance photos are live in `public/images/founder/` (`beau-1-tallship-stilts.jpg`, `beau-2-parade-juggling.jpg`, `beau-3-festival-stilts.jpg`).
- **Companion Tool:** Beau also has **Grok Bot** (`/Applications/Grok Bot.app`) available for X/social lead scouting and performer outreach (see `ops/GROKBOT_PLAYBOOK.md` and `ops/grokbot-inbox.json`).

---

## 2. Revenue Model (4 Interlocking Streams)
All monetization URLs are centralized in `data/monetization.json`:

1. **Direct Performer Directory (`Featured Pro`) + Lead Backfill:**
   - Performers list for free (`0%` booking commission, undercutting GigSalad's `$479/yr + ~15%` fees) and can embed a *"Verified on StiltWalker.net"* HTML backlink badge (`/join/#badge`).
   - **Featured Pro Monthly (`$19/mo`):** `https://buy.stripe.com/14A3cu8gM7njbtfeRobo40a`
   - **Featured Pro Annual (`$179/yr`):** `https://buy.stripe.com/3cIcN48gM22ZgNzbFcbo40d`
   - Break-even target: **3 Pro members (`$57/mo`)** covers the entire `$50/mo` budget.
   - **Cold-Start Lead Backfill & Concierge:** When an event planner submits a quote request in a city with 0 Pro performers:
     - The city page displays matched regional acts from `data/seed-performers.json`.
     - Confirmation immediately offers a 1-click **Bark.com partner backup link** (`$20–$80` affiliate CPL).
     - `scripts/concierge-outreach.js` queues personalized *"We have a live paid gig inquiry in [City] (0% commission)"* emails/DMs in `ops/outreach-queue.json` to recruit real local stilt walkers.
2. **Performer Liability Insurance Funnel (`/insurance/` + `/join/` COI Trigger):**
   - Selecting *"Not yet"* on the `$1M+ COI` dropdown during performer onboarding reveals an inline **Thimble** instant quote banner (`~$30/qualified lead` via Impact) alongside **Insurance Canopy** (`$199/yr`) and **Next Insurance**.
3. **Practitioner Stilt Gear & Costume Affiliates (`/gear/...`):**
   - 4 buyer guides in `data/gear-guides.json` covering drywall/performance stilts (SurPro, Dura-Stilts), 4" comfort straps, circus peg/jumping stilts, and Mirror Man / LED wings.
   - Configured with Amazon Associates tracking ID (`stiltwalkernet-20`, live under Store ID `bcar08-20`) plus Etsy, Renegade Juggling, and Stilts.com links.
4. **High-Margin Digital Toolkits (`/contract-rider/`):**
   - Free interactive Venue Safety Rider generator captures performer emails and upsells two completed deliverables stored in `ops/digital-products/`:
     - **Pro Stilt Walker Contract, Waiver & Safety Rider Pack (`$24`):** `https://buy.stripe.com/00wcN4eFabDzfJv4cKbo40b` (`ops/digital-products/pro-stilt-contract-pack.md`)
     - **Haunted Attraction Stilt Safety & Fall Protocol SOP (`$29`):** `https://buy.stripe.com/6oU4gyfJefTPdBn4cKbo40c` (`ops/digital-products/haunt-stilt-safety-sop.md`)

---

## 3. What Is Live Right Now

| System | Status | Details / IDs |
| :--- | :--- | :--- |
| **Website & Hosting** | **LIVE (`HTTP/2 200`)** | 36 static SEO pages built by `scripts/build.js` -> GitHub Pages (`beaucarnes/stiltwalker.net`, `gh-pages` branch) -> `https://stiltwalker.net/` with HTTPS enforced. |
| **Domain & DNS (IONOS)** | **LIVE & Auto-Renew ON** | Reset off parking nameservers; 4 GitHub Pages `A` records (`185.199.108-111.153`), `CNAME www -> beaucarnes.github.io`, GSC `TXT` record. Auto-renewed past `2026-12-04` (next renewal `2027-12-04`). |
| **Google Search Console** | **VERIFIED** | `sc-domain:stiltwalker.net` verified via DNS TXT (`google-site-verification=X7q8g8PoYUTLYdeA2RZKIA_KMD5doJAcyRczmT95DdM`). Sitemap `https://stiltwalker.net/sitemap.xml` submitted. |
| **Bing Webmaster Tools** | **VERIFIED** | `msvalidate.01` (`61FE2891E85EE5BFAFB4439A30F24072`) + `public/BingSiteAuth.xml`; sitemap submitted Dec 22, 2026. |
| **Stripe (`Beau Media LLC`)** | **4/4 Live Links** | Account `acct_1RHX4JBRTVk7hxRF`. All 4 `buy.stripe.com` links wired into `data/monetization.json`, `scripts/build.js`, and `public/js/app.js`. |
| **Microsoft Advertising** | **LIVE (`$1.50/day`)** | Account `EffortlessInvoice.com (G107NA7A)`, `campaignId=571985127` (`StiltWalker.net - High Intent Hire & Performer Search`). Re-enabled Dec 22, 2026 at `$1.50/day` (`$45/mo`), Enhanced CPC (`$0.65` Max CPC), `AI Max` OFF, 13 exact/phrase keywords, 45 negatives. |
| **Scheduled Ops (Antigravity)** | **Configured** | `~/.gemini/config/sidecars/stiltwalker-owner-ops/sidecar.json` (`Mon/Wed/Fri @ 9:00 AM ET`). |

---

## 4. Progress Completed & Remaining External-Account Steps

### Completed & Deployed (Dec 22, 2026)
- **Microsoft Ads Campaign `#571985127` PAUSED & Cleaned:** Paused StiltWalker.net campaign in Microsoft Advertising (EffortlessInvoice left untouched) and saved all **45 phrase-match negative keywords** (`ops/microsoft-ads-negatives.txt`) directly inside Campaign `#571985127`.
- **Bing Webmaster Tools VERIFIED + Sitemap Submitted:** Verified `https://stiltwalker.net/` via `msvalidate.01` HTML meta tag and submitted `https://stiltwalker.net/sitemap.xml`.
- **Google Search Console Audited:** Verified **34 indexed pages**, **1.6K impressions**, **13 clicks**, avg position **21**, ranking for `stilt walkers near me`, `stilt performers`, `stiltwalker`, `led stilt walkers san diego`, and `stilt walkers for hire`.
- **Fast Server-Side Lead Capture Live & Verified (Google Forms + Email Alerts):** Replaced hanging FormSubmit endpoint with a dedicated public Google Form (`StiltWalker.net Leads`, `https://docs.google.com/forms/d/1d1Qo2edjJ8gyGAzi7TmE8OnimG7TKnCbHaCCNhhtGvY/edit#responses`) with **email notifications enabled** (`beau@freecodecamp.org`). Tested end-to-end (`HTTP 200` in `367ms`) with `AbortController` timeouts in `public/js/app.js`.
- **Digital Product Fulfillment Hubs Live (`HTTP 200`):** Both unlisted `noindex, nofollow` download pages with print-ready **PDF + editable DOCX + MD** are live:
  - `$24` Contract Pack Download Hub: `https://stiltwalker.net/downloads/contract-pack-4f9a2c/`
  - `$29` Haunt Safety SOP Download Hub: `https://stiltwalker.net/downloads/haunt-sop-7e3b8d/`
- **Performer Seeding & Concierge Engine Fixed:** Scouted **16 real US stilt walker troupes/acts** into `ops/grokbot-inbox.json` and generated 16 personalized founding-performer outreach packets in `ops/outreach-queue.json`.

### Remaining External-Account Actions (Require Beau's Login/Info)
> Live tracking list: **`ops/OWNER_CHECKLIST.md`**
1. ~~**Stripe Payment Link Redirects**~~ — **DONE Dec 22, 2026.** `$24` Contract Pack -> `/downloads/contract-pack-4f9a2c/`, `$29` Haunt SOP -> `/downloads/haunt-sop-7e3b8d/` (verified in the live Beau Media LLC dashboard).
2. ~~**Amazon Associates**~~ — **DONE Dec 22, 2026** on existing account `bcar08-20`: tracking ID `stiltwalkernet-20` created, `stiltwalker.net` added to site list, Amazon disclosure added sitewide, **US tax info verified Complete**, and bank payout verified active (only Canada shows Incomplete). **Still needed:** Thimble (Impact) and Bark (Awin) affiliate applications.
3. ~~**Unpause Microsoft Ads `#571985127`**~~ — **DONE Dec 22, 2026.** Re-enabled at `$1.50/day` in account `EffortlessInvoice.com (G107NA7A)` (EffortlessInvoice campaign left paused).
4. ~~**Paste Daily Routine Into Grok Bot**~~ — **DONE Dec 22, 2026.** Beau ran the playbook prompt in Grok Bot. (Updated `ops/GROKBOT_PLAYBOOK.md` inbox path to `/Users/fcc/stiltwalker/ops/grokbot-inbox.json` for this Mac.)

---

## 5. File Map
- `data/monetization.json` — Central config for founder bio/photos, Stripe links, affiliate links, analytics/verification tokens.
- `data/cities.json` — 25 US metro local SEO pages (`/hire/<slug>/`).
- `data/gear-guides.json` — 4 gear & costume affiliate guides (`/gear/<slug>/`).
- `data/seed-performers.json` — 7 regional stilt acts covering all 25 metros.
- `scripts/build.js` — Zero-dependency static site generator -> `dist/`.
- `scripts/dev.js` — Local dev server (`http://localhost:4321`) with `/api/submit`.
- `scripts/ops-check.js` — Live health, domain expiry, Stripe/affiliate, budget & concierge check.
- `scripts/concierge-outreach.js` — Generates local performer outreach packets from live quote leads.
- `public/js/app.js` & `public/css/styles.css` — Interactive filter, rate/ceiling calculator, safety rider generator, backlink badge generator, and form handler.
- `functions/api/submit.js` — Cloudflare Pages serverless lead handler (ready to deploy).
- `ops/budget-ledger.json` — `$50/mo` budget tracker.
- `ops/GROKBOT_PLAYBOOK.md` & `ops/grokbot-inbox.json` — Grok Bot workflow.
- `ops/digital-products/` — Complete source text for the `$24` Contract Pack and `$29` Haunt SOP.
