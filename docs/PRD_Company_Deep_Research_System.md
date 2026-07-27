# PRODUCT REQUIREMENTS DOCUMENT
## Company Deep Research System — search-driven, on-demand, full-history business analysis

**Version:** 1.0
**Date:** 27 July 2026
**Owner:** Parth
**Supersedes:** the batch-universe model in the earlier PID (see §1.3 for what changed and why)

---

## TABLE OF CONTENTS

| § | Section |
|---|---|
| 1 | Product overview & what changed from the PID |
| 2 | The core loop — search to insight |
| 3 | **The honest data-availability map (the 40-year question), data grain, and OTC handling** |
| 4 | Feature specifications (FR-01 → FR-24) |
| 5 | Data source specification |
| 6 | Company history & timeline output |
| 7 | UI screens |
| 8 | Non-functional requirements |
| 9 | Modularity rules — adding features without breaking things |
| 10 | Release phases |
| 11 | Success metrics |
| 12 | Out of scope |
| 13 | Risks & open questions |
| A | Appendix — data contracts |

---

# 1. PRODUCT OVERVIEW

## 1.1 The problem

You want to understand a specific business the way Buffett, Graham, Munger and Lynch understood businesses — reading decades of financial history, seeing how the company behaved through recessions and booms, understanding what it actually sells and to whom, and forming a view about durability.

Doing that by hand for one company takes days: finding filings, extracting statements, aligning fiscal years, computing ratios, reading Item 1, tracing share count and capital allocation across 30 years.

## 1.2 The product

**You type a company name. The system finds it, tells you exactly what data exists for the horizon you picked, fetches everything available from reliable sources, computes every metric these investors used, and presents the company's full financial and corporate history — then walks you to a decision.**

One company at a time. Depth over breadth.

## 1.3 What changed from the PID, and why this is better

| Aspect | Old (PID, batch model) | New (this PRD, on-demand model) |
|---|---|---|
| Trigger | Nightly batch over ~7,000 companies | You search for one company |
| Data acquisition | Backfill everything, hope you use it | Fetch on demand for the horizon you selected |
| Storage | 70M+ rows always | Grows only with companies you actually research |
| First useful output | After a full-universe backfill (weeks) | After your first search (minutes) |
| History depth | Uniform, capped by what's cheap at scale | **Per company, as deep as sources allow — including 40 years** |
| Build complexity | High (pipeline, scheduler, scale concerns) | **Substantially lower** |
| Primary risk | Data plumbing eats the project | Depth per company, which is the actual goal |

**Why the change is right:** the PID optimised for finding candidates you didn't know existed. This optimises for *understanding a company deeply* — which is where the real work and the real edge are. Screening the universe can be added later as a feature (FR-23) once single-company research works. Building it the other way round is how these projects die.

## 1.4 Principles

1. **Never fabricate.** If data for 1994 doesn't exist, the system says so. It does not interpolate, estimate silently, or fill gaps.
2. **Always show provenance.** Every number traces to a filing, a page, a source, a fetch date.
3. **The horizon is yours.** 10 / 20 / 30 / 40 / max. The system reports what it can honestly deliver *before* it starts work.
4. **Depth before breadth.** One company understood beats a hundred ranked.
5. **The machine assembles; you judge.** No buy signals, ever.

---

# 2. THE CORE LOOP

```mermaid
flowchart TD
    S1[STEP 1 — SEARCH<br/>Name, ticker, CIK, or former name<br/>Fuzzy match, disambiguate] --> S2

    S2[STEP 2 — RESOLVE<br/>Confirm the entity<br/>Share classes, former names,<br/>predecessors, spin-off lineage] --> S3

    S3[STEP 3 — SELECT HORIZON<br/>10 / 20 / 30 / 40 / max years] --> S4

    S4[STEP 4 — AVAILABILITY REPORT<br/>What exists per era, per source<br/>Shown BEFORE any fetching<br/>Honest gaps declared] --> S5

    S5{You approve<br/>the plan?} -->|yes| S6
    S5 -->|adjust| S3

    S6[STEP 5 — ACQUIRE<br/>Fetch from all applicable sources<br/>Progress per era<br/>Retry, backoff, log] --> S7

    S7[STEP 6 — NORMALISE<br/>Map tags to canonical concepts<br/>Align fiscal years<br/>Reconcile statements<br/>Flag anomalies] --> S8

    S8[STEP 7 — COMPUTE<br/>~200 metrics across the horizon<br/>Sector-routed<br/>Quality scores] --> S9

    S9[STEP 8 — UNDERSTAND<br/>What the business does<br/>Segments, customers, moat hypothesis<br/>Grounded in filing text] --> S10

    S10[STEP 9 — HISTORY<br/>Financial history + corporate timeline<br/>How it behaved through each cycle] --> S11

    S11[STEP 10 — UNDERWRITE<br/>Checklist, thesis, valuation<br/>Pre-committed sell rules] --> S12

    S12[STEP 11 — WATCH<br/>Re-fetch on new filing<br/>Thesis-break alerts only]
```

**Time expectation per company:** Steps 1–8 run in 30 seconds to 8 minutes depending on horizon and how much archive parsing is needed. Steps 9–11 are you, over days.

---

# 3. THE HONEST DATA-AVAILABILITY MAP

This is the most important section in the document. **Read it before you pick a horizon.**

## 3.1 The four eras of US financial data

Working backwards from today (2026):

| Era | Years | What exists | Effort | Cost |
|---|---|---|---|---|
| **Era 1 — Structured** | ~2009 → today (17 yrs) | SEC XBRL: machine-readable, tagged, complete. Every statement line item available via API | Trivial — one API call | **Free** |
| **Era 2 — Digital text** | ~1996 → 2009 (13 yrs) | Full filings on EDGAR as HTML/text. Statements are real, but as **untagged tables in documents** | Parsing required; LLM extraction works well | Free data, ~$0.10–0.50/yr of extraction |
| **Era 3 — Early EDGAR** | ~1993 → 1996 (3 yrs) | Partial. Electronic filing was phased in; many companies have some filings, many have none | Same as Era 2, but expect gaps | Free, incomplete |
| **Era 4 — Pre-EDGAR** | before ~1993 | **Nothing on EDGAR. The wall.** Data exists only in: commercial databases (Compustat), company IR archives, Mergent/Moody's manuals, library microfiche, printed annual reports | Manual sourcing + upload | Vendor cost or your time |

## 3.2 What this means for each horizon you can select

| Your selection | Reaches back to | Realistic outcome |
|---|---|---|
| **10 years** | 2016 | ✅ **Complete and effortless.** Fully structured, free, seconds to fetch |
| **20 years** | 2006 | ✅ **Very good.** 2009–2026 structured; 2006–2009 via document parsing. Expect near-complete |
| **30 years** | 1996 | ⚠️ **Achievable with work.** 1996–2009 all needs parsing. Quality varies by filer. Expect 85–95% completeness |
| **40 years** | 1986 | 🔴 **Not available from any free source.** Requires vendor data or manual archive upload (FR-09). The system will tell you exactly which years it cannot get |
| **Max** | Company's first filing | System reports the true earliest available date per company |

## 3.3 How the system handles the 40-year request

It does **not** refuse, and it does **not** pretend. It does three things:

1. **Tells you the wall's location for this specific company.** "Ford: EDGAR filings begin 1993-12-31. Years 1986–1993 unavailable from EDGAR."
2. **Offers the paths that do work:**
   - **Archive Upload (FR-09)** — you supply a PDF/scan of an old annual report (company IR sites often host 30+ years; university libraries hold the rest). The system extracts the statements, tags them `source=manual_archive`, and flags confidence. This is the digital equivalent of Buffett reading Moody's manuals, and it's genuinely how you get to 40 years.
   - **Commercial vendor (FR-10)** — an optional adapter for a paid source with pre-1993 coverage, if you ever decide the cost is worth it.
   - **Partial-history mode** — proceed with what exists, with the gap permanently visible on every chart and never silently averaged over.
3. **Marks the gap forever.** Charts show a hatched region. Metrics computed across a gap are flagged. No 40-year CAGR is ever computed from 32 years of data without a warning.

> **My honest recommendation:** 30 years is the practical maximum for automated research, and it's enough — it covers the dot-com bust, 2008, and COVID, which is what you actually need to judge durability. Reserve the 40-year manual effort for the two or three companies where it genuinely matters.

## 3.4 Data grain: annual

**Annual figures are the analytical grain of this system.** Every metric, chart, rule-pack evaluation and history view is built on fiscal-year data.

**Why:** a 30-year horizon is 30 annual data points versus 120 quarterly ones, and the extra 90 add noise rather than insight. Quarterly results are precisely what the research identifies as the institutional failure mode — Akre's point that Wall Street's "beat or miss by a penny" obsession creates opportunity rather than information. Annual data is also far cleaner: audited rather than reviewed, consistently presented in 10-Ks, and much more reliably extractable from pre-2009 documents where the parsing work lives.

**The one exception — keeping "latest" actually latest.** Your requirement that the system always reflect the most recent available data means annual-only would leave figures up to 15 months stale. So:

| Data | Grain | Purpose |
|---|---|---|
| Full horizon (10–40 yrs) | **Annual only** | All analysis, metrics, charts, history, rule packs |
| Most recent 8 quarters | Quarterly | TTM computation only, so current-year metrics and valuation are up to date |

Quarterly data is never charted across the horizon, never used in CAGRs or durability tests, and never shown as a trend. It exists solely so that "current ROIC" means current. TTM figures are labelled as such wherever they appear alongside audited annual figures.

## 3.5 OTC and pink-sheet companies

**Searchable and analysable — with absence made loud.**

Many OTC companies file with the SEC and are perfectly researchable. Others file irregularly, file under Regulation A, or don't file at all. Rather than excluding the whole category (which would remove exactly the under-covered corner where a solo investor has the most edge), the system includes them and makes data gaps impossible to miss.

**Escalating visibility of absence:**

| Level | Where | Treatment |
|---|---|---|
| 1 | Search result | Exchange shown as `OTC`/`Pink`; amber badge if filing history is sparse or stale |
| 2 | Entity confirmation | Explicit notice: filing regularity, last filing date, whether the company is a current SEC reporter |
| 3 | Availability report | Missing years listed individually, not summarised. Expected completeness stated per era |
| 4 | Every chart | Gaps hatched, never bridged or interpolated |
| 5 | Every metric | Metrics spanning a gap flagged; multi-year figures (CAGRs, sustained-ROIC tests) marked as computed over fewer years than requested, with the actual count shown |
| 6 | Rule packs | Criteria requiring N years of history report `insufficient history` rather than pass or fail |

**Hard rule:** a criterion that cannot be evaluated **never** counts as a pass. Sparse-history companies will fail more investor tests than well-documented ones — that asymmetry is correct and deliberate.

Additional OTC-specific flags surfaced automatically: shell-company indicators, going-concern opinions, delinquent-filer status, auditor changes, and reverse-split history.

---

# 4. FEATURE SPECIFICATIONS

## 4.1 Feature summary

| ID | Feature | Phase | Priority |
|---|---|---|---|
| FR-01 | Company search | P0 | Must |
| FR-02 | Entity resolution & disambiguation | P0 | Must |
| FR-03 | Horizon selector | P0 | Must |
| FR-04 | Data availability assessment | P0 | Must |
| FR-05 | Acquisition planner & progress | P0 | Must |
| FR-06 | Era 1 ingest (XBRL, 2009+) | P0 | Must |
| FR-07 | Era 2/3 ingest (document parsing, 1993–2009) | P1 | Must |
| FR-08 | Normalisation & reconciliation | P0 | Must |
| FR-09 | Archive upload (pre-1993 / any gap) | P2 | Should |
| FR-10 | Commercial vendor adapter | P3 | Could |
| FR-11 | Metric computation engine | P0 | Must |
| FR-12 | Sector routing | P1 | Must |
| FR-13 | Quality & forensic scores | P1 | Must |
| FR-14 | Business understanding module | P1 | Must |
| FR-15 | Corporate timeline | P1 | Should |
| FR-16 | Financial history view | P0 | Must |
| FR-17 | Cycle behaviour analysis | P2 | Should |
| FR-18 | Investor rule-pack evaluation | P1 | Must |
| FR-19 | Valuation workbench | P2 | Should |
| FR-20 | Underwriting checklist | P2 | Must |
| FR-21 | Thesis journal & sell rules | P2 | Must |
| FR-22 | Refresh & monitoring | P2 | Should |
| FR-23 | Multi-company screening (bolt-on) | P3 | Could |
| FR-24 | Export & reporting | P3 | Could |

---

## FR-01 — Company Search

**What:** A single search box that accepts anything you'd plausibly type.

**Accepts:** ticker (`AAPL`), company name (`Apple`), partial name (`nebraska furn`), CIK (`0000320193`), former name (`Google` → Alphabet), misspelling (`micorsoft`).

**Behaviour:**
- Results appear as you type (debounced 200ms), ranked by relevance.
- Each result shows: name, primary ticker, exchange, sector, **listing status** (active / delisted YYYY), and a data-depth badge (`XBRL from 2009 · filings from 1994`).
- Delisted and acquired companies **are searchable** — studying failures matters as much as studying survivors.
- **OTC and pink-sheet companies are searchable**, badged by exchange, with an amber flag when filing history is sparse, stale, or the company is a delinquent filer (§3.5).
- Recent searches persist.

**Acceptance criteria:**
- [ ] Searching any of the above input types returns the correct company in the top 3 results
- [ ] Response < 300ms
- [ ] A delisted company (e.g. a 2015 acquisition) is findable and clearly labelled
- [ ] An OTC company with irregular filings is findable and carries a visible data-quality flag before you open it
- [ ] Companies with no EDGAR presence return "not found" with an explanation, not an empty screen

**Data source:** SEC `company_tickers.json` + `submissions` API, synced weekly into a local index. Search runs locally (Postgres full-text + trigram similarity) — no network round-trip per keystroke.

---

## FR-02 — Entity Resolution & Disambiguation

**What:** Confirm you're looking at the right legal entity before spending minutes fetching data.

**Handles:**
- **Multiple share classes** (BRK.A / BRK.B, GOOG / GOOGL) — one company, one CIK, multiple listings
- **Former names** — the CIK persists through renames; show the full name history
- **Predecessor entities** — reorganisations and re-incorporations that changed the CIK
- **Spin-off lineage** — "this entity was spun off from X in 2013; history before that date belongs to the parent"
- **Ambiguity** — two companies with similar names → forced disambiguation screen

**Output:** a confirmed `EntityContext` — CIK, canonical name, name history, listings, sector/SIC, fiscal year end, first and last filing dates, corporate-action lineage.

**Acceptance criteria:**
- [ ] Searching a former name resolves to the current entity, showing the rename with its date
- [ ] Share classes are shown as one company, not duplicates
- [ ] A spin-off shows its lineage and a clear note about pre-spin history
- [ ] Ambiguous searches never silently pick one

---

## FR-03 — Horizon Selector

**What:** Choose how far back to go, before acquisition starts.

**Options:** `10` · `20` · `30` · `40` · `Max available` · `Custom range`

**Behaviour:**
- Default: 20 years.
- Selecting a horizon **immediately** triggers FR-04 (availability assessment) — you see feasibility before committing.
- Each option displays inline feasibility for *this specific company*: e.g. "30 years — 1996 to 2026 · 22 yrs automated, 8 yrs need parsing (~4 min)".
- 40 years shows an explicit warning if the company's filings don't reach back that far.
- The horizon is stored with the analysis and can be extended later without re-fetching what you already have.

**Acceptance criteria:**
- [ ] Changing the horizon updates the availability report within 2s
- [ ] Selecting a horizon deeper than the company's history shows the true earliest date and does not error
- [ ] Extending the horizon later fetches only the missing years

---

## FR-04 — Data Availability Assessment ★

**What:** *Before fetching anything*, the system reports precisely what it can and cannot get. This is the feature that makes the product trustworthy.

**Process:**
1. Query the company's full filing index from EDGAR `submissions`
2. Determine: first filing date, first XBRL filing date, filing types present per year, gaps
3. Check local cache for already-acquired data
4. Produce an **Availability Report**

**Output — a per-year timeline:**

| Years | Source | Method | Completeness | Time | Cost |
|---|---|---|---|---|---|
| 2009–2026 | SEC XBRL | Automated | ✅ Complete | ~10s | Free |
| 2001–2009 | EDGAR documents | Parse + extract | ⚠️ Expected 90% | ~3 min | ~$0.60 |
| 1996–2001 | EDGAR documents | Parse + extract | ⚠️ Expected 75% | ~2 min | ~$0.40 |
| 1994–1996 | EDGAR partial | Parse + extract | 🔶 Fragmentary | ~1 min | ~$0.15 |
| 1986–1994 | **Unavailable** | Archive upload only | 🔴 None | — | Manual |

Plus a plain-English summary: *"I can build a complete picture back to 2001 and a good one back to 1996. Years before 1994 aren't on EDGAR for this company — you'd need to upload annual reports."*

**Acceptance criteria:**
- [ ] Report generates in < 3s using only index metadata (no document fetching)
- [ ] Gaps are stated explicitly, never omitted
- [ ] For irregular filers, missing years are listed **individually**, not summarised as a range
- [ ] Cost and time estimates are within ±50% of actual
- [ ] Already-cached years are shown as such and are not re-fetched

---

## FR-05 — Acquisition Planner & Progress

**What:** Execute the approved plan with visible progress and honest failure reporting.

**Behaviour:**
- Ordered execution: cheapest and most reliable sources first (XBRL → documents → archive)
- Live progress per era: `2009–2026 ✅ · 2001–2009 ⏳ 6/8 years · 1996–2001 ⏸ queued`
- **Partial success is success** — a failed year is logged and marked, it does not abort the run
- Resumable: closing the app and returning continues where it stopped
- Rate limiting: hard ceiling of 8 requests/second to SEC with a declared User-Agent; exponential backoff on 429/503
- Every fetch is logged: URL, timestamp, status, bytes, accession

**Acceptance criteria:**
- [ ] A failed year does not abort the acquisition
- [ ] Progress updates at least every 2s
- [ ] Interrupted runs resume without duplicating work
- [ ] SEC rate limits are never exceeded, verified by log audit
- [ ] A completion summary states exactly which years succeeded, partially succeeded, and failed, with reasons

---

## FR-06 — Era 1 Ingest: XBRL (2009 → today)

**What:** Fetch structured financial facts for the modern era.

**Endpoint:** `https://data.sec.gov/api/xbrl/companyfacts/CIK##########.json`

**Extracts:** every tagged fact — value, unit, period start/end, fiscal year/period, form type, **filed date**, accession number.

**Critical:** store the `filed` date on every fact. Restatements arrive as additional facts, never overwrites. This preserves both "latest known" and "as it appeared then" views at negligible cost, and is impossible to retrofit later.

**Acceptance criteria:**
- [ ] All available **annual** periods captured across the full horizon
- [ ] Most recent 8 quarters captured for TTM only, and stored distinguishably from annual data (§3.4)
- [ ] Amended filings (10-K/A) captured and linked to what they amend
- [ ] Custom extension tags logged rather than dropped
- [ ] One API call per company (not per year)

---

## FR-07 — Era 2/3 Ingest: Document Parsing (1993 → 2009)

**What:** Turn pre-XBRL filings into structured financial data. This is the feature that makes 20–30 year horizons real.

**Process:**
1. Locate 10-K filings for the target years via the EDGAR filing index
2. Fetch the primary document; cache permanently by accession (a filing never changes)
3. Locate the financial statements section (Item 8) using structural heuristics
4. Extract the three statements — table structure parsing first, LLM extraction as the fallback and for validation
5. Map extracted line items to canonical concepts
6. **Validate:** does the balance sheet balance? Do subtotals sum? Does the prior-year column match the previously-extracted year?
7. Store with `source=edgar_document`, `confidence` score, and a link to the source text

**The overlap check (important):** filings report the prior year as a comparative column. The system extracts both, so most years get **two independent extractions**. Agreement raises confidence; disagreement is flagged for your review. This is a strong, cheap accuracy check.

**Acceptance criteria:**
- [ ] Correctly extracts the three statements from ≥ 85% of 1996–2009 10-Ks in a 30-filing test set
- [ ] Balance sheet reconciliation runs on every extraction; failures flagged not stored silently
- [ ] Cross-year overlap disagreements are surfaced in the UI
- [ ] Every extracted figure links to its source text
- [ ] Extraction is cached by accession — never re-run for the same filing

---

## FR-08 — Normalisation & Reconciliation

**What:** Turn heterogeneous inputs into one consistent 10–40 year series.

**Handles:** tag/label mapping to ~150 canonical concepts · fiscal year alignment (a January FY-end company aligned against a December one) · **restatements** (both versions kept) · **share splits** (all per-share history adjusted, adjustment factors recorded) · currency · accounting-standard changes over time (e.g. lease capitalisation post-2019 — flagged, not silently retro-fitted) · segment restructuring

**Reconciliation checks (every period):**
- Assets = Liabilities + Equity
- Cash flow statement ties to the balance-sheet change in cash
- Revenue − COGS = Gross profit
- Net income on the income statement = the starting line of the cash flow statement
- Year-over-year continuity (prior-year comparatives match previously stored values)

**Failures are flagged and shown, never auto-corrected.**

**Acceptance criteria:**
- [ ] A company with a fiscal year change is handled without duplicated or missing periods
- [ ] Per-share metrics are split-adjusted across the full history
- [ ] Every reconciliation failure appears in the UI with its detail
- [ ] Accounting-standard breaks are annotated on charts

---

## FR-09 — Archive Upload (the path to 40 years) ★

**What:** Upload historical annual reports the system can't fetch, and have them extracted into the same structured store.

**Accepts:** PDF (digital or scanned), images, HTML, manual entry form.

**Process:**
1. You upload a document and tag it with company + fiscal year
2. OCR if needed
3. LLM extraction into structured statements, with page citations
4. **You review and confirm** in a side-by-side view — extracted values beside the source page
5. Stored with `source=manual_archive`, `confidence=user_verified`

**Why this matters:** company IR sites frequently host annual reports back to the 1990s; some to the 1980s. University and public libraries hold Moody's/Mergent manuals and microfiche. For the two or three companies where 40 years genuinely matters, this is the realistic path — and it is exactly the work Buffett did by hand.

**Acceptance criteria:**
- [ ] A scanned 1988 annual report PDF produces reviewable extracted statements
- [ ] Manual-source data is visually distinguished everywhere it appears
- [ ] You can correct any extracted value; corrections are logged with timestamp
- [ ] Manually-sourced years participate in all metric calculations, with their flag preserved

---

## FR-10 — Commercial Vendor Adapter

**What:** An optional adapter for a paid fundamentals source, behind the same interface as every other source.

**Design requirement:** slots in as one adapter file. No core logic changes. If you never subscribe, nothing in the system notices. Verify coverage and pricing at the time you consider it — both move.

---

## FR-11 — Metric Computation Engine

**What:** Compute every metric from the research across the full acquired horizon.

**Categories:** profitability & returns (ROE, ROA, ROIC, ROCE, ROIIC, margins, gross profitability) · cash flow (**owner earnings**, FCF, FCF conversion, maintenance vs growth capex, accruals, cash conversion cycle) · balance sheet (leverage, coverage, liquidity, NCAV, tangible book) · valuation (P/E, P/B, EV/EBIT, EV/FCF, FCF yield, earnings yield, Graham Number, PEG) · growth & consistency (CAGRs, per-share growth, share count, earnings stability, one-dollar test) · capital allocation (where every dollar went, buyback discipline, reinvestment rate)

**Architecture:** each metric is a **self-contained, versioned definition file** declaring its id, version, formula, required inputs, unit, sector applicability, source citation, and threshold status (*verified / inferred / folklore* — carried through from the research). Adding a metric means adding a file. It cannot alter any existing metric.

**Rules:**
- Missing input → return null. **Never estimate silently.**
- Every computed value stores the exact facts that produced it (audit trail)
- Metrics spanning a data gap are flagged
- All values recomputable from raw facts + code version

**Acceptance criteria:**
- [ ] Metrics compute across the full horizon including manually-sourced years
- [ ] Hovering any number reveals its inputs and source filings
- [ ] Adding a new metric changes zero existing values (proven by the golden-master suite, §9)
- [ ] Metrics inapplicable to the sector show "n/a for sector," not a wrong number
- [ ] Multi-year metrics computed over an incomplete span display the actual year count used, never the requested one

---

## FR-12 — Sector Routing

**What:** Different business types get different metrics. Applying EV/EBITDA to a bank produces confident nonsense.

| Sector | Suppressed | Substituted |
|---|---|---|
| Banks | EV, ROIC, EV/EBITDA, FCF | ROE, ROA, NIM, efficiency ratio, NPLs, CET1, P/TB |
| Insurers | EV, ROIC | Combined ratio, float & cost of float, reserve development, BVPS growth |
| REITs | EPS, P/E, EBITDA | FFO, AFFO, P/FFO, NAV, occupancy, WALT, LTV, AFFO payout |
| Utilities | Standard growth metrics | Rate base growth, allowed ROE, regulatory context |
| Biotech (pre-revenue) | Earnings metrics | Cash runway, burn rate, pipeline stage |
| Cyclicals | Point-in-time P/E | Normalised/mid-cycle earnings, Shiller-style averages |

Sector is auto-assigned from SIC code with manual override.

**Acceptance criteria:**
- [ ] A bank never displays EV/EBITDA
- [ ] A REIT displays FFO/AFFO prominently and P/E de-emphasised with an explanation
- [ ] Manual sector override persists and re-routes metrics

---

## FR-13 — Quality & Forensic Scores

**Computed across every available year, not just the latest:**
Piotroski F-Score (9 components) · Altman Z-Score (with the correct variant per sector; never for financials) · Beneish M-Score (8-variable) · Greenblatt rank inputs · accruals ratio · earnings stability count

**Forensic red-flag panel:** receivables growing faster than sales · inventory growing faster than sales (Lynch's explicit test) · CFO persistently below net income · rising SBC · widening GAAP/non-GAAP gap · frequent "one-time" charges · auditor changes · restatement history · goodwill accumulation from serial acquisitions

**Acceptance criteria:**
- [ ] Scores shown as time series, not single values — the trend is the signal
- [ ] Each component of each score is individually inspectable
- [ ] Scores unavailable for a sector are suppressed with an explanation

---

## FR-14 — Business Understanding Module ★

**What:** Answers "what does this company actually do?" — grounded in the filings.

**Produces:**

| Output | Source |
|---|---|
| What it sells, in plain English | 10-K Item 1 |
| How it makes money (revenue model, unit economics) | Item 1 + MD&A |
| Who the customers are, and concentration risk | Item 1 + concentration disclosures |
| Revenue & operating income by segment | Segment footnote (ASC 280) |
| Revenue by geography | Segment footnote |
| Moat hypothesis + which of the five sources | Item 1 + Item 1A + margin history |
| What would kill it (inversion) | Item 1A Risk Factors |
| Two-minute story (~150 words) | Synthesis |
| Lynch category assignment | Growth + margins + sector data |
| **How the business description changed over time** | Item 1 across multiple years |

**That last row is distinctive and valuable:** comparing Item 1 from 1998, 2008, 2018 and 2026 shows you how the business *actually evolved* — the diversifications, the abandoned segments, the language shifts. This is a fast, honest read on strategic drift and "diworseification."

**Grounding rules (non-negotiable):**
- Every substantive claim carries a verbatim filing excerpt and its location
- Claims without citations are rejected, not displayed
- **The LLM never computes a financial figure** — all numbers are injected from FR-11
- Permanent label: *"A generated map of the filing. Read Item 1 before you buy."*
- Cached by accession — generated once per filing, ever

**Acceptance criteria:**
- [ ] Every claim has a clickable citation to filing text
- [ ] No number in the profile originates from the LLM
- [ ] Multi-year comparison highlights material changes in business description
- [ ] Regenerating produces the same result for the same filing (cached)

---

## FR-15 — Corporate Timeline ★

**What:** The company's story as events, built automatically from filings. This is a direct answer to *"so I got idea what is history of company."*

**Events detected:**

| Event | Source |
|---|---|
| First public filing / IPO | Filing index |
| Name changes | Entity history |
| Acquisitions & divestitures | 8-K Item 2.01, Item 1 changes, goodwill movements |
| Spin-offs | Form 10, 8-K |
| Auditor changes | 8-K Item 4.01 |
| Restatements | 10-K/A, Item 4.02 |
| CEO/CFO changes | 8-K Item 5.02 |
| Bankruptcy / restructuring | 8-K Item 1.03 |
| Dividend initiation, increases, cuts, suspensions | Cash flow + 8-K |
| Buyback programme announcements | 8-K, share count |
| Major debt issuance | Balance sheet + 8-K |
| Segment restructuring | Segment footnote changes |
| Accounting standard adoptions | Footnotes |
| Delisting / acquisition | Form 25, Form 15 |

**Presentation:** a horizontal timeline across the full horizon, overlaid on the price and revenue lines, with recession bands (2001, 2008–09, 2020) shaded. Click any event → the source filing.

**Why this matters:** it lets you see at a glance whether this management team compounded steadily or lurched between strategies — precisely the "institutional imperative" and capital-allocation quality the research says separates great from mediocre.

**Acceptance criteria:**
- [ ] Timeline spans the full acquired horizon
- [ ] Every event links to its source filing
- [ ] Recession periods are shaded
- [ ] Detected events are ≥ 90% accurate on a 10-company test set

---

## FR-16 — Financial History View

**What:** The 10–40 year financial grid. The core analytical surface.

**Layout:** rows = line items, columns = years (most recent left), horizontally scrollable and virtualised.

**View toggles:** as reported · normalised · **per share** · % of revenue (common-size) · YoY change · CAGR summary column

**Statements:** income statement · balance sheet · cash flow · **all three combined into a single "durability" view** with the key derived metrics

**Visual grammar:** data gaps hatched, never zero · manually-sourced years marked · restated figures flagged with both values available · accounting-standard breaks annotated · recessions shaded

**The durability strip (signature component):** aligned sparklines across the full history — ROIC, gross margin, FCF conversion, share count, net debt, revenue. One glance answers "durable business, or a good three years?" This single component does more analytical work than any table on the page.

**Acceptance criteria:**
- [ ] 40 columns × 80 rows renders in < 1.5s
- [ ] Every cell hover shows source filing, filed date, and provenance
- [ ] Gaps are visually unmistakable
- [ ] Export to CSV/Excel preserves provenance flags

---

## FR-17 — Cycle Behaviour Analysis

**What:** How did this business behave when things got bad? The question a 30-year history exists to answer.

**For each recession in the horizon (2001, 2008–09, 2020) and for company-specific stress periods:**
- Revenue peak-to-trough decline
- Margin compression and recovery time
- Did it stay FCF positive?
- Did debt rise? Was equity issued at depressed prices?
- Was the dividend maintained, cut, or suspended?
- Did it buy back stock at the bottom (excellent) or at the top (poor)?
- Time to recover prior peak earnings

**Output:** a comparison table across downturns, plus a plain-English summary.

**Acceptance criteria:**
- [ ] Automatically identifies recession windows within the horizon
- [ ] Flags company-specific stress periods (revenue decline > 15%)
- [ ] Only computed when the horizon actually covers the period

---

## FR-18 — Investor Rule-Pack Evaluation

**What:** Run this company against each investor's criteria — as *evaluation*, not screening.

**Packs:** Graham Defensive (7 criteria) · Graham Enterprising · Graham 1976 Simplified · Graham Net-Net · Buffett Quality · Munger/Terry Smith Quality · Lynch (by category) · Greenblatt Magic Formula · Akre Three-Legged Stool · Mayer SQGLP · Piotroski / Altman / Beneish

**Presentation:** a card per investor showing pass/fail per criterion with the actual value, the threshold, **the threshold's provenance status (verified / inferred / folklore)**, and the source citation. Plus: *"Would have passed Graham's defensive criteria in 12 of the last 20 years"* — historical pass/fail across the horizon, which is far more informative than a single snapshot.

**Each pack is a declarative config file.** Editing one cannot affect another. Adding one is adding a file.

**Acceptance criteria:**
- [ ] Each criterion shows value, threshold, verdict, and source citation
- [ ] Historical pass/fail computed across the full horizon
- [ ] Threshold provenance visible on every criterion
- [ ] Criteria that cannot be evaluated report `insufficient history` and **never** count as a pass (§3.5)
- [ ] Sector-inapplicable packs are suppressed with an explanation

---

## FR-19 — Valuation Workbench

**Includes:** owner earnings (with explicit maintenance-capex method selection — Greenwald PP&E/sales or your own) · DCF with the long-bond rate as the discount yardstick per Buffett's stated approach · **reverse DCF** (what growth is the current price implying?) · Greenwald EPV · Graham Number · multiples against the company's own 20-year history rather than peers

**Design rule:** every assumption is explicit and yours. The system supplies defaults and shows historical base rates beside each input — including the ROIC fade warning where relevant. No auto-generated "fair value."

---

## FR-20 — Underwriting Checklist

Staged gates you cannot skip:
1. **Circle of competence** — explain this business in one paragraph. Blank = stop.
2. **Quantitative gates** — pre-filled from metrics, you confirm or override with a reason
3. **Moat & fade** — why does ROIC fade *slowly* here? (required)
4. **Inversion** — three ways this dies (required)
5. **Management & capital allocation** — insider ownership, one-dollar test, buyback discipline
6. **Valuation & margin of safety** — your number, your method
7. **Pre-committed sell criteria** — required, frozen on save

---

## FR-21 — Thesis Journal & Sell Rules

Frozen theses (immutable once saved, amendments append). Pre-committed sell criteria evaluated automatically. Full decision log — **including every "too hard" rejection**, so you can later audit your errors of omission. Annual forced re-underwrite.

---

## FR-22 — Refresh & Monitoring

Checks for new filings on companies you've researched. Incremental fetch (new filing only). Alerts on **thesis breaks only** — ROIC declining 2+ years, margin compression, share count rising, debt rising, auditor change, restatement, insider selling cluster. **Never price alerts.** A bad quarter with the thesis intact is explicitly labelled as not a sell signal.

---

## FR-23 — Multi-Company Screening (bolt-on, P3)

Once single-company research works, add batch screening as a *feature* — run the rule packs across a cached universe to generate candidates that then flow into the same research loop. Deliberately last: it is the PID's model, added only once the deep-research core is proven.

---

## FR-24 — Export & Reporting

Company research report (PDF/Markdown) with all provenance · financial data to Excel/CSV · thesis and checklist export · full data export (it's your data)

---

# 5. DATA SOURCE SPECIFICATION

| Source | Endpoint / method | Covers | Auth | Limits | Cost |
|---|---|---|---|---|---|
| SEC company tickers | `sec.gov/files/company_tickers.json` | Universe index | None | Fair use | Free |
| SEC submissions | `data.sec.gov/submissions/CIK##########.json` | Filing index, entity metadata, former names | None | 10 req/s | Free |
| SEC companyfacts | `data.sec.gov/api/xbrl/companyfacts/CIK##########.json` | All XBRL facts, 2009+ | None | 10 req/s | Free |
| SEC filing documents | `sec.gov/Archives/edgar/data/{cik}/{accession}/` | Raw filings 1993+ | None | 10 req/s | Free |
| SEC full-text search | `efts.sec.gov/LATEST/search-index?q=` | Text search 2001+ | None | Fair use | Free |
| Price history | Stooq (free) or Tiingo (paid) | Daily prices, decades | Key (Tiingo) | Per plan | $0–40/mo |
| LLM extraction | Anthropic API | Document → structured data | Key | Per plan | Usage-based |
| Archive upload | User-supplied | Pre-1993 / any gap | — | — | Your time |
| Commercial vendor | Optional adapter | Pre-1993 structured | Key | Per plan | Verify at purchase |

**SEC compliance (mandatory):** declared `User-Agent` header containing a real name and email · maximum 10 requests/second (system enforces 8) · exponential backoff on 429/503 · all responses cached to avoid refetching. These are the SEC's published fair-access conditions and are non-negotiable.

---

# 6. COMPANY HISTORY OUTPUT

Bringing FR-15, FR-16 and FR-17 together — this is what "the history of the company" looks like on screen:

**1. The narrative header** — what this company is today, in three sentences, generated from the latest 10-K with citations.

**2. The timeline** — events across the horizon, overlaid on revenue and price, with recessions shaded.

**3. The durability strip** — aligned sparklines for ROIC, gross margin, FCF conversion, share count, net debt, revenue across the entire period.

**4. The eras narrative** — the horizon segmented into distinct chapters, detected from inflections in growth, margin, and capital structure. For example: *"1996–2001: rapid organic growth, 22% revenue CAGR, ROIC above 20% throughout. 2001–2004: acquisition phase, 11 deals, goodwill from $200M to $2.1B, ROIC halved to 9%. 2004–2012: digestion and deleveraging..."*

**5. The stress record** — how it behaved in each downturn (FR-17).

**6. The capital allocation ledger** — every dollar of cumulative operating cash flow over the horizon, and where it went: capex, acquisitions, buybacks, dividends, debt repayment. With the one-dollar test applied.

**7. The strategic drift check** — Item 1 business descriptions compared across the decades.

Together these answer, in about ten minutes of reading, what would otherwise take a week: *what is this business, has it always been this business, and has it been good at being it?*

---

# 7. UI SCREENS

| Screen | Purpose |
|---|---|
| **S1 — Search** | Near-empty screen, single search box. Recent searches, watchlist below |
| **S2 — Entity confirmation** | Confirm the company, see name history, listings, lineage. Skipped when unambiguous |
| **S3 — Horizon & availability** | Horizon selector + the availability report. The trust-building moment |
| **S4 — Acquisition progress** | Live progress per era. Interesting facts about the company shown while waiting |
| **S5 — Company workspace** | The main surface. Tabs: **Story · History · Financials · Quality · Capital Allocation · Valuation · Red Flags · Investor Tests · Filings · My Notes** |
| **S6 — Underwriting** | The staged checklist |
| **S7 — Journal** | Theses, decisions, positions, monitoring |
| **S8 — Data health** | Reconciliation results, extraction confidence, gaps, refetch controls |

**Design principles:** information density with strong typographic hierarchy · progressive disclosure — always three clicks to the source document · provenance on hover for every number · never colour alone (icon + label always) · keyboard-first (`⌘K` palette, `/` search) · honest gaps (`—` with a reason, never `0`) · time series get the visual weight, because durability over decades *is* the methodology

---

# 8. NON-FUNCTIONAL REQUIREMENTS

| Requirement | Target |
|---|---|
| Search response | < 300ms |
| Availability report | < 3s |
| 10-year acquisition | < 30s |
| 30-year acquisition | < 8 min |
| Financial grid render (40×80) | < 1.5s |
| Metric recompute (one company) | < 5s |
| Offline capability | Full analysis of already-acquired companies works offline |
| Data durability | Local Postgres, scriptable backup, full export |
| Storage per company | ~5–50 MB depending on horizon |
| Concurrency | Single user; acquisitions may run in background while you research another company |

**Stack:** Python 3.12 + FastAPI · PostgreSQL 16 · Next.js 15 + TypeScript + Tailwind + shadcn/ui · TanStack Table · ECharts + uPlot · Docker Compose, local-first · Claude API for extraction

---

# 9. MODULARITY RULES

Your requirement that new features never break existing ones. These seven rules do the work:

| # | Rule | Prevents |
|---|---|---|
| **M1** | **Immutable raw layer** — fetched data is append-only; everything downstream is derived and recomputable | Unfixable corruption. A bug fix is a re-run, not surgery |
| **M2** | **Ports & adapters** — every source behind an interface; core never imports a vendor SDK | Swapping or adding a source touches one file |
| **M3** | **Metrics are data** — one self-describing versioned file per metric | Adding ROIIC cannot change ROIC |
| **M4** | **Rule packs are YAML** — one file per investor | Editing Lynch cannot break Graham |
| **M5** | **Golden-master tests** — frozen fixture companies with pinned expected values; CI fails if any existing value moves | **The single most important safeguard.** Makes "did I break something?" a machine question |
| **M6** | **Additive-only migrations** (Alembic) | Old code keeps working while new ships |
| **M7** | **Feature flags per module** | Half-finished work never blocks working features |

**Adding a new feature, concretely:**

| Adding... | You create | You never touch |
|---|---|---|
| A metric | `metrics/definitions/<category>/<name>.py` | Any other metric, the engine, the UI |
| An investor's criteria | `rules/packs/<investor>.yaml` | Other packs, the rule engine |
| A data source | `adapters/<source>/` implementing the port | Normaliser, metrics, UI |
| A sector rule set | `sectors/<sector>.yaml` | Generic metrics |
| A UI panel | A component + a feature flag | Existing panels |

---

# 10. RELEASE PHASES

| Phase | Ships | Outcome |
|---|---|---|
| **P0 — Search & See** (wks 1–8) | FR-01–06, 08, 11, 16 | Search any company, get 10–17 years of structured financials with ~60 metrics and the durability strip. **Genuinely useful on its own** |
| **P1 — Deep & Understand** (wks 9–18) | FR-07, 12–15, 18 | 30-year horizons via document parsing, business understanding, sector routing, plus **FR-15 corporate timeline and FR-18 investor rule packs built in parallel** — both consume the same metric and filing inputs, so sequencing them separately would duplicate work |
| **P2 — Judge & Decide** (wks 19–28) | FR-09, 17, 19–22 | Archive upload for 40 years, cycle analysis, valuation, checklist, journal, monitoring |
| **P3 — Extend** (later) | FR-10, 23, 24 | Vendor adapter, batch screening, export |

**Gate between P1 and P2:** complete one full company analysis, end to end, using only this tool. If you haven't, don't start P2 — you'd be building features you don't yet know you need.

---

# 11. SUCCESS METRICS

| Metric | Target |
|---|---|
| Time from search to reading real financials | < 2 minutes for 10 years, < 10 for 30 |
| Data accuracy (spot-check vs source filings) | ≥ 99% for XBRL years, ≥ 95% for parsed years |
| Extraction success (1996–2009 10-Ks) | ≥ 85% fully parsed |
| Reconciliation pass rate | ≥ 95% of periods |
| Companies you fully analyse in year one | ≥ 15 |
| Time to complete one underwriting | < 6 hours (vs days by hand) |
| **Analyses completed vs features built** | **Should trend toward analysis** |

That last one is the real measure. The tool exists to be used.

---

# 12. OUT OF SCOPE

Non-US markets (Canadian TSX-only filers — no clean API; US-interlisted 40-F filers are included free) · **quarterly trend analysis across the horizon** (annual is the grain — see §3.4; quarterly exists only for TTM currency) · order execution · real-time prices · technical analysis · options/futures/crypto · multi-user, auth, or any hosted/shared deployment (changes the legal and data-licensing picture entirely) · automated buy/sell signals · analyst estimates or price targets

---

# 13. RISKS & OPEN QUESTIONS

| # | Risk | Mitigation |
|---|---|---|
| 1 | Document extraction less accurate than hoped for the 1990s | Cross-year overlap validation; reconciliation checks; confidence flags; manual correction path. Accept 85% and flag the rest |
| 2 | 40-year data genuinely unavailable for most companies | Stated honestly up front (§3); archive upload path; 30 years recommended as the practical maximum |
| 3 | LLM hallucination in extraction or profiles | Numbers never come from the LLM in the profile; extraction validated by reconciliation and overlap; citations mandatory |
| 4 | SEC blocks requests | 8 req/s ceiling, proper User-Agent, backoff, aggressive caching |
| 5 | Extraction costs escalate | Cached by accession forever; on-demand only; per-company cost shown before running |
| 6 | Over-trusting the assembled analysis | No buy signals; ROIC-fade warning on every high-ROIC company; underwriting gate mandatory |
| 7 | **Building instead of investing** | P1→P2 gate requires a completed real analysis. Monthly check: *"Have I analysed a business, or only refactored?"* |

**Resolved decisions:**

| # | Question | Decision |
|---|---|---|
| 1 | Data grain — annual or quarterly? | **Annual is the analytical grain** across the full horizon. Quarterly retained only for the most recent 8 quarters, solely to keep TTM figures current (see §3.4) |
| 2 | OTC / pink-sheet companies? | **Allowed and searchable**, with absent or incomplete data prominently highlighted at every level — search result, availability report, and every affected chart (see §3.5) |
| 3 | FR-15 timeline vs FR-18 rule packs — which first? | **Both, together, in P1.** They share the same metric and filing inputs, so building them in parallel costs little more than either alone |

---

# APPENDIX A — CORE DATA CONTRACTS

```python
@dataclass(frozen=True)
class EntityContext:
    cik: int
    canonical_name: str
    name_history: list[NameChange]
    listings: list[Listing]          # incl. share classes, delisting dates
    sic_code: str
    sector: str
    fiscal_year_end: str             # 'MMDD'
    first_filing_date: date
    last_filing_date: date
    first_xbrl_date: date | None
    lineage: list[CorporateAction]   # spin-offs, predecessors

@dataclass(frozen=True)
class AvailabilityReport:
    cik: int
    requested_from: date
    requested_to: date
    segments: list[AvailabilitySegment]
    earliest_possible: date
    gaps: list[DateRange]
    estimated_seconds: int
    estimated_cost_usd: float
    summary: str                     # plain-English, shown to the user

@dataclass(frozen=True)
class AvailabilitySegment:
    from_year: int
    to_year: int
    source: Source                   # XBRL | EDGAR_DOC | ARCHIVE | VENDOR | NONE
    method: str
    expected_completeness: float     # 0.0 – 1.0
    already_cached: bool

@dataclass(frozen=True)
class Fact:
    cik: int
    canonical_concept: str
    raw_tag: str
    value: Decimal | None
    unit: str
    period_start: date | None
    period_end: date
    fiscal_year: int
    fiscal_period: str
    filed_date: date                 # POINT-IN-TIME KEY — never omit
    accession: str | None
    source: Source
    confidence: float
    source_excerpt: str | None       # for document/archive extractions

# Every source implements exactly this. Adding a source = one new file.
class DataSourcePort(Protocol):
    def can_cover(self, entity: EntityContext, yr: DateRange) -> Coverage: ...
    def estimate(self, entity: EntityContext, yr: DateRange) -> Estimate: ...
    def fetch(self, entity: EntityContext, yr: DateRange) -> Iterator[Fact]: ...
```

---

*This document specifies a personal research tool. It produces no investment advice and no recommendations to buy or sell any security. Every investment decision, and its consequences, remains yours.*
