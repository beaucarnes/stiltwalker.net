# StiltWalker.net — Owner Checklist

Keep this file current. Check items off (`[x]`) as they are done, in order.

## Launch blockers (do in this order)

- [x] **Stripe redirect — $24 Contract Pack** (`plink_1UZbeqBRTVk7hxRF6qd7Z1RE`, `buy.stripe.com/00wcN4eFabDzfJv4cKbo40b`) → `https://stiltwalker.net/downloads/contract-pack-4f9a2c/` — done & verified Dec 22, 2026
- [x] **Stripe redirect — $29 Haunt SOP** (`plink_1UZbgsBRTVk7hxRFy0D9lgBW`, `buy.stripe.com/6oU4gyfJefTPdBn4cKbo40c`) → `https://stiltwalker.net/downloads/haunt-sop-7e3b8d/` — done & verified Dec 22, 2026
- [ ] **Amazon Associates** — sign up at https://affiliate-program.amazon.com/ (Beau enters legal name, address, payment & tax/W-9 info). Then replace the placeholder `stiltwalkernet-20` in `data/monetization.json` → `affiliates.amazonAssociateTag` and the fallback in `scripts/build.js:37`, rebuild, push.
  - Amazon closes accounts with **no 3 qualifying sales within 180 days** of sign-up — note the sign-up date here: `____`
- [ ] **Thimble insurance affiliate** (via Impact, https://impact.com) — apply; swap real tracking link into `affiliates.thimbleInsuranceUrl`.
- [ ] **Bark partner program** (via Awin, https://www.awin.com) — apply; swap real tracking link into `affiliates.barkBackfillUrl`.
- [ ] **Restart Microsoft Ads campaign #571985127** (account `EffortlessInvoice.com (G107NA7A)`) at `$1.50/day` — only after Stripe redirects ✓ and Amazon tag is live. Then update `ops/budget-ledger.json` (allocation `$45.00`, status `active`) and `HANDOFF.md`.
- [ ] **Grok Bot daily routine** — on Beau's Mac (app is not installed on the `fcc` machine), paste the routine from `ops/GROKBOT_PLAYBOOK.md` into Grok Bot.

## After launch

- [ ] Make one real $24 purchase (refund yourself afterward) to confirm the redirect + downloads end-to-end.
- [ ] Optional: set an after-payment redirect for the $19/mo and $179/yr Featured Pro links (e.g. a `/join/` thank-you/onboarding page) — currently Stripe's default confirmation page.
- [ ] Weekly: `npm run ops`, check the Google Form responses for leads, and run `node scripts/concierge-outreach.js` to send performer outreach from `ops/outreach-queue.json` (16 packets queued, none sent yet).
- [ ] After 2 weeks of ads: review search terms in Microsoft Ads, add new negatives to `ops/microsoft-ads-negatives.txt`.
- [ ] Domain auto-renews 2027-12-04 at IONOS — confirm the card on file is valid in November 2027.
