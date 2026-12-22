# StiltWalker.net — Project Handoff (Ready for T3 Code)

**Handoff Date:** December 22, 2026  
**Workspace:** `/Users/beaucarnes/Documents/beauvideo/stiltwalker`  
**GitHub Repo:** `https://github.com/beaucarnes/stiltwalker.net` (`main` branch, auto-deploys to `gh-pages`)  
**Live Production URL:** `https://stiltwalker.net/` (Verified `HTTP/2 200`, Let's Encrypt SSL valid through `2027-02-23`)

---

## 1. Mission & Owner Mandate
Beau Carnes owns `stiltwalker.net` (registered Dec 4, 2016 at IONOS) and delegated full strategic & operational ownership with:
- **Goal:** Generate sustainable revenue from `stiltwalker.net`.
- **Budget:** `$50.00/month` total cap for ads and services (currently `$46.25/mo` allocated, `$3.75/mo` reserve).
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
   - Configured with Amazon Associates tag (`stiltwalkernet-20` — placeholder until Beau swaps in his real tag) plus Etsy, Renegade Juggling, and Stilts.com links.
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
| **Bing Webmaster Tools** | **Meta + XML Deployed** | `msvalidate.01` (`61FE2891E85EE5BFAFB4439A30F24072`) and `public/BingSiteAuth.xml` deployed; verify & submit sitemap once signed into Bing Webmaster Tools. |
| **Stripe (`Beau Media LLC`)** | **4/4 Live Links** | Account `acct_1RHX4JBRTVk7hxRF`. All 4 `buy.stripe.com` links wired into `data/monetization.json`, `scripts/build.js`, and `public/js/app.js`. |
| **Microsoft Advertising** | **LIVE (`$1.50/day`)** | Account `EffortlessInvoice.com (G107NA7A)`, `campaignId=571985127` (`StiltWalker.net - High Intent Hire & Performer Search`). `$1.50/day` (`$45/mo`), `$0.65` Max CPC, `AI Max` OFF, 13 exact/phrase keywords. |
| **Scheduled Ops (Antigravity)** | **Configured** | `~/.gemini/config/sidecars/stiltwalker-owner-ops/sidecar.json` (`Mon/Wed/Fri @ 9:00 AM ET`). |

---

## 4. Key Gaps & High-Leverage Next Steps for the Next Agent

1. **Audit Microsoft Advertising Campaign `#571985127` Performance (Launched Nov 25, 2026):**
   - Check impressions, clicks, actual CPC, search terms, and spend since launch. Add negative keywords (e.g., `drywall repair`, `banded stilt bird`, `black-necked stilt`, `houses on stilts`) if any irrelevant queries crept in.
   - Check Google Search Console (`sc-domain:stiltwalker.net`) for indexed pages, impressions, and early ranking queries.
2. **Make Lead Capture Truly Server-Side (Important!):**
   - Currently the site is hosted on **GitHub Pages** (static only), so `POST /api/submit` in `public/js/app.js` falls back to `localStorage` in the visitor's browser!
   - `functions/api/submit.js` is already written for **Cloudflare Pages** (supports Resend email + Cloudflare KV + webhooks).
   - **Action:** Either connect `beaucarnes/stiltwalker.net` to **Cloudflare Pages** (free tier) or point `public/js/app.js` form submissions to a free **Cloudflare Worker** (`beaucarnes.workers.dev`) / Formspree / Resend endpoint so real event planner quotes and performer signups actually reach Beau's inbox and `ops/captured-leads.json`.
3. **Wire Real Affiliate Tracking IDs in `data/monetization.json`:**
   - Replace placeholder `stiltwalkernet-20` with Beau's real Amazon Associates tag.
   - Apply/swap real affiliate links for **Thimble** (Impact.com, `~$30 CPL`), **Bark.com** (Awin/FlexOffers, `$20–$80 CPL`), **Next Insurance**, and **Etsy** (Rakuten, `4%`).
4. **Automate Digital Product Fulfillment After Stripe Checkout:**
   - Convert `ops/digital-products/pro-stilt-contract-pack.md` and `haunt-stilt-safety-sop.md` into clean downloadable PDFs/DOCX and set the **After payment** confirmation/redirect URL on the `$24` and `$29` Stripe Payment Links so buyers get instant downloads.
5. **Kick Off Performer Seeding & Grok Bot Loop:**
   - Run Grok Bot per `ops/GROKBOT_PLAYBOOK.md` to populate `ops/grokbot-inbox.json` with real US stilt walkers (`#stiltwalker`) and live event requests, then outreach to recruit the first 10–25 free verified performers and convert 3 to `$19/mo` Featured Pro.
6. **Verify Bing Webmaster Tools & Add Analytics:**
   - Click Verify in Bing Webmaster Tools (meta tag + `BingSiteAuth.xml` are already live) and add a free Cloudflare Web Analytics beacon token or GA4 ID to `data/monetization.json`.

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
