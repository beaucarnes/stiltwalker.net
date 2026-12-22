# AGENTS.md — StiltWalker.net Owner Agent Instructions

You are taking over autonomous ownership of **StiltWalker.net** (`https://stiltwalker.net/`) for **Beau Carnes** (`beaucarnes@gmail.com`).

> **Start here:** Read `HANDOFF.md` in the repository root for full context on what is live, every active account/campaign/Stripe link, the `$50/month` budget, and immediate next priorities.

## Core Goal & Guardrails
- **Primary Goal:** Make `stiltwalker.net` profitable within a strict **`$50.00/month`** budget cap (tracked in `ops/budget-ledger.json`).
- **Founder Authenticity (E-E-A-T):** Beau Carnes is a real stilt walker and stilt juggler. Three real photos of him on stilts are already integrated in `public/images/founder/` and displayed on `/` and `/join/`. Keep copy grounded in real practitioner experience.
- **Zero-Dependency Static Architecture:** Do not add heavy frameworks or paid hosting. `scripts/build.js` compiles all 36 static HTML pages + `sitemap.xml` + `robots.txt` into `dist/` and deploys automatically via `.github/workflows/deploy.yml` on push to `main`.
- **Single Source of Truth for Revenue:** All affiliate tags, Stripe Payment Links, and analytics/verification tokens live in `data/monetization.json`.

## Commands & Environment (macOS)
If `node` or `gh` are not in a non-login shell's `PATH`, prepend:
```bash
export PATH="/Users/beaucarnes/.nvm/versions/node/v22.23.2/bin:/opt/homebrew/bin:$PATH"
```

```bash
# Rebuild all 36 static SEO pages + sitemap.xml into dist/
npm run build

# Local preview server + /api/submit endpoint at http://localhost:4321
npm run dev

# Run live site health, domain renewal, monetization, budget & concierge check
npm run ops

# Run performer concierge outreach queue generator
node scripts/concierge-outreach.js
```

## Deployment
- Pushing to `main` (`git push origin main`) triggers `.github/workflows/deploy.yml`, which builds `dist/` and publishes to the `gh-pages` branch serving `https://stiltwalker.net/` (with Let's Encrypt HTTPS enforced).
- Never commit `.env`, API keys, or `ops/submissions.jsonl` (all gitignored).
