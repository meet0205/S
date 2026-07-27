# HANDOFF — Company Deep Research System

**Purpose of this file:** everything needed to continue this project in a fresh Claude
session on a different computer. Read it top to bottom and you have full context.

**Last updated:** 2026-07-27
**Repo:** https://github.com/meet0205/S  (branch `master`)

---

## How to resume on a new machine (do this first)

1. Clone the repo into a new folder:
   ```bash
   git clone https://github.com/meet0205/S.git
   cd S
   ```
2. Start a Claude Code session in that folder.
3. Say: **"Read HANDOFF.md and continue — build FR-06 next."**

That's it. This file + the repo are the entire state. There is no server or hidden state.

---

## What we're building (one paragraph)

A personal tool that researches one US public company at a time, in depth. You type a
company name; it finds the company, honestly reports what financial data exists, fetches
everything available from **free** sources (SEC EDGAR), computes the metrics great
investors use, and lays out the full financial + corporate history so you can judge. It
never gives buy/sell signals. Full spec: `docs/PRD_Company_Deep_Research_System.md`.

---

## Locked decisions (do not re-litigate)

| Topic | Decision |
| --- | --- |
| Cost | **Totally free.** No paid APIs, no paid data. |
| Data floor | **~1993 (EDGAR start).** Pre-1993 dropped (paywalled/manual only). |
| Modern data 2009+ | SEC XBRL `companyfacts` API — free, structured, one call. No LLM. |
| Old filings 1993–2009 | EDGAR documents, parsed. Plain parsing first; **local Ollama** LLM fallback. |
| Prices | **Stooq** (free), not Tiingo. |
| LLM | **Ollama** (free, local, on Colab's free GPU), not the paid Anthropic API. |
| Dropped features | FR-09 (Archive Upload) and FR-10 (Commercial Vendor) — pre-1993 only. |
| Horizon options | 10 / 20 / 30 / Max. Max = earliest EDGAR filing. No 40-year option. |
| Run target | **Colab-notebook-first.** Google Drive holds the raw filing cache; the DB is |
|             | rebuildable from it (PRD rule M1), so an ephemeral Colab session losing the DB is fine. |

**Why Colab:** the dev machine has no Python, old Node (v16), no Postgres/Docker. Colab
supplies Python + a free GPU for the local LLM, zero install. See "Environment" below.

---

## Current status

| # | Feature | Status |
| --- | --- | --- |
| 1 | FR-01 Company Search | ✅ Built & pushed — `notebooks/01_company_search.ipynb` |
| 2 | **FR-06 XBRL acquire + compute** | ⬜ **NEXT** |
| 3 | FR-04 Availability report | ⬜ |
| 4 | FR-02 Entity resolution (former names, delisted) | ⬜ |
| 5 | FR-11 + FR-16 Metrics + history grid | ⬜ |
| 6 | FR-07 Document parsing 1993–2009 (Ollama) | ⬜ P1 |
| 7 | FR-12–15, 18 (sector, scores, business, timeline, rule packs) | ⬜ P1 |

**What's in the repo now:** README, PRD, FR-01 notebook, the State/Plan `.docx`, `.gitignore`.

---

## NEXT TASK — FR-06 (XBRL acquire + compute)

Automate the exact path that was run by hand for the NVIDIA and Visa examples. As a new
notebook cell/section (`notebooks/02_financials.ipynb` or extend 01):

1. Input: a CIK (from FR-01 search).
2. Fetch `https://data.sec.gov/api/xbrl/companyconcept/CIK{cik10}/us-gaap/{tag}.json`
   for the core tags (see list below), with the SEC User-Agent header.
3. Normalize into an annual series (see "Technical gotchas" — this is where the real work is).
4. Compute metrics: revenue, net income, gross/operating/net margin, ROE, ROA, OCF, revenue CAGR.
5. Display as a year-by-year table + a simple durability view.

**Core tags used in the examples:**
`NetIncomeLoss`, `Revenues`, `RevenueFromContractWithCustomerExcludingAssessedTax`,
`GrossProfit`, `OperatingIncomeLoss`, `Assets`, `Liabilities`, `StockholdersEquity`,
`StockholdersEquityIncludingPortionAttributableToNoncontrollingInterest`,
`NetCashProvidedByUsedInOperatingActivities`,
`WeightedAverageNumberOfDilutedSharesOutstanding`.

Reference implementation of the parse/compute logic: `analysis/parse.js` in the work-bundle
zip (Node). Port its logic to Python for the notebook.

---

## Technical gotchas already discovered (save yourself the debugging)

1. **SEC `fy` field is unreliable.** A fact's `fy`/`fp` reflect the *filing* it appeared in,
   not the period. A 2008 figure showed up as `fy:2010` (a comparative column). **Fix: key
   every fact by its period END DATE (`end`), not `fy`.** Fiscal year = year of `end`.

2. **Annual flows:** filter to `form` starting with `10-K`, and if the fact has a `start`,
   require `end - start` between ~300 and 400 days (drops quarterly/partials). Dedupe by
   end-year, keeping the **latest `filed`** (that gives the most-restated "latest known" value).

3. **Tags change over time (normalization is real work):**
   - Revenue: companies switched `Revenues` → `RevenueFromContractWithCustomerExcludingAssessedTax`
     around ASC 606 (~2019). Merge both to one canonical "Revenue" or recent years vanish.
   - Equity: `StockholdersEquity` → `StockholdersEquityIncludingPortionAttributableToNoncontrollingInterest`.
     Missing this blanks out ROE for several years.

4. **Sector routing:** some tags legitimately 404 (Visa has no `GrossProfit` — it's a payment
   network, no COGS). Show "n/a for this business type," never a wrong/zero number.

5. **Windows Node can't resolve POSIX `/tmp` paths.** In Git Bash the cwd works, but a
   hardcoded `/tmp/...` inside a Node script fails on Windows. Use relative paths / run from
   the data folder. (Only relevant if reproducing on this Windows box; irrelevant on Colab.)

6. **SEC compliance:** every request needs a real `User-Agent` ("Name email"), stay under
   8 req/s, back off on 429/503, cache everything. Non-negotiable (SEC fair-access rule).

---

## Verified example results (real data, for regression sanity checks)

Pulled live from SEC on 2026-07-27. If a rebuilt FR-06 produces very different numbers,
something regressed.

**NVIDIA (CIK 1045810), fiscal year ends late Jan:**
- Revenue $4.3B (FY2013) → $215.9B (FY2026); 13y CAGR ~35%.
- Gross margin never below 52%; FY2025 ROE ~92%.
- Buffett-quality pass rates: gross margin ≥40% 14/14; positive earnings 14/14;
  positive OCF 14/14; ROE ≥15% 10/14 (early gaming years failed).

**Visa (CIK 1403161), fiscal year ends Sep 30 — the honesty case:**
- **No 30-year history exists.** Visa IPO'd March 2008; earliest EDGAR data is FY2007
  (a distorted pre-IPO stub with a net loss). Real max ≈ 18 years. The system must SAY this,
  not fabricate. This is the core "honest availability report" (FR-04) demonstration.
- Revenue $6.3B (FY2008) → $40.0B (FY2025); ~12% CAGR. Operating margins ~60–66% for a decade.
- Positive earnings 18/18; net margin ≥20% 17/18.

---

## Environment on the ORIGINAL machine (context, not a requirement)

- No Python, Node v16 (too old for modern web UI), no Postgres/Docker, no Office/pandoc.
- Deliverables (`.docx`, `.ipynb`) were generated with **PowerShell alone** — see
  `build-scripts/` in the work-bundle zip if you need that trick again.
- A new machine only needs: git (to clone) + a browser (for Colab). Nothing else.

---

## Open items / not yet wired

- **Price data (Stooq)** — needed for valuation criteria (P/E, P/B). Not fetched yet.
- **Former-name / delisted search (FR-02)** — FR-01 currently covers mostly current filers.
- **Document parsing (FR-07)** — for pre-2009 years; needs Ollama. Not started.
