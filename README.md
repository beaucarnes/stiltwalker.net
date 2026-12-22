# StiltWalker.net — Multi-Stream Revenue Platform & Autonomous Ops

Live at **[https://stiltwalker.net/](https://stiltwalker.net/)** (founded by real stilt walker & juggler **Beau Carnes**).

> **Continuing in a new agent session (e.g., T3 Code)?** Read [`HANDOFF.md`](./HANDOFF.md) and [`AGENTS.md`](./AGENTS.md) for the complete status, live Stripe/ad/DNS setup, and next priorities.

## Quick Commands

```bash
# Compile all 36 static SEO pages, sitemap.xml, JSON-LD & assets into dist/
npm run build

# Preview full website + /api/submit form endpoint locally at http://localhost:4321
npm run dev

# Run automated Owner Health, Domain Expiry, Monetization, $50 Budget & Concierge Audit
npm run ops
```

## Project Structure

- `HANDOFF.md` / `AGENTS.md` — Full project state, live production links/accounts, and agent operating guide.
- `data/monetization.json` — Central revenue config (4 live Stripe Payment Links, Amazon/Thimble/Insurance Canopy/Bark/Etsy URLs, verification tokens, Founder story & photos).
- `data/cities.json` — 25 US metro local SEO markets (`/hire/las-vegas/`, `/hire/miami/`, `/hire/chicago/`, etc.).
- `data/gear-guides.json` — 4 practitioner-tested affiliate buyer guides (`/gear/...`).
- `data/seed-performers.json` — 7 regional stilt acts backing all 25 metro pages.
- `public/images/founder/` — Beau's 3 real stilt-walking & stilt-juggling photos (live on `/` and `/join/`).
- `functions/api/submit.js` — Cloudflare Pages Function for serverless form capture (Resend + Cloudflare KV + webhooks).
- `scripts/concierge-outreach.js` — Automated local performer outreach queue generator for live quote requests.
- `ops/` — `$50/mo` capital ledger (`budget-ledger.json`), ready-to-sell digital toolkits (`digital-products/`), outreach queue (`outreach-queue.json`), and Grok Bot integration (`GROKBOT_PLAYBOOK.md` + `grokbot-inbox.json`).
