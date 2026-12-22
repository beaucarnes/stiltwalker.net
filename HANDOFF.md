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

## 4. Progress Completed & Remaining External-Account Steps

### Completed & Deployed (Dec 22, 2026)
- **Server-Side Lead Capture Live on GitHub Pages:** `public/js/app.js` now tries `/api/submit` (Cloudflare Pages / local dev) and automatically falls back to `https://formsubmit.co/ajax/beaucarnes@gmail.com` (`data/monetization.json -> site.leadCapture`) with structured email tables (`_template: "table"`, `_replyto`, `_subject`) so zero paid-ad leads are lost to `localStorage`.
- **Digital Product Fulfillment Hubs Built & Ready:** Expanded both deliverables (`ops/digital-products/pro-stilt-contract-pack.md` — full 14-point inspection + 4 documents; `ops/digital-products/haunt-stilt-safety-sop.md` — full 5-section SOP + fog-traction matrix), compiled print-ready **PDF + editable DOCX + MD**, and built unlisted `noindex, nofollow` download pages (excluded from `sitemap.xml` and `robots.txt`):
  - `$24` Contract Pack Download Hub: `https://stiltwalker.net/downloads/contract-pack-4f9a2c/`
  - `$29` Haunt Safety SOP Download Hub: `https://stiltwalker.net/downloads/haunt-sop-7e3b8d/`
- **Performer Seeding & Concierge Engine Fixed:** Fixed schema mismatch in `scripts/concierge-outreach.js` (`buyerLeads` + `performerProspects`), scouted **16 real US stilt walker troupes/acts** across NYC, LA, Miami, Orlando, Chicago, Austin, Dallas, Las Vegas, Seattle, Denver, San Francisco, and Boston into `ops/grokbot-inbox.json`, and generated 16 personalized founding-performer outreach packets in `ops/outreach-queue.json`.
- **Microsoft Ads Negative Keyword Pack Ready:** Created `ops/microsoft-ads-negatives.txt` (45 high-waste negatives like `banded stilt`, `houses on stilts`, `drywall repair`, `bucket stilts`, `diy`).
- **Organic Google Ranking Verified:** Confirmed `stiltwalker.net` is already indexed and ranking on Google for US multi-city stilt walker hire queries.

### Remaining External-Account Actions (Require Beau's Signed-In Browser / Accounts)
1. **Activate FormSubmit Lead Emails (1-Click):** Submit one test quote on `https://stiltwalker.net/hire/#quote-form` (or wait for the next live lead) and click the 1-click activation link FormSubmit emails to `beaucarnes@gmail.com`. *(Optional upgrade: connect `beaucarnes/stiltwalker.net` to free Cloudflare Pages to use `functions/api/submit.js` + Cloudflare Web Analytics.)*
2. **Paste Fulfillment URLs into Stripe Payment Links (2 mins):** In Stripe Dashboard -> Payment Links -> **After payment -> Don't show confirmation page -> Redirect to your website**:
   - `$24` Contract Pack (`00wcN4eFabDzfJv4cKbo40b`) -> `https://stiltwalker.net/downloads/contract-pack-4f9a2c/`
   - `$29` Haunt SOP (`6oU4gyfJefTPdBn4cKbo40c`) -> `https://stiltwalker.net/downloads/haunt-sop-7e3b8d/`
3. **Audit Microsoft Ads `#571985127`, GSC & Bing Webmaster Tools:**
   - Sign into Microsoft Ads, review search terms/spend since Nov 25, and paste `ops/microsoft-ads-negatives.txt` into Negative Keywords.
   - Sign into Google Search Console (`sc-domain:stiltwalker.net`) for impressions/queries, and click **Verify** in Bing Webmaster Tools (`msvalidate.01` + `BingSiteAuth.xml` are live).
4. **Wire Real Affiliate IDs in `data/monetization.json`:** Replace placeholder `stiltwalkernet-20` with Beau's real Amazon Associates tag, plus real affiliate URLs for Thimble (Impact), Bark.com (Awin/FlexOffers), Next Insurance, and Etsy.
5. **Paste Daily Routine Into Grok Bot:** Grok Bot (`v1.11.3`, signed in) has no local CLI/AppleScript API; paste the routine prompt from `ops/GROKBOT_PLAYBOOK.md` into Grok Bot's macOS UI to automate daily X/social scouting into `ops/grokbot-inbox.json`.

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
