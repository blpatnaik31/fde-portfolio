# Artha.ai™: from a personal finance tool to a working household MVP

A personal finance automation platform I built and use myself, now being built as a product. The name (Sanskrit/Telugu, roughly "wealth" or "meaningful pursuit of resources") reflects the goal: automate the tedious parts of tracking money so the only decisions left are the ones that matter.

**Live site:** https://blpatnaik31.github.io/fde/#/projects/artha-ai

## The live tool

- **Bank transaction syncing** via Plaid across accounts, instead of manual CSV exports.
- **Receipt parsing** through an n8n workflow: receipts are captured and parsed into structured line items automatically.
- Connected to the rest of my planning stack (Notion, Gmail, Google Calendar, Google Drive), so financial data lands where my planning already lives.

## The product

Budgeting apps get multi-account households wrong. They count transfers and credit-line draws as income, list the same kind of service billed on three different cards as three unrelated charges, inherit the bank's wrong categories, and can't tell you whether checking will dip below your floor before payday. The product is a **read-only** household money app that fixes those numbers and explains every one of them.

### Planning: six workstreams

Productization runs as a delivery program in a private repo linked to a GitHub Project: six workstreams, 91 tracked issues, architecture decision records, and a running log of steps, guardrails and missteps.

| Workstream | What it produced |
|---|---|
| Business plan | Competitive landscape, personas, discovery interview kit, bottom-up market sizing, legal checklist |
| Monetization | A live-formula unit-economics model, pricing tiers, risks, a recommendation memo |
| Security guardrails | A "never store" list, data flow and trust boundaries, a STRIDE threat model, AI guardrails, a compliance map, and a CI data guard |
| Technical design | 4 ADRs, architecture, data model, a deterministic detection engine, AI layer and evals, a full no-bank-connection (file-import) mode, a balance-forecast spec |
| Design library | Tokens with a contrast test in CI, foundations, 11 component specs, accessibility and content guidelines, an HTML specimen |
| Wireframes | A flow map, 16 low-fi screens across 9 flows, a usability test plan |

### Building: the local MVP (v0.1)

A zero-dependency Node app that runs on my own computer against real bank and card exports. Everything is deterministic; there's no AI in it yet.

- **Import:** CSV, OFX and QFX with column detection, a sign check for cards, safe re-import, and pending rows dropped once their posted twin arrives. Only the last four digits of any account are kept.
- **True cash flow** by month or pay cycle. Transfers, card payments and line-of-credit draws are paired and set aside, each with a reason you can open.
- **Recurring and overlaps:** fixed, variable, stepped and ended series; overlaps by service type across cards and people, with a cancel checklist.
- **Review queue:** mislabeled categories, unlabeled P2P payments, one-sided transfers, subscriptions that moved cards, provider switches, price changes, cards with no recent payment.
- **Paycheck plan:** pay schedule fitted to past deposits, bills due before the next deposit, what's left.
- **Balance forecast:** starts from each checking and savings balance, walks day by day through the next two paychecks against a per-account floor, and shows the low point, the amount needed, and the bills to pre-fund before the paycheck lands.
- **Locked down:** listens on 127.0.0.1 only, a per-run API token, host and origin checks, a strict CSP, no outbound requests, data in a 0700 folder outside the repo, real delete.
- **27 golden tests** on a synthetic household, run in CI.

I then ran it over my own household's exports, wrote what it got wrong into a de-identified requirements doc, and fixed four detection gaps test-first: pending rows duplicating posted ones, unknown merchants missing overlaps, short provider switches, and two different bills from one merchant.

### Design choices

- **Never move money, never hold bank logins** or full account, card or Social Security numbers. This was decided before any architecture.
- **Deterministic first.** Transfer pairing, credit-draw exclusion, recurring-charge detection, overlap grouping and the forecast are rules with reason codes. The LLM will map unknown merchants and answer questions over totals, and its output is untrusted.
- **People confirm what the AI suggests.** Nothing the model proposes changes a number until someone accepts it.
- **The bank connection is optional.** Everything works from file imports, which is also the free tier and the whole MVP.
- **Synthetic data only.** No real transaction is in the repo. A CI guard checks for account numbers, card numbers and secrets, and its own tests document what it can't catch.

### What planning and building changed

- **The first price failed the unit-economics model** once bank-connection fees were counted. The plan now prices higher, caps synced institutions, and makes the free tier import-only.
- **AI isn't the cost.** Per-merchant caching keeps categorization under a cent per user per month.
- **Real data found what synthetic data didn't.** Four gaps showed up only on my own exports. Each became a failing golden test first, and the synthetic household's outputs were checked byte-identical after the fix.
- **A forecast is only as good as its anchor.** Browser testing caught rent being subtracted twice when a typed balance was newer than the last import. The rule and a test now cover it.
- **A rule was letting the AI skip the human.** A principles audit caught an automatic path for AI merchant mappings and closed it.
- **Exact-value scans aren't enough for privacy.** Examples echoing my own finances slipped into drafts more than once and were caught in review before commit. Household insights now go through a de-identified requirements doc first.

### Next

Data-quality rules from the household review (native source wins, one identity for a reissued card, source precedence), possible-duplicate and renewal findings, discovery interviews and usability sessions on the MVP with a synthetic household, then AI categorization behind the prompt-injection gate and an outside security review before any hosted build.

## Status

The live tool is a personal codebase that isn't packaged for release. The product plan and the local MVP live in a private repo. Happy to demo the MVP on the synthetic household and walk through either in depth.

## Copyright

© 2026 Lokapati Patnaik. All rights reserved. Artha.ai™ is a trademark of Lokapati Patnaik.

Artha.ai, this write-up, its diagrams, and the product plan, specifications, designs and code behind it are the author's original work. They are shared here for portfolio review only. No license is granted to copy, adapt, or use them to build a product or service without written permission. For permission, contact the author through the [portfolio site](https://blpatnaik31.github.io/fde/).
