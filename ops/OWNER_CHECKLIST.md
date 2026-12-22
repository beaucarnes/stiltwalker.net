# StiltWalker.net — Owner Checklist

Keep this file current. Check items off (`[x]`) as they are done, in order.

## Launch blockers (do in this order)

- [x] **Stripe redirect — $24 Contract Pack** (`plink_1UZbeqBRTVk7hxRF6qd7Z1RE`, `buy.stripe.com/00wcN4eFabDzfJv4cKbo40b`) → `https://stiltwalker.net/downloads/contract-pack-4f9a2c/` — done & verified Dec 22, 2026
- [x] **Stripe redirect — $29 Haunt SOP** (`plink_1UZbgsBRTVk7hxRFy0D9lgBW`, `buy.stripe.com/6oU4gyfJefTPdBn4cKbo40c`) → `https://stiltwalker.net/downloads/haunt-sop-7e3b8d/` — done & verified Dec 22, 2026
- [x] **Amazon Associates** — existing account (Store ID `bcar08-20`). Dec 22, 2026: created tracking ID `stiltwalkernet-20` (matches `data/monetization.json`), added `https://stiltwalker.net` to the approved website list (not child-directed), and added the required "As an Amazon Associate I earn from qualifying purchases" disclosure to every page.
- [x] **Amazon US tax & payout info** — Verified Dec 22, 2026 on Store ID `bcar08-20`: **United States tax information is Complete** and bank payout (`Lake Michigan Credit Union ****433`) is active ("No further action required"). Only Canada (`0.00 CAD`) shows Incomplete, which does not block US `amazon.com` earnings.
- [ ] **Thimble insurance affiliate** (via Impact, https://impact.com) — apply; swap real tracking link into `affiliates.thimbleInsuranceUrl`.
- [ ] **Bark partner program** (via Awin, https://www.awin.com) — apply; swap real tracking link into `affiliates.barkBackfillUrl`.
- [ ] **Restart Microsoft Ads campaign #571985127** (account `EffortlessInvoice.com (G107NA7A)`) at `$1.50/day` — kept **PAUSED** per Beau until everything is verified end-to-end (all campaigns verified Paused Dec 22, 2026). Then update `ops/budget-ledger.json` (`$46.25/mo` allocated) and `HANDOFF.md`.
- [x] **Grok Bot daily routine** — Beau ran the playbook prompt in `/Applications/Grok Bot.app` on Dec 22, 2026. Updated `ops/GROKBOT_PLAYBOOK.md` path to `/Users/fcc/stiltwalker/ops/grokbot-inbox.json` for this Mac (verify next scheduled run writes to this path).

## After launch

- [ ] Make one real $24 purchase (refund yourself afterward) to confirm the redirect + downloads end-to-end.
- [ ] Optional: set an after-payment redirect for the $19/mo and $179/yr Featured Pro links (e.g. a `/join/` thank-you/onboarding page) — currently Stripe's default confirmation page.
- [ ] Weekly: `npm run ops`, check the Google Form responses for leads, and run `node scripts/concierge-outreach.js` to send performer outreach from `ops/outreach-queue.json` (16 packets queued, none sent yet).
- [ ] After 2 weeks of ads: review search terms in Microsoft Ads, add new negatives to `ops/microsoft-ads-negatives.txt`.
- [ ] Domain auto-renews 2027-12-04 at IONOS — confirm the card on file is valid in November 2027.
