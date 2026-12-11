# Meridian — Formal Requirements & Architecture Document

**Status:** Living reference, consolidated from the full design/build history to date.
**Purpose:** (1) a complete, standalone record of every locked decision and validated
methodology; (2) the intended brief for the eventual Claude Code migration, so that
transition starts with full context rather than from zero.

**Owner:** Personal project — not affiliated with any firm or organization.

---

## 1. Product Vision

Meridian is a fundamental + technical screening and idea-generation tool for the Indian
equity market (plus Commodities, Currencies, Global Indices, and Crypto), built around one core
belief: **nothing ships without evidence.** Every scoring model, threshold, and signal in
this document was either backtested against 5 years of real price history or explicitly
rejected because it didn't hold up — including cases where the evidence contradicted the
person's own initial intuition, and one case where a bug in the backtest itself was
caught and corrected before being trusted (see §4.3).

The long-term goal is a self-updating, always-current production application. The
current state is a fully-featured but manually-operated prototype, built as a
single-file client-side artifact, with a clear, locked architecture for what production
looks like (§6–§8).

---

## 2. Current State — What Exists Today
*(This section last verified against a live run on 2026-09-16.)*

**Meridian is in production and runs itself.** The React app is deployed on Vercel
behind Supabase Auth, reads published screens from Postgres, and computes nothing. A
nightly GitHub Actions pipeline fetches prices for all 2,238 instruments, recomputes
every screen, republishes the workbook, prunes history past the retention window and
checks the database against its quota — unattended, on a schedule, with alerting on two
independent channels when it does not.

That was not true until 2026-09-16, and the distance is worth stating plainly because
the sections below were written before it: the nightly job was scheduled on 2026-09-11
and **failed on every one of its first four runs**. §11c–§11f record what was wrong and
what each defect had in common. As of the first green end-to-end run:

| | |
|---|---|
| Nightly pipeline | **Green since 2026-10-28**, the first since 2026-10-06. Mirror, egress gauge and placeholder count all fixed and verified in production (§11r); ASHIKA dropped (§11q) |
| Screens | All five asset classes, published same-day |
| Workbook | Same day, same rows, same window as the screens (§11d) |
| Database | ~208 MB of Supabase's 500 MB — ~42%, growing ~114 MB/year (2026-09-28) |
| Retention | 1,100 days, pruned nightly, so the table is flat rather than growing |
| Alerting | Built, verified, and **reaching nobody** — the two secrets have never been set, which is why §11l took a week to notice |
| Checks | 146 pipeline self-checks, 65 browser checks, all negative-tested |

The prototype this section used to describe — a single client-side artifact with
user-uploaded CSVs and no automation — is still in the repository as `meridian.jsx`,
and is still the reference the production UI was ported from (§6.2). It is no longer
what "Meridian" means.

### 2.1 Structure
**Five** top-level asset-class tabs (Currencies added 2026-09-05 — originally four), each
color-accented for quick visual orientation:

| Asset class | Sub-tabs | Data status |
|---|---|---|
| **Equities** | Stocks, Golden Breakout, Sectoral, Sectoral Breakout, Market Breadth | **2,138 stocks**, with 5-year price history backfilled for **2,089** of them (§9). 120 sectoral indices build from it |
| **Commodities** | Base data, Golden Breakout | **26 instruments**, real 5-year history, live and published nightly (§9) |
| **Currencies** | Base data, Golden Breakout | Real, verified universe (27 instruments, §9); accent teal (`#2DB9A3`), locked 2026-09-05 |
| **Global Indices** | Base data, Golden Breakout | **23 instruments**, real 5-year history, live and published nightly (§9) |
| **Crypto** | Base data, Golden Breakout | **24 instruments**, real 5-year history, live and published nightly — 3 corrected and 2 removed on 2026-09-09 after a verification pass (§9) |

Equities uses a specialized, fully-featured screen (watchlists, universe management,
alerts, fundamentals). Commodities/Currencies/Indices/Crypto share one **generic,
reusable** component pair (`GenericAssetScreen` for base data, `GenericGoldenBreakoutScreen`
for signals), driven by a config object — not four copy-pasted screens. This was a
deliberate architectural choice made once the shape of "N similar asset classes" became
concrete, specifically to avoid the maintenance burden of near-duplicate screens
drifting apart over time.

**Note on naming:** the project was originally named "Bharat Screener" during the
earliest pilot-build phase, before being renamed to "Meridian." Purely historical —
every reference in this document and the current codebase uses "Meridian."

### 2.2 The Excel Workbook — rebuilt 2026-09-07, now generated from the engine
From the very first architecture discussion, the build was explicitly scoped as a
**hybrid**: a computation engine feeding an interactive dashboard (the artifact,
covered above), *plus* a board-shareable static Excel workbook as a secondary output —
not a nice-to-have bolted on later.

**The workbook stays alive, but it no longer re-derives the model.** It is now generated
in two stages from the same engine the app runs, and published daily. What follows is
the new design; the original formula-driven workbook is recorded after it, because the
reason it was replaced is the substance of the decision.

#### 2.2.1 The rebuild (current)

**The decision, and why.** The old workbook computed the model in Excel formulas — every
cell live, no hardcoded results. That made it a *third implementation* of Meridian
alongside `meridian-engine.js` and `meridian_backtest.py`. §7.2 rejects duplicate
implementations on principle, and `verify_port` exists precisely because the two that
must exist will otherwise drift. A third one, written in a language with no tests and no
CI, was never going to hold. It did not: its financial-sector exemption enumerated 11
industries in an `OR()` formula while the engine enumerated 12, so it silently mis-scored
Bajaj Finserv, Aditya Birla Capital and Cholamandalam Financial Holdings — a wrong number
presented with the same authority as a right one.

So the rule is now: **model outputs are values produced by `meridian-engine.js`; formulas
are used only where they compute something the model does not define.** Cross-sheet
counts, distributions, and ratios between adjacent columns recalculate meaningfully and
*cannot* disagree with the model, because they are arithmetic over its output rather than
a restatement of it. Engine values are styled blue (the input convention); workbook
formulas are black. The Read Me sheet says all of this to the reader.

**Two-stage build.**
1. `node build_workbook.mjs` — imports the engine, computes every screen, emits
   `workbook-data.json` (~1.9 MB). ~40 s.
2. `python3 build_workbook.py` — formats that JSON into `meridian.xlsx` with openpyxl
   (~775 KB, 8 sheets). ~5 s.

The split exists so that stage 1 cannot be tempted into re-deriving anything: it has no
access to Excel, and stage 2 has no access to the model.

**Sheets — one per Meridian sub-tab, plus three supporting.**

| Sheet | Rows | Contents |
|---|---|---|
| Read Me | — | What this is, where the numbers come from, blue-vs-black, what is deliberately absent |
| Dashboard | — | Coverage, the Golden Breakout gate funnel, tier and RS distributions, latest breadth, industry summary. Entirely formulas |
| Golden Breakout | 12 | The day's qualifying stocks, ranked |
| Stocks | 2,138 | Every instrument, all technical and fundamental fields, gate columns tagged G1a–G5 |
| Sectoral | 120 | Synthetic equal-weight industry indices |
| Sectoral Breakout | 0 | Industry indices clearing the same five gates |
| Market Breadth | 500 | Participation history |
| Universe | 2,138 | The quarterly universe definition |

**The self-check.** The Dashboard rebuilds all five Golden Breakout gates with `COUNTIFS`
over the Stocks sheet's gate columns and compares the count against the screener's own
row count, printing `OK` or `MISMATCH`. This is the one place the workbook is *allowed*
to restate the model, because its entire purpose is to detect disagreement rather than to
produce a number anyone relies on. It currently reads OK (791 → 634 → 608 → 16 → 12,
against a screener output of 12).

**Sectoral Breakout is empty, and that is a real finding rather than a missing feed.** An
equal-weight index of many stocks moves far more smoothly than any of its constituents,
so its 50/200 DMA crossovers are rare and age past the freshness window quickly. On the
2026-09-04 run, 104 of 120 industries were in golden-cross state and 72 also cleared
separation and a rising 200DMA — but the freshest cross among them was **23 trading days
old**, outside the 15-day gate. The sheet says so in place of rendering blank. Expect it
to populate in clusters after a broad market turn, not daily.

**What is deliberately not in the workbook — resolved 2026-09-09 for the data, still to be
wired into the workbook.** Commodities, Currencies, Crypto and Global Indices now have real
5-year history (§3.2a). At the time this was written the only price files were prototype
samples — an identical 1,260 bars for every symbol, crypto ending 18 months
before the others, and no currency price file at all — and the Golden Breakout thresholds
are unvalidated outside equities (§9). Sheets built on that data would carry the same
authority as the equity sheets and be wrong. They are omitted until those universes are
backfilled the way equities were.

#### 2.2.2 Verification — and why `recalc.py` could not be used

The xlsx skill mandates `recalc.py` (LibreOffice) to prove every formula evaluates.
**It cannot run in this build container**: LibreOffice starts and creates a profile in
0.1 s, but cannot *load a document* of any kind — a two-line CSV fails identically to a
workbook — so the Basic macro dispatch `recalc.py` depends on hangs until timeout. This
was isolated rather than assumed: profile creation, `--convert-to`, and the macro path
were each timed separately.

`verify_workbook.py` covers the same ground by a different route, and goes further:

1. **`formulas`** (pure-Python evaluator) computes the whole workbook — 96,054 cells,
   zero `#NAME?`/`#REF!`/`#VALUE!`/`#N/A`.
2. **44 value assertions computed independently from `workbook-data.json`**, not read
   back out of the sheet. This is the half that matters: a clean evaluation only proves a
   formula *parses*, and an off-by-one range evaluates perfectly while returning the
   wrong number.

That second half earned itself immediately. `COUNTA('Sectoral Breakout'!$B$2:$B$1000)`
returned **2** instead of 0, because the empty-state explanation written into column B
fell inside the counted range. A LibreOffice recalc would have reported that workbook
clean. Both breakout counts now count the numeric Rank column, which no text note can
contaminate.

Because openpyxl writes formulas with no cached values and LibreOffice cannot bake them
in here, the workbook sets `fullCalcOnLoad`, so Excel and LibreOffice both recalculate the
moment the file is opened.

#### 2.2.3 Daily availability

Published to **Supabase Storage** by `publish_workbook.mjs`, as the last step of the
nightly pipeline (§6.3). No new infrastructure — Storage is already in the locked stack
(§6.8).

- Private bucket `workbooks` (`public = false`), so object URLs are not
  guessable-and-fetchable. DDL and policies are in `supabase-schema.sql`.
- Two keys written per run: `daily/meridian-<as-of>.xlsx` and `daily/latest.xlsx`. The
  frontend's download button targets the stable path; the history stays addressable.
- **Dated by the data's as-of date, not the run time** — a job retried the next morning
  must not publish yesterday's screen under today's name.
- RLS mirrors every other object: `authenticated` may `select`; writes have no policy at
  all, so only the pipeline's `service_role` can publish.
- **Shipped 2026-09-28, and not as originally specified.** The plan here was a
  short-lived `createSignedUrl()`. What went in is a direct authenticated read, which
  is simpler and has one fewer failure mode — no URL to expire mid-click, and nothing
  handed to the browser that outlives the session:

  ```js
  const { data, error } = await supabase.storage.from("workbooks").download("daily/latest.xlsx");
  // → Blob → URL.createObjectURL → <a download={`meridian-${asOf}.xlsx`}>
  ```

  Either way access dies with the invitation: the read runs under the user's own
  session against the `authenticated`-only select policy. The filename carries the
  data's as-of date even though the object key is stable, so every user's copy is
  dated. The control is `WorkbookDownload` in `web/src/main.jsx`, in the header beside
  sign-out — deliberately global rather than on one screen, because the workbook
  spans every screen.
- **90-day retention**, pruned each run on the date in the filename rather than
  `created_at` (a re-published file would otherwise look young). ~775 KB × 90 ≈ **70 MB**,
  which sits inside the 500 MB budget alongside the ~150–170 MB of price history.

If the nightly build or `verify_workbook.py` fails, the job stops before publishing:
`daily/latest.xlsx` keeps yesterday's good workbook rather than being replaced by a
broken one.

#### 2.2.4 The original formula-driven workbook (superseded 2026-09-07)

Retained because the failure mode is the argument for the rebuild above.

**Structure (unchanged since the original design):**
- **Instructions** — usage notes, explains which sheets are input (yellow-filled,
  blue-font cells) vs. output (live formulas).
- **Company Master** — input sheet: ISIN, Symbol, Name, Sector, MarketCap, PE.
  (Originally included PB; removed per an explicit later instruction — see below.)
- **Fundamentals Raw** — input sheet, wide format, one row per stock per fiscal year
  (last 4 years). Originally raw P&L/balance-sheet line items (NetProfit, Equity, EBIT,
  CapitalEmployed, TotalDebt) with ROE/ROCE/D-E computed *in-sheet*; **superseded once
  real fundamentals data arrived pre-computed** (ROE_Pct, ROCE_Pct, DebtEquity as direct
  ratios, not derivable line items) — the sheet's formulas were updated to read these
  directly rather than derive them, mirroring the same schema correction made in the
  dashboard's `computeFundamentalBlock`.
- **Price History** — input sheet, one row per stock per trading day.
- **Screener** — the output sheet. Every cell is a live formula referencing the input
  sheets; changing an input recalculates the sheet. No hardcoded results, per the
  project's xlsx skill requirements.

**Core formula technique (established early, still in use):** since Excel has no native
"latest row per group" function, every input sheet carries a computed **rank column**
(`YrRank` for fundamentals, `DayRank` for prices) — 1 = most recent — via `COUNTIFS`
counting how many later dates/years exist for the same stock. The Screener sheet then
pulls "current" values via `SUMPRODUCT` matching on (ISIN, rank=1), and moving
averages/52-week ranges via `AVERAGEIFS`/`MAXIFS`/`MINIFS` filtered on `rank<=N`. This
pattern is what makes the whole sheet formula-driven rather than requiring VBA or manual
recalculation.

**Features added over time, tracking the dashboard (kept in sync at each step):**
RS Rating (via `RANK()`, not `RANK.EQ` — the latter needs an `_xlfn.` prefix and
silently fails in LibreOffice's recalc engine, which this project's verification
pipeline depends on), % from 52-week high/low, CMP/52w-low ratio, Volume Breakout %
(repurposed from the removed P/B column, not a new one — see below), computed P/E
(CMP ÷ latest EPS, with fallback to the manual value), 200DMA Slope% + Rising flag, and
the full Composite Fundamental Score + 5-tier quintile system with the financial-sector
exemption (§4.2) — including a `OR(...)` formula enumerating the verified financial
Industry Name categories directly, since Excel has no clean equivalent to a JS `Set`.

**A real bug found and fixed in the Excel pipeline specifically, worth recording:** the
LibreOffice-based recalculation step (`recalc.py`, used to verify every formula
evaluates before shipping) was found to silently **un-hide several helper columns**
(RS RawScore and the percentile-ranking helpers behind the Composite Score) on every
run, regardless of what was set beforehand — and re-hiding them via openpyxl afterward
was found to strip the recalculated cached values in the process (a real
openpyxl/LibreOffice round-trip limitation, not something fixable by retrying). Net
effect: those specific helper columns ship visible rather than hidden. Cosmetic, not a
correctness issue — the values and formulas themselves are unaffected — but a real,
diagnosed platform limitation, not an oversight.

**The gap that ended it.** The old workbook reflected the model *before* the Golden
Breakout redesign (§4.3) and the multi-asset framework (§2.1) — no five-gate logic, no
multi-asset structure, no Sectoral computation, no Market Breadth — and its
financial-sector exemption had been a category short since 2026-09-06. Closing that gap
by hand would have meant re-deriving four more screens in Excel formulas and keeping
*them* in sync too. The rebuild above closes it instead by removing the second copy of
the model. `meridian-sample.xlsx` stays in the repository as an artifact of the
prototype, not as a live deliverable.

### 2.3 Known limitations of the current (artifact) implementation
- **Hard storage ceiling.** Client-side artifact storage caps at **20MB total**, across
  all data combined. The real Equities price history alone is ~127MB as stored data
  (2.14M rows, full universe) —
  structurally larger than the entire budget, chunked or not. This is not a bug; it is a
  platform limit that cannot be engineered around inside this environment. It is the
  primary reason production requires a real backend.
- **No automation.** All data is uploaded manually, every session.
- **No live internet access from this chat environment**, meaning no fetch script has
  ever been tested against a live server from here — only reasoned about and validated
  in isolation.

---

## 3. Data & Universe Requirements

### 3.1 Equities universe
- **Definition:** user-defined, by ISIN, via a quarterly Excel upload processed by a
  **separate, standalone admin tool — not a Meridian feature, not part of the user-facing
  app at all** (locked 2026-09-05; see §6.4 for why and for the tool's own shape).
- **Review cadence:** quarterly, on calendar-quarter-end dates — Mar 31 / Jun 30 / Sep 30
  / Dec 31 — aligned with the original >₹500 Cr market-cap threshold convention.
- **Gap / data-completeness policy (locked):**
  - Historical data needing correction is corrected via **corporate-action adjustment**
    (splits, bonuses, etc.) — not treated as a "missing data" problem.
  - A stock with **genuinely unavailable history for the full look-back period**
    (overwhelmingly: recent listings without enough trading history yet) is **excluded
    from the universe entirely**, not carried with a partial series.
  - **Numeric threshold locked (2026-09-05):** minimum **200 trading days** of history
    required for universe inclusion — matching the actual production requirement (the
    200DMA itself needs 200 days; see the §9 sizing/lookback discussion). Any scrip with
    less — IPOs, above all — is excluded outright, not carried with nulled signals until
    it ages in. Resolves the 19-stock case surfaced in §10.1: those are excluded.
  - **Accepted tradeoff:** this reduces breadth — promising recent listings will not
    appear in the universe until they've accumulated sufficient history. This was
    explicitly accepted, not an oversight.
- **Removal policy:** stocks dropping out of the universe get a **permanent hard delete**
  of their data — not a soft-archive. Accepted deliberately, consistent with keeping the
  database lean (see §6.4).
- **Audit trail:** every quarterly addition/removal is logged (`universe_change_log`,
  §6.4) so "why is this stock gone" has a permanent answer.

### 3.2 Commodities / Currencies / Global Indices / Crypto
- **Definition:** small, static, manually-curated lists (~25–30 instruments each),
  identified by Yahoo ticker (not ISIN — see §6.4). **Currencies added 2026-09-05** as a
  fifth asset class, same shape as the other three.
- **Maintenance model:** **not** on the quarterly automated cycle. Changes are manual,
  on-demand actions through the same standalone admin tool used for the equities universe
  upload (§3.1, §6.4) — adding an instrument triggers a scoped one-time historical
  backfill (reusing the same backfill mechanism as §3.3); removing one triggers the same
  permanent-erase policy as equities. One underlying mechanism, two different triggers
  (scheduled vs. manual) — not two separate systems.

### 3.3 Sectoral (Industry Pools)
- **Not a separate data source.** A synthetic, equal-weighted price index built entirely
  from already-loaded Equities data, grouped by the **granular Industry Name** field
  (127 categories, held in the `Sector` column — changed 2026-09-06 from the broader
  29-category field; see §4.5 for the naming trap and the measured trade-off). Groups
  with fewer than 3 constituents are excluded as too thin to average. Requires no
  independent maintenance; it is recomputed whenever the underlying stock data changes.

### 3.4 Historical price sourcing
- **One-time activity:** full historical backfill at initial setup.
- **Recurring:** the same backfill logic runs quarterly, scoped to whatever's newly
  added to the universe that cycle, plus a full-universe re-pull as a backup
  reconciliation check (§3.5, which now isolates the few instruments that need one).
- **Built and run: `fetch_prices.py`** (2026-09-06). Replaces the older Colab scripts
  §7.3 evaluated — it runs unattended, logs per-instrument success/failure, rate-limits,
  resumes after interruption, and handles the four-way ticker fallback Yahoo's
  inconsistent Indian coverage requires. Used for the initial full backfill; the same
  script serves the quarterly re-pull. **Only the bulk shape** — the daily incremental
  job remains separate engineering (§7.3).

### 3.2a Non-equity price history (backfilled 2026-09-09)

All four non-equity classes now carry **real 5-year daily history**, replacing the synthetic
samples: **137,025 rows across 102 instruments**, adjusted, zero fetch failures.

| Class | Instruments | Rows | Trading days | Volume |
|---|---|---|---|---|
| Commodities | 26 | 32,666 | 1,258 | 82% of bars |
| Currencies | 27 | 35,056 | 1,301 | none — see below |
| Global Indices | 23 | 28,709 | 1,307 | 99% |
| Crypto | 26 | 40,594 | 1,826 | 99% |

Every instrument clears the §3.1 200-bar rule. Fetched by `fetch_asset_prices.py`, guarded
by 24 new assertions in `check_data_integrity.py`, and verified by running the real engine
over all four: MA200, RSI and RS Rating compute for every instrument, and the Golden Breakout
screener returns candidates (CORN; LINK, ETH, SOL).

**Four findings, none guessable from the master files:**

- **A bar's date is its exchange's local date, not UTC.** Reading Yahoo's timestamps as UTC
  put **125 ASX200 bars on Sundays** and shifted every Asian index by a day. Sydney at UTC+11
  opens 10:00 local, which is 23:00 UTC the day before. A fixed `gmtoffset` is not sufficient
  either — Yahoo reports only the *current* offset, while the Sunday bars clustered in
  October–April, which is exactly Australian daylight saving. Each timestamp is now converted
  through the exchange's named timezone. Distinct dates fell from 1,448 → 1,301 (currencies)
  and 1,429 → 1,307 (indices); the 12 that remain are genuine Asian-only sessions.
- **Currencies have no volume at all.** Written empty rather than zero, because zero is a real
  reading meaning "did not trade" and would make `volBreakoutPct` compute a nonsense figure
  instead of declining to. The screens show it blank for FX, which is correct.
- **Calendars must never be pooled.** Crypto trades 1,826 days over five years, indices 1,307.
  `clean_price_calendar.py`'s phantom-day rule (drop dates under 5% coverage) is meaningful
  only *within* one calendar; applied across classes it would delete every crypto weekend.
- **CRLF line endings silently zeroed every volume.** Python's `csv` module writes `\r\n` by
  default while every other data file here is LF, so a `split("\n")` left the header's last
  key as `"Volume\r"` and every volume read as undefined. It presented as `volBreakoutPct`
  being null across all four classes — a plausible-looking result that was entirely an
  encoding artefact.

**Two universe corrections, both requiring a judgement rather than a fix:**

- **TON** was `TON11419-USD`, which returns 2 valid bars. Two alternatives exist and they are
  *different assets*: `TON-USD` is "TON Token" with 1,826 bars, `TONCOIN-USD` is "Toncoin"
  with 396. The complete one is the wrong coin, so the correct one was taken despite the
  sparser history — 396 bars still clears the 200-bar rule. Substituting on completeness
  would have put a different asset in the universe under the label "Toncoin".
- **CANOLA** (`RS=F`) returns zero bars; Yahoo reports it as an alias with no data. The only
  ticker that resolves is `RS.TO`, which is *Real Estate Split Corp*. Removed from the
  universe rather than carried as a permanent daily failure. Restore it if a working ticker
  is found.

### 4.3a Do the Golden Breakout gates work outside equities? Measured 2026-09-09 — mostly no

§9 flagged from the start that the five gates were backtested on Indian equities and nothing
else. With real history now in place this was measured rather than assumed
(`validate_gates_nonequity.mjs`): a walk-forward test over every eligible day, comparing the
60-day forward return of signal days against **that class's own** baseline — the same
instruments, same period, same horizon, differing only in whether the gates fired.

| Class | Episodes | Instruments | Hit % | Baseline | Edge | Median return | Baseline | Edge |
|---|---|---|---|---|---|---|---|---|
| Commodities | 93 | 17 | 32.3% | 48.1% | **−15.8pp** | −7.10% | 0.00% | **−7.10pp** |
| Currencies | **0** | 0 | — | 52.8% | — | — | +0.26% | — |
| Global Indices | 20 | 8 | 65.0% | 69.3% | −4.3pp | +8.63% | +3.34% | +5.29pp |
| Crypto | 256 | 20 | 49.2% | 46.9% | +2.3pp | −0.66% | −0.03% | −0.63pp |

Equity reference (§4.3): **59.6%** hit rate.

**Read in medians, not means.** The first run reported crypto's baseline 60-day return as
**+55%**, which would compound to something absurd over five years and was really one or two
coins that went up a hundredfold. The median says what a typical window actually did, and it
reverses the reading: crypto's apparent −43pp deficit against buy-and-hold is outlier skew,
while its real position is no edge at all.

**Conclusions, per class:**

- **Commodities — the gates are actively counterproductive.** 15.8 points *worse* than a
  random entry on a 93-episode sample. This is not "unvalidated", it is evidence against.
- **Currencies — the gates cannot fire.** Zero episodes in five years across 27 pairs: FX
  rarely puts 3% between its 50 and 200 day averages. The screen will stay empty, and that is
  the model's shape, not a data problem.
- **Global Indices — inconclusive.** 20 episodes, and the two measures disagree (worse hit
  rate, better median return). Nothing can be concluded from that.
- **Crypto — no measurable edge.** The gates fire often (256 episodes) but do not select
  better entries than chance.

**Acted on, not just recorded:** each non-equity Golden Breakout screen now carries a notice
stating its own measured result, with the commodities one styled as a warning. Presenting an
unvalidated — or, for commodities, disproven — signal in the same styling as the validated
equity model would be the interface quietly overstating what it knows.

**What this does not say:** that the *idea* fails outside equities. It says these thresholds,
tuned on Indian equities, do not transfer. Re-tuning separation and freshness per asset class
is a real and separate piece of work.



### 3.5 Daily maintenance (prices) — **detect-and-isolate (locked 2026-09-07)**

**This supersedes the previous locked design**, which re-fetched a trailing 60-trading-day
window for *every* instrument, every night. That was a blanket proxy for detection: it
re-pulled 2,138 instruments daily on the assumption we could not tell which few actually
needed it. We can. The rule is now **narrow daily, deep only where something moved**.

#### The shape

| | Window | Applies to | Volume |
|---|---|---|---|
| **Daily sweep** | `range=1mo` (~22 bars) | every instrument | ~2,138 requests |
| **Deep re-pull** | 5 years, full overwrite | only flagged instruments | **~7/day**, ~20–40 at peak |

Measured against the live API over a 70-instrument sample: **0.79 corporate actions per
stock per year**, 39% of stocks with none at all, extrapolating to ~1,680 events/year
across the universe — ~7 re-pulls on an average trading day. 25% of annual events fall in
July–August (March-FY dividend season), so peak days run ~20–40. **A ~99.7% reduction in
deep pulls versus re-pulling everything.**

Reproducible via `probe_corporate_actions.py`. Re-runs at different sample sizes agree
closely on the annual rate (0.79 and 0.91 events/stock/year) but diverge on the peak-day
figure (~20 vs ~40) — seasonal concentration is the noisy statistic here, so the job should
be paced for the upper end rather than the average. Even 40 deep pulls is under 2% of the
universe.

#### Why one month, not one day

The daily sweep deliberately fetches ~22 bars rather than the single new one, because
**Yahoo throttles on request count, not payload**. 2,138 requests is 2,138 requests whether
each returns 1 bar or 22, so the wider window is free in the only currency that matters —
and buys three things a 1-day window cannot: self-healing after a failed night, safety
across weekends and exchange holidays, and ~21 bars of overlap with stored history, which
is what makes the second detector below possible.

#### Two detectors, not one

A flagged instrument is one where **either** fires. Both run on data already in the daily
sweep's response, so detection costs nothing beyond the sweep itself.

1. **Explicit events.** The chart endpoint accepts `?events=div,splits` and returns dated
   dividend and split records. Verified against the live API: a 30-day window placed around
   RELIANCE's 2026-06-05 dividend returned that dividend; a window containing no event
   returns an empty `events` object rather than erroring. This tells us *why* history moved.

2. **Overlap comparison — the backstop that makes this safe.** ~21 of the fetched bars
   overlap dates we already store. Compare stored `adjclose` against freshly-fetched
   `adjclose` for the same date; any mismatch beyond float epsilon means the series has been
   restated. This is a direct observation, not a heuristic, and it tells us *whether*
   history moved regardless of cause — a late or incomplete event record, an event that
   landed during an outage, or Yahoo silently correcting a bad bar.

**Detector 1 alone is not sufficient, and this is the crux of the design.** A missed
restatement is silent and permanent: the corrupted history is perfectly well-formed, so
nothing downstream complains. Measured across 46 instruments, the restatement applied to a
one-year-old bar runs **median 0.27%, p90 1.53%, max 3.68%**, with 9 of 46 above 1%. The
median looks ignorable but is not noise — it is a *step discontinuity* at the join point,
and it compounds with every event missed. It is also systematic in one direction: MA200
averages old, unrestated bars while price is current, so the instrument reads weaker than
it is. High-dividend names would quietly stop clearing gate 1 and nothing would indicate
why. §4.3's whole model sits on exactly these comparisons.

#### Escalation and residual risk

- If an outage leaves a watermark gap **longer than the sweep window**, the sweep cannot
  bridge it. That instrument escalates to a deep re-pull automatically rather than being
  appended across a hole.
- **Quarterly full re-pull stays in place** as a backup check, explicitly *not* made
  redundant. Detector 2 makes the daily process far stronger than the 60-day window it
  replaces, but the quarterly pull remains the only thing that verifies the parts of
  history no daily window ever touches.
- *Residual risk, stated rather than assumed away:* there is still no way to verify from
  here how promptly Yahoo reflects a corporate action for smaller Indian listings. Detector
  2 narrows this materially — it fires on the restatement itself rather than on Yahoo's
  metadata about it — but a restatement Yahoo never applies at all is invisible to both
  detectors, and only the quarterly pull and eventual real-world reconciliation would catch
  it.

#### Timing (locked)

NSE regular session is **03:45–10:00 UTC (09:15–15:30 IST)**, read from the API's own
`currentTradingPeriod` rather than assumed.

- **Sweep runs 14:30 UTC / 20:00 IST** — 4.5 hours after close, well clear of settlement.
  The workbook publishes by ~21:00 IST, hours before the next open.
- **Retries at 16:30 and 18:30 UTC** (22:00 and 00:00 IST). The 1-month window makes a
  retry naturally idempotent — it overwrites rather than appends.
- Total daily load ~2,240 requests at ~0.25s spacing. Measured end to end at
  **13.9 minutes**, 160/160 sampled requests returning 200 with a 110ms median. The
  earlier "9 minutes" counted the spacing and forgot the requests.

**First scheduled run (2026-09-09) — cancelled, and why it told us nothing.** It
printed the overlap window at 83 seconds and then produced no output for 59 minutes,
at which point the runner's `timeout-minutes: 60` killed it; compute and workbook
were skipped, which is why the screens stayed at the backfill date. Three defects,
all fixed:
- **`fetch()` had no timeout.** Node's fetch waits forever by default. The sweep is
  sequential, so one connection accepted and never answered stalls the whole run with
  nothing to log. Every request now carries `AbortSignal.timeout(20s)`.
- **Retries were silent.** `chart()` backed off up to four times per instrument
  logging nothing, so throttling and hanging produced identical output — none.
  Retries are logged, and a running tally of HTTP status counts prints with every
  heartbeat, so "slow", "stuck" and "rate-limited" are now distinguishable.
- **Progress used `\r`.** Actions captures stdout through a pipe, not a TTY, so
  carriage-return updates never redraw and a killed run leaves no trace of how far it
  got. The heartbeat is newline-terminated, every 100 instruments, and carries
  elapsed time, ETA and the status tally.

The job stops itself at a 75-minute sweep budget with a summary and a non-zero exit
rather than waiting to be killed without one; no watermark moves, so the next run
retries the remainder. Step budgets (80/40/25 min) mean a slow fetch can no longer
starve the steps after it.
- *Known tradeoff:* 14:30 UTC falls inside US market hours, when Yahoo is busiest. If the
  logs show throttling, the lever is moving the sweep to ~20:30 UTC (02:00 IST, after the
  US close) — still hours before the Indian open. Start at 20:00 IST; move only on
  evidence, not pre-emptively.

### 3.6 Fundamentals
- **Frequency:** annual, refreshed automatically around **June 30**, with an email
  notification to the user when complete.
- **Source:** Yahoo Finance (`yfinance`) — direct pull of Income Statement and Balance
  Sheet data, computing ROE/ROCE/D-E mathematically rather than relying on a
  pre-aggregated third-party summary. See §7.1 for script evaluation.
- **Expected depth:** typically 4 usable fiscal years from Yahoo's free tier (consistent
  with what was also found from the original Trendlyne-sourced data — labeled "5-year,"
  usably 4 in both cases).
- **Known definitional note:** Yahoo's "Fixed Assets" equivalent is **Net PPE**
  (post-depreciation). If prior data used a different definition (e.g., gross block),
  switching sources may show a visible step-change in Fixed-Assets-derived metrics
  (CWIP%, Asset Turnover) at the transition point — not a data error, a definitional
  shift worth being aware of.

---

## 4. Validated Computational Methodology

This is the core intellectual property of the project — every figure below was
backtested against 5 years of real price history for the loaded equity universe, using
consistent methodology (episode-level independent-event counting, not just raw
signal-day counting, to guard against clustering inflating apparent sample size).

### 4.1 RS Rating (Relative Strength)
IBD-style, percentile-ranked against the loaded universe (not a fixed benchmark index —
deliberately dropped in favor of pure population-relative ranking).

- **Weighted price-performance formula**, most recent quarter double-weighted vs. each
  prior quarter:
  - 63 trading days (~3 months): 40%
  - 126 trading days (~6 months): 20%
  - 189 trading days (~9 months): 20%
  - 252 trading days (~12 months): 20%
- **Output:** 1–99 percentile rank, banded (Red <60, Amber 60–79, Green ≥80), with a
  streak counter (consecutive days in the current band).

### 4.2 Composite Fundamental Score
Seven-factor, percentile-weighted model. **Not** used as a gate anywhere in the current
Golden Breakout model (§4.4) — retained purely as a **display-only reference column**
(Fund Tier) for manual cross-referencing, per explicit decision.

**Standard weighting:**
| Factor | Weight |
|---|---|
| ROCE (3yr avg) | 20% |
| ROE (3yr avg) | 15% |
| EPS growth (mean YoY, **not CAGR** — see rationale below) | 15% |
| Sales growth (mean YoY) | 15% |
| Debt/Equity (latest, inverted — lower is better) | 20% |
| Asset Turnover (latest) | 10% |
| Capex Intensity (CWIP % of Fixed Assets) | 5% |

**Financial-sector exemption:** for the 12 verified Industry Name categories below,
Debt/Equity, Asset Turnover, and Capex Intensity are excluded entirely (a lender's
leverage is its business model, not a risk flag), and their combined 35% weight
redistributes to ROE (+17.5% → 32.5%) and EPS growth (+17.5% → 32.5%). The exemption
also skips the −20 D/E>2.0 penalty, not just the 20% weighting — both are gated on the
same flag:

> Banks · Finance (including NBFCs) · Housing Finance · Microfinance Institutions ·
> Financial Institutions · Asset Management Cos. · Capital Markets · Investment
> Companies · General Insurance · Life Insurance · Other Financial Services ·
> **Holding Companies**

*(This list was verified against real Company Master data, not assumed — a naive
substring match on "housing" would have wrongly caught "Warehousing & Logistics";
this was caught and corrected.)*

**`Holding Companies` added 2026-09-06, after an audit of all 127 industry categories
against the full universe found it missing.** The category holds Bajaj Finserv, Aditya
Birla Capital, Cholamandalam Financial Holdings, JM Financial, Tata Investment
Corporation, JSW Holdings and similar — financial firms that were being scored on D/E
like operating companies. Three were measurably mis-scored in the loaded data:
Cholamandalam Financial Holdings (D/E **13.61**), Aditya Birla Capital (5.21) and Bajaj
Finserv (4.64) were each taking the −20 penalty *and* a bottom-percentile D/E score at
20% weight. **This was a pre-existing defect, not one the universe expansion created** —
6 such stocks were already in the 742-stock set. It also removes an inconsistency:
`Investment Companies` was already exempt while its near-identical sibling category was
not (Kalyani Investment Company exempt, BF Investment penalised). Coverage after the
addition: **234 stocks, 10.9% of the universe.** Verified in the preview harness — all
three now render the `*` financial-weighting marker; non-financial controls do not.

**Hard penalty overrides:**
- Debt/Equity > 2.0 (non-exempt stocks only): **–20 points**
- Negative EPS growth (mean, 3yr): score **capped at 40**, regardless of other factors
- Final score clamped to [0, 100]

**Tiers:** population-rank quintiles (exactly 20% each by rank position, not fixed score
thresholds) — High / Good / Average / Weak / Poor. This was a deliberate redesign from
an earlier fixed-threshold version that had an unintended scoring gap (51.0–59.9 fell
into no tier at all).

**Why mean growth, not CAGR:** the original design used CAGR for EPS/Sales growth. This
is mathematically undefined whenever the first or last year's value is ≤0 — a real,
common case for cyclical or recovering businesses — and would either error or silently
exclude affected stocks. Replaced with mean year-over-year growth, which handles
negative bases gracefully.

**Partial-data handling:** if a stock is missing some inputs, the score rescales over
whatever metrics *are* available (weights re-normalized), rather than filling gaps with
a neutral/average value. This was a deliberate choice against an alternative
(neutral-fill) approach evaluated and rejected during the review of a third-party
scoring script (§7.2) — neutral-fill treats "unknown" as "exactly average," which is
more misleading than the rescale approach.

### 4.3 Golden Breakout Model — Full Validated Specification

**Scope:** Bullish only, equities-only in terms of validated thresholds (see caveat
below). Single flat ranked list — **no market-cap bucketing** (explicitly removed after
being part of an earlier iteration; see §4.3.4 for why).

**Five Stage-A gates — every one individually backtested, all must pass:**

| # | Gate | Threshold |
|---|---|---|
| 1 | Golden Cross structure | Price > 50DMA > 200DMA |
| 2 | Trend strengthening | 200DMA rising (20-trading-day slope > 0) |
| 3 | Cross separation | (50DMA − 200DMA) / 200DMA ≥ **3%** |
| 4 | Freshness | Golden-cross state streak ≤ **15 trading days** |
| 5 | Short-term trend intact | Price > 8DMA |

**Update (2026-09-05):** Freshness threshold widened from ≤10 to ≤15 trading days per
explicit instruction. **Re-backtested 2026-09-06** — see the results below; the widening
costs almost nothing in win rate and roughly doubles the opportunity set.

**Ranking of survivors:** separation width (descending), then freshness (ascending —
ties broken toward the more recently-triggered signal). Explicitly labeled in the app as
*"sorted by conviction strength,"* not claimed as a second layer of proven edge — a
direct correlation check found none of the remaining factors meaningfully predict
forward returns **within** the already-gate-qualified population (correlations near
zero: freshness 0.02, separation 0.06, squeeze-tightness −0.04 in the now-discarded
squeeze test).

**Volume Breakout % (today's volume ÷ 30-day average) is computed and displayed but is
purely informational** — not a gate, not part of ranking. Explicitly demoted from an
earlier iteration where it was a hard filter.

**Backtest result — re-validated 2026-09-06 against the full 2,089-instrument universe**
with freshly corporate-action-adjusted history (§9 item 0a). These supersede the original
742-stock figures as the model's headline numbers:

| Horizon | Win rate | Mean return | Independent episodes |
|---|---|---|---|
| 20 trading days | **55.3%** | **+4.55%** | **2,847** |
| 60 trading days | **59.8%** | **+12.57%** | **2,592** |

**Why these differ from the previously published 58.6%/64.2%, and why the new figures are
the correct ones.** Two corrections landed between them, both found by the port-parity
work (§9 item 0b):

1. The old backtest computed moving averages over the *pivoted market grid*, so any
   instrument missing a single bar inside a 200-row window had its MA blanked and was
   silently dropped from that day's population. Production never behaved that way — it
   walks each instrument's own bars. The backtest was therefore scoring a slightly
   different population than the model actually runs on.
2. Golden-cross state was decided by a bare `ma50 > ma200`, which resolves on
   floating-point noise whenever the two are mathematically equal (any flat stretch).

On the *original 742-stock file* with freshness ≤10, correcting both gives
**59.6%/+4.09% over 478 episodes** against the previously published 58.6%/+4.06% over
467. That ~1pp is the correction, not drift — and the Node engine and the Python backtest
now select an identical candidate set, asserted by `verify_port.py`.

**The two changes, deliberately separated rather than confounded:**

| Universe | Freshness | 20d win | 20d return | 60d win | 60d return | Episodes |
|---|---|---|---|---|---|---|
| 742 (original) | ≤10 | 59.6% | +4.09% | 64.0% | +11.87% | 478 |
| 742 (original) | ≤15 | 59.3% | +3.90% | 64.0% | +10.53% | 981 |
| 2,089 (full) | ≤10 | 56.0% | +5.35% | 60.1% | +15.08% | 1,497 |
| **2,089 (full)** | **≤15** | **55.3%** | **+4.55%** | **59.8%** | **+12.57%** | **2,847** |

- **Universe effect:** on a like-for-like ≤10-day gate, widening 742 → 2,089 lowers the
  win rate ~3.6pp but *raises* mean return (+4.09 → +5.35 at 20d; +11.87 → +15.08 at
  60d). That is the expected signature of admitting smaller caps — noisier, so fewer
  hits, but higher beta, so larger moves when right. Expectancy improves.
- **Freshness effect:** ≤10 → ≤15 costs ~0.7pp of win rate at 20d (~0.3pp at 60d) while
  roughly **doubling the opportunity set**. Mean return gives up ~0.8pp at 20d. The identical pattern appears on the 742-stock universe, confirming it
  is the threshold doing the work and not the new data.
- **Sample size:** the model now rests on **2,847 independent episodes rather than 478**,
  a materially firmer footing than the original figures had.

*Original figure, retained for the record: 58.6%/+4.06% (20d) and 64.2%/+12.05% (60d)
over 467 episodes on the 742-stock universe, computed before the two corrections above.*

#### 4.3.1 Parameters tested and explicitly rejected (not toggles — removed entirely)
Per an explicit standing principle: *"any parameter that is not adding value should not
be part of the model — we don't even need a toggle."*

- **RS Rating as a Stage-B filter/gate.** Tested at ≥50/≥70/≥80 thresholds layered on
  top of the 5-gate baseline — neutral to actively harmful (RS≥70 dropped 20-day win
  rate from 59.0% to 54.4%). **Root cause understood, not just observed:** RS Rating is
  inherently backward-looking (3–12 months of trailing performance); Golden Breakout is
  designed to catch *early* turnarounds, which by definition haven't had time to build a
  high trailing RS yet. The two signals are in structural tension, not complementary.
- **Prior-duration / "whipsaw" filter** (require the pre-cross state to have lasted
  ≥30 days). Removing it was flat-to-slightly-better on every metric while expanding the
  opportunity set by 11% (238 → 264 episodes) — the theoretical rationale was sound, but
  the squeeze/freshness/200DMA-slope combination was already catching what this was
  meant to catch. Redundant, not harmful, but redundant filters cost real candidates for
  no return.
- **Bollinger Band compression ("squeeze") as a 6th gate.** This has a real history
  worth recording precisely, because it involved catching and correcting an actual
  analytical error:
  1. Initial backtest (25th percentile squeeze threshold) appeared to show genuine
     improvement (58.0%→59.0% win rate, 63.7%→68.1% at 60 days).
  2. Tightening further, sweeping to 15th percentile, appeared to show the pattern
     continuing (60.8% 20-day win rate — the best result in the sweep).
  3. **While translating this logic into the production JS code, a directional bug was
     found in the original Python percentile formula** — it was actually selecting the
     *widest* bands in each stock's history, not the tightest. Verified directly with an
     unambiguous test case before proceeding.
  4. **Re-ran the corrected version:** genuine compression **does not help** — it
     actively **hurts** performance, worsening as the squeeze tightens (60-day win rate
     fell to 33.3% at the originally-recommended 15th-percentile setting).
  5. **Independently confirmed with a second, differently-computed volatility measure**
     (ATR-based contraction, using true range including gaps rather than closing-price
     dispersion) — same negative pattern, same direction, at every threshold tested.
  6. **Conclusion, now with two independent confirmations:** no volatility-contraction
     measure of any kind belongs in this model. Plausible explanation: a golden cross
     emerging from very low volatility may indicate an illiquid, thinly-traded stock
     rather than a "coiled spring" — thin trading can produce artificially tight ranges
     without the pressure-building dynamic the theory assumes.
- **52-week-high proximity** (originally a hard gate + 20% of ranking weight in an
  earlier pre-Golden-Cross model iteration) — explicitly dropped per instruction; not
  part of the validated model.
- **Fundamental floor** (requiring minimum Composite Score) — explicitly declined;
  Composite Score retained as reference-only.

#### 4.3.2 Bearish / "Death Cross" mirror — tested and rejected
A direct mirror of the bullish model (price < 50DMA < 200DMA, 200DMA falling, etc.) was
built and backtested. **Result: does not work, and should not be treated as a simple
sign-flip of the working bullish model.**

| Horizon | Win rate (price actually fell) | Mean return |
|---|---|---|
| 20 trading days | 42.5% | +4.31% (positive — wrong direction for a short) |
| 60 trading days | 35.9% (worse with more time, not better) | +12.98% |

Confirmed at the independent-episode level too (197 episodes; 58.4% of the time price
actually rose, the opposite of the intended signal). **This reflects a well-documented,
real asymmetry in technical trading** — bearish signals reliably underperform their
bullish counterparts in markets with positive long-term drift, which the Indian
market broadly exhibited across the backtested window. **Status: shelved.** If a genuine
short/bearish signal is wanted later, it needs distinct logic (e.g., breakdown velocity,
distribution volume, relative weakness *versus* a rising market) — not an inverted copy
of the bullish design.

#### 4.3.3 Sector (Industry Group) Relative Strength — built, evidence inconclusive
An equal-weighted synthetic sector index (§3.3), ranked the same percentile way as
stock-level RS, tested as an additional gate. **Result: inconclusive/mixed** — no
meaningful improvement over the simpler universe-wide model, while cutting the candidate
pool by roughly 22%. Not included in the final locked model. The underlying computation
engine (`computeSectoralSeries`) remains in the codebase and powers the standalone
**Sectoral** and **Sectoral Breakout** views (§2.1) — it was not wasted work, but it did
not earn a place as a gate.

#### 4.3.4 Market-cap bucketing — built, tested, then removed from the model entirely
An earlier iteration bucketed the universe by market-cap rank (ranks 1–1000 in hundreds,
then two-hundreds thereafter) with per-bucket top-5 lists, specifically to prevent
micro-cap noise from crowding out a single flat ranking. **Bucketed RS was tested
head-to-head against simple universe-wide RS** — result was a wash (58.5%/62.2% vs.
58.2%/62.7% win rates), with the caveat that the 742-stock sample skews toward large
caps, so this wasn't a full test of where bucketing should matter most (small/micro-cap
separation). **Bucketing was subsequently removed from the Golden Breakout model
entirely** per explicit instruction, in favor of a single flat ranked list. The
computation utilities remain available if bucketing is reconsidered later, but they are
not part of the current locked model.

### 4.4 Market Breadth
Whole-universe (not bucketed — bucketing was removed here too, for the same
simplification reasons as §4.3.4), Equities-only:
- **% of loaded stocks above their own 200DMA**, with 30/100/200-day smoothing overlays
  on the *same* real series (an earlier iteration mistakenly replaced the real series
  with three different threshold measures instead of adding smoothing on top of it —
  caught and corrected when the person noticed the real data line had disappeared).
- **New-highs vs. new-lows ratio** (stocks within ~1% of 52-week high vs. ~1% of
  52-week low).
- Computed as a genuine time series (walking the full history), not just today's
  snapshot — enabling the trend charts.

### 4.5 Classification field choices (verified against real data, not assumed)

**A note on the naming, because it is genuinely confusing and has caused one round of
crossed wires already.** In both the source extract and the CSV schema, the column named
`Sector` holds the **granular** Trendlyne "Industry Name" (127 categories: Banks,
Pharmaceuticals, Agrochemicals…), while `IndustryGroup`/`sector_name` holds the **broad**
roll-up (29 categories: Banking and Finance, Healthcare, Oil & Gas…). "Industry" is the
fine-grained one; "sector" is the coarse one — the opposite of what the column names
suggest.

- **Stock-level classification:** Industry Name — the granular 127-category field, held
  in the `Sector` column. Used for the financial-sector exemption list (§4.2) and
  general filtering.
- **Sectoral / Industry Pool grouping (changed 2026-09-06):** the **granular** Industry
  Name field, per explicit instruction. This **supersedes** the original decision to
  group on the broad 29-category field.

**The original decision and why it was made** — retained because the evidence behind it
is still valid and worth knowing: the broad field was chosen because 24 of the 127
granular categories had fewer than 5 constituents in the 742-stock universe (8 under 3,
3 with exactly one), too thin to average into a meaningful index; the broad field had a
verified minimum group size of 7.

**Re-measured against the full 2,165-stock universe (2026-09-06)** — the concern is real
and did *not* resolve at scale:

| | Industry Name (granular) | sector_name (broad) |
|---|---|---|
| Categories | 127 (125 after the REIT/InvIT removal) | 29 |
| Smallest group | **1 stock** | 8 stocks |
| Median group | 10 | 55 |
| Under 5 constituents | **22 categories** | 0 |
| Under 10 constituents | **63 categories** | 2 |

Tripling the universe barely moved it (24-of-127 under 5 at 742 stocks; 22-of-127 at
2,165) because the taxonomy subdivides as it grows. **The decision was taken anyway, with
these numbers in view**, on the basis that granular industries are the more useful lens
even if some are thin.

**How the thin-group risk is handled instead:** `computeSectoralSeries` drops any group
with **fewer than 3 constituents** (a guard that predates this change), so the two
single-stock and four two-stock categories never form an index. Both taxonomies remain in
the master CSV, so this is reversible without re-sourcing data.

---

## 5. Application Behavior — UX Principles

- **Meridian is (and in production, must remain) a display and filtering layer, not a
  compute layer** (see §6.2 for the full architectural implication).
- Sortable/filterable tables throughout, consistent interaction pattern across all
  asset classes (sticky headers, per-column filters via popovers — a min/max range for
  numbers, a multi-select checkbox list for categorical columns such as Sector (§11k) —
  and dropdown-expand detail rows).
- Color accents per asset class (gold=Equities, copper=Commodities, teal=Currencies,
  blue=Global Indices, purple=Crypto) — implemented as accent-prop overrides on a
  consistent base visual language, not full re-themes per asset class.
- **Data freshness is always on screen (locked 2026-09-07).** The header's top right
  reads `prices as on DD-MM-YYYY` — the date of the newest price bar *actually loaded*,
  never the clock. The distinction is the whole point: on a morning the pipeline has not
  run, the honest answer is yesterday's date, and a screen that quietly implies today's
  close is worse than one that says nothing. Sourced from `latestPriceDate()` in the
  engine, so the app, the workbook (`meta.as_of`) and the pipeline all answer it
  identically.
  - **It follows the active asset-class tab.** The header sits above the tabs, so the
    four non-equity screens — which own their own price state — report freshness upward.
    A class with no data shows nothing rather than borrowing the equities date.
  - **`· N lagging` appears when instruments trail the universe's newest bar.** Zero
    today (all 2,089 priced instruments end 2026-09-04), but once the daily sweep is
    live a failed fetch leaves an instrument behind while the rest advance (§3.5 — a
    failure must never advance the watermark). The headline date is the universe max, so
    without this counter the max would quietly cover for the laggards.
  - Verified by `preview/check-as-of.mjs` (`npm run check:asof`), which drives a real
    browser and includes a deliberately ragged price file, because a warning that cannot
    be made to fire is worthless.
- Persistent (until-marked-done) in-app alerts for recurring maintenance triggers —
  **acknowledged limitation:** this is a reminder that fires only when the app happens
  to be opened, not a proactive push notification. Production replaces this with real
  email notifications (§6.5).

---

## 6. Production Architecture (Locked)

### 6.1 Why the current artifact cannot become the production app as-is
Client-side artifact storage has a **20MB total cap across all stored data combined**
(distinct from, and in addition to, a per-key ~5MB limit). The real Equities price
history alone is roughly 75MB — a structural, not incidental, mismatch. No amount of
optimization within this environment closes that gap. This is the decisive reason
production requires a real backend and database, not a preference.

### 6.2 Core architectural decision: backend precompute, thin frontend
**Locked model:** raw data storage, computation, and final output are all backend
concerns, in dedicated database tables, independent of Meridian itself. **Meridian
becomes a pure display/filter layer** — it reads already-computed output from the
database when the user opens the app, and all in-app filtering/sorting/searching
happens against that already-computed data. Meridian does **no** computation of its own
in production.

**Compute language: Node.js, not Python — explicitly confirmed.** The backend
compute job reuses Meridian's existing, already-validated JS functions
(`computeTechnicalBlock`, `computeRSUniverse`, `runGoldenBreakoutScreener`,
`computeFundamentalScores`, etc.) directly and unmodified, rather than porting the
logic to Python. **Rationale:** these functions are already pure functions operating on
plain arrays, with no framework dependency — genuinely portable to a Node.js context as-is.
Reimplementing the same logic in a second language would recreate exactly the
dual-codebase drift risk that was identified and explicitly rejected when evaluating a
third-party fundamental-scoring script that had silently reintroduced bugs already found
and fixed in Meridian's own logic (§7.2).

### 6.3 Pipeline (nightly + quarterly)
```
Fetch (Yahoo Finance)
  → detect corporate actions (events + overlap comparison, §3.5)
  → deep re-pull, flagged instruments only (~7/day)
  → clean_price_calendar.py
  → Compute (Node.js, reusing Meridian's JS engine)
  → Write to output tables
  → Build the workbook   (build_workbook.mjs → build_workbook.py)
  → Verify it            (verify_workbook.py — abort the publish on failure)
  → Publish it           (publish_workbook.mjs → Supabase Storage)
```
The same chain runs nightly (incremental) and quarterly (full universe, post-review).

The three workbook steps run **after** the table swap below, and add ~1 minute. They are
ordered so that a failed build or a failed verification stops before publication:
`daily/latest.xlsx` then keeps the previous night's good workbook rather than being
overwritten with a broken one. A workbook failure must not fail the pipeline's primary
job — the app's tables are already live and correct by that point — so this stage alerts
(§6.5) rather than rolling anything back.

**Atomicity (locked, 2026-09-05):** the compute step writes into `_staging` copies of
every output table, then a single Postgres transaction renames the live tables to `_old`,
renames `_staging` into their place, and drops `_old` — across all affected tables
together, not one at a time. If compute fails partway, the swap simply never runs and the
previous night's data stays live and consistent. This is what makes it safe for
`technicals_daily`/`sectoral_technicals_daily` to be wholesale-replaced snapshots (§6.4)
rather than append-only history — readers never see a half-updated table.

### 6.4 Database schema (locked)

Full DDL and RLS policies: `supabase-schema.sql`.

**Raw data tables** (one set per asset class where applicable):
- `universe` — asset class, identifier (ISIN for equities, Yahoo ticker for
  Commodities/Currencies/Indices/Crypto — the identifier column is not uniform across asset
  classes, per §3.2), Symbol, Name, Sector/IndustryGroup, MarketCap, status,
  added/removed dates
- `prices_daily` — adjusted OHLCV time series
- `fundamentals_annual` — Equities only

**Computed output tables** (refreshed by the pipeline; read-only from Meridian's
perspective). **`technicals_daily` and `sectoral_technicals_daily` are SNAPSHOT
tables — one row per instrument, replaced wholesale each run, not a growing daily
history** (locked 2026-09-05; see the storage-sizing note in §9 for why this distinction
matters). The frontend has no requirement to chart historical technicals as a time
series — streaks and bands are scalars recomputed fresh from `prices_daily`'s real
history on every run, not something needing their own persisted history:
- `technicals_daily` — CMP, MAs, RSI, S/M signals + streaks, RS Rating, Volume
  Breakout %, 200DMA slope, Golden Cross state/streak/separation
- `fundamentals_scored` — Composite Score, Tier, full per-metric detail
- `golden_breakout_candidates` — today's qualifying list, precomputed
- `market_breadth_daily` — the breadth series, precomputed once (not recomputed per
  session). This one **is** a genuine time series (one row per trading day, whole-market,
  not per-stock) — it stays small regardless, so the snapshot-vs-history distinction
  above doesn't apply to it.
- `sectoral_technicals_daily` — same shape as `technicals_daily`, keyed by
  IndustryGroup. "Same shape" is load-bearing and was violated for a full release:
  the table and the publisher carried thirteen of the twenty-six columns, so the
  Sectoral screen — which renders the identical signal grid and the identical six
  moving averages as the Stocks screen — showed every pill inactive, three of six
  MAs blank, and no 52-week range. Nothing was miscomputed; `computeTechnicalBlock`
  produces the whole block for a synthetic industry index exactly as for a stock,
  and the publisher discarded two thirds of it. Migration 003 adds the columns;
  `compute_and_publish.mjs` now builds equity, non-equity and sectoral rows from one
  `technicalRow()` function, and `loadScreens.js` maps them all through one `techOf`.
  **Three hand-written copies of one row builder is what allowed the drift, and the
  drift was silent** — §7.2's objection to duplicate implementations applies to a
  row mapper exactly as it does to the model.

**Operational tables:**
- `fetch_job_log` — success/failure per run, per asset class; feeds the email
  notification system (§6.5) and closes the "silent failure" gap identified during
  Python script review (§7)
- `universe_change_log` — audit trail of quarterly additions/removals (§3.1)

**User consent:**
- `user_consent` — one row per user, backing the mandatory tracking-disclosure gate
  (§6.6). The one table where the frontend writes directly (owner-only RLS); every
  other table is written only by the service-role pipeline.

**Admin write path (locked, 2026-09-05): a separate, standalone admin tool.** The
quarterly Excel universe upload (§3.1) and the "Add Security" action (§3.2) run through
their own tool entirely — not a screen inside Meridian, not part of the user-facing app
or its build, and never deployed to the ~100 invited users. It uses the service-role key
directly and is not gated by Supabase Auth/RLS at all (the RLS design above grants
`authenticated` no write access anywhere except `user_consent`, by design — this tool
doesn't operate as an `authenticated` client). Default shape, pending confirmation: a
local Node.js CLI script run by the owner, reading the quarterly Excel file (or a ticker
argument for Add Security), applying the §3.1 inclusion policy (≥200 trading days of
history, or excluded outright), and upserting into `universe` plus triggering the scoped
backfill into `prices_daily` — no separate hosting or additional ops burden, consistent
with the project's cost/ops priorities throughout. Not yet built.

### 6.5 Hosting & notifications (locked)
- **Database:** Supabase (managed Postgres), free tier. Verified against current
  (2026) limits: 500MB storage, 5GB bandwidth, free indefinitely (not a trial).
  Chosen over AWS specifically — AWS's free-tier model changed materially in July 2025
  (now a 6-month, ~$200 expiring credit for new accounts, not a permanent free tier),
  and its billing/setup complexity (6 separate billing dimensions on RDS, VPC/IAM setup)
  is a poor fit for this project's stated priorities.
- **Compute host:** ~~DigitalOcean VPS, ~$5–6/month~~ — **GitHub Actions since 2026-09-09**
  (§7.3). The repository is public, so the minutes are free; the pipeline commits
  nothing, so §7.3's original objection no longer applies. DigitalOcean is deferred,
  not cancelled: it is the fallback if Yahoo ever throttles GitHub's shared ranges.
- **Notifications:** email — quarterly universe-review prompts, annual fundamentals
  completion, and (via `fetch_job_log`) failure alerts for the daily/quarterly jobs.
  **Built 2026-09-16 (§11e)**, on two independent channels, because the job-failure
  hook cannot fire for a job that never runs. `fetch_job_log` is at last read by
  something: both `db_report.mjs` and the watchdog.

### 6.6 Access control & analytics (locked)
**Meridian is not public.** Nothing in the architecture above includes access control by
default — left as-is, a thin frontend querying Supabase directly would be open to
anyone with the URL. This was explicitly identified and closed, not an oversight.

**A real deployment found what the test did not, 2026-09-07 — read this before
trusting the section below.** The first Supabase deployment of this schema produced
**77 table privileges for `anon`** (11 tables × 7 privilege types), 11 SELECT grants to
`authenticated` instead of 8, and 22 writes instead of 2. The cause: **a Supabase project
pre-grants `all privileges on all tables in schema public` to `anon` and `authenticated`,
and sets `alter default privileges` so every table created afterwards inherits the same.**
`supabase-schema.sql` granted what it wanted but never revoked what the platform had
already given, so it was not self-sufficient.

**No data was exposed.** RLS held: `anon` read 0 rows from every table and every write was
refused. But the two-layer model this section describes had silently become one, and the
failure mode had *inverted* — which is the part that mattered. Without a grant, `anon` is
refused loudly (`permission denied`). With a grant plus RLS, `anon` gets a silent empty
result. A later change that disabled RLS on one table, or added one over-broad policy,
would then have exposed reads *and writes* with nothing raising its voice.

**Why the test missed it, which is the more useful lesson.** `verify_rls.sql` ran against a
clean Postgres with hand-made `anon`/`authenticated` roles that had no privileges to begin
with. It therefore validated the schema against **an environment that does not exist**, and
passed while the real deployment was wide open at the grant layer. A test is only worth its
fidelity to the thing it stands in for. It now seeds Supabase's actual default grants
*before* applying the schema, so the schema has to revoke them exactly as it must in
production, and asserts the grant layer directly (anon holds zero privileges;
`authenticated` holds exactly 8 read + 2 write and no delete; no default privileges remain).
Negative-tested by restoring the pre-fix schema: it now fails on the first check.

**Fixed in `supabase-schema.sql`** by revoking tables, sequences and functions from both
public roles — and the matching default privileges — *before* granting, so the file produces
the same end state on a clean database or a live Supabase project. Re-runnable safely.
`verify_deploy.sql` gained a default-privileges row.

**The fix needed a second pass, and the reason is worth keeping.** The first attempt used a
plain `alter default privileges in schema public revoke all on tables from anon,
authenticated`. On the live project it **succeeded, reported nothing, and changed nothing** —
three default-privilege entries survived. `ALTER DEFAULT PRIVILEGES` only affects defaults
created *by the role running it*, and Supabase sets its own as **`supabase_admin`**, not as
the `postgres` role the SQL Editor runs as. The diagnostic showed
`anon=arwdDxt/supabase_admin` on tables: every privilege, as the default for every future
table. The schema now discovers the owning role from `pg_default_acl` and revokes as that
role, wrapped so a refusal downgrades to a `WARNING` rather than aborting the apply —
`postgres` on a managed instance may not be a member of that role.

*That warning did appear on the live project, and the resolution is the useful part.*
Reading `pg_default_acl` on the real deployment showed **two** owners:

| Owner | Grants to | Clearable by `postgres`? | Matters? |
|---|---|---|---|
| `postgres` | was anon + authenticated, now `postgres`/`service_role` only | yes — this is what the revoke fixed | **Yes.** This is the one that produced the 77 |
| `supabase_admin` | postgres, anon, authenticated, service_role | **no** — `postgres` is not a member on a managed instance | **No** |

`ALTER DEFAULT PRIVILEGES` is keyed on the **creating** role, and `supabase_admin` does not
create Meridian's tables — the SQL Editor and every migration run as `postgres`. So those
three entries persist forever and are inert. Proven rather than argued: reproducing both
owners exactly and creating a table as `postgres` yields **zero** privileges for `anon`.

This also means `verify_deploy.sql`'s original "default privileges must be 0" check was
**wrong** — it counted all owners, reported 3 on a correctly configured project, and sent us
chasing something harmless. It now separates the migration role's entries (must be 0) from
other roles' (informational).

**`verify_rls.sql` had to be corrected twice, and the pattern is the lesson.** Each version
was defeated by modelling the platform slightly wrong, and each passed green while the thing
it existed to catch was broken:

1. *Clean Postgres, hand-made roles with no privileges.* Missed the platform's grants
   entirely — the original failure.
2. *Platform grants added, defaults set as `supabase_admin` only.* Now the schema's tables,
   created as `postgres`, inherited nothing anyway, so removing the revoke block **still
   passed**. The setup no longer reproduced the bug it was written for.
3. *Both owners modelled* — `postgres`'s defaults (what actually produced the 77) and
   `supabase_admin`'s (unclearable, inert). Removing the revoke block now fails on the first
   anon check.

It also stopped counting ACL rows and started measuring the **effect**: it re-asserts
`supabase_admin`'s defaults exactly as a live project has them, creates a table as the
migration role, and asserts it inherits nothing. That form survives the real constraint —
that those entries can never be cleared — where a row count cannot.

**Verified by execution, 2026-09-07 — not by reading the DDL.** The schema was written
and locked in September without ever being run. It now applies cleanly to a real
Postgres 16 (the version Supabase runs), and `verify_rls.sql` asserts **30 expectations**
against it, one per claim made below:

- `anon` — the key that ships in the browser bundle — is denied on every table, including
  `user_consent`. With no session, the public key reads nothing at all.
- `authenticated` reads exactly the seven display tables and is denied on
  `fundamentals_annual`, `fetch_job_log` and `universe_change_log`. "No policy therefore
  denied" is a fair reading of the DDL, and still worth proving, because the failure
  direction is silent: a *missing* grant is loud the first time anyone hits it, an
  *over-broad* one never announces itself.
- `authenticated` cannot INSERT, UPDATE or DELETE anywhere. `service_role` is the only
  writer, by omission of any write policy rather than by an explicit rule someone could
  later loosen.
- `user_consent` is owner-scoped in both directions: a user writes their own row, is
  refused when writing another's, sees one row where two exist, and an UPDATE aimed at
  another user's row matches nothing. They cannot DELETE even their own row — removal is
  via the `on delete cascade` from `auth.users`, so deleting the account removes the
  consent record rather than the app doing it piecemeal.
- The `workbooks` bucket exists, is private, and `storage.objects` carries exactly one
  SELECT policy and no write policy.

**The expectations were negative-tested, not merely run green.** Leaking `fetch_job_log`
to authenticated users, flipping the workbook bucket to `public = true`, and widening the
consent read policy to `using (true)` each fail the run with the matching error. Wired
into CI as `rls.yml`, path-scoped to the schema and the test.

**RLS policies (locked, 2026-09-05):** full design in `supabase-schema.sql`. Default-deny
on every table (RLS enabled everywhere); `authenticated` gets read-only `SELECT` on the
tables Meridian's UI displays (`universe`, `prices_daily`, `technicals_daily`,
`sectoral_technicals_daily`, `fundamentals_scored`, `golden_breakout_candidates`,
`market_breadth_daily`); `fundamentals_annual`, `fetch_job_log`, and
`universe_change_log` get no policy at all — locked to the service-role pipeline only,
since the frontend never displays raw fundamentals or operational logs directly.
`user_consent` is the one exception with owner-scoped read/write (`auth.uid() = user_id`)
for the tracking-disclosure gate below. Table-level `GRANT`s are also restricted to
`authenticated` (never `anon`), so both API-layer and RLS-layer checks require a real
session. See §6.4 for the resulting maintenance-screen write-path gap this surfaced.

- **Access model:** invite-only, up to **100 registered users** — not open
  self-registration, not a single shared passcode. Accounts are created/invited
  individually. All authenticated users see the same shared data (no per-user
  personalization) — access control governs *who gets in*, not what they see once
  inside.
- **Mechanism: Supabase Auth**, chosen specifically because Supabase is already the
  database — no separate auth provider needed.
- **A real, easy-to-miss distinction: a login screen alone is not access control.** If
  the frontend queries Supabase directly (the natural pattern for a thin display
  layer), its API key is visible in the browser regardless of any login UI in front of
  it — someone could call the database directly and skip the login entirely. **Real
  enforcement happens at the database level, via Row Level Security (RLS) policies**
  that reject unauthenticated requests outright. The login screen is the front door;
  RLS is the actual lock.
- **Two-key model, already a natural fit for the existing pipeline:** the nightly
  Node.js compute job (§6.2, §6.3) uses Supabase's privileged **service role** key
  (trusted backend process, bypasses RLS by design); the frontend uses the restricted
  **anon** key (gated by RLS policies). No change needed to the pipeline itself — this
  distinction was already implicit in how Supabase separates trust levels.
- **Analytics: PostHog**, free cloud tier. Verified current limits: free up to 1 million
  tracked events/month — at 100 users with casual, regular use, this ceiling would not
  be approached. No self-hosting required, consistent with the project's low-cost,
  low-ops-burden priorities throughout.
  - Chosen specifically over simpler alternatives (Plausible, Umami) because those are
    built for anonymous pageview counting, not for tying tracked activity to an
    authenticated identity — PostHog natively supports identifying a logged-in user
    (via Supabase Auth) and tracking what *that specific person* did.
  - **Time-on-site is automatic**, no setup needed.
  - **"Features explored" requires deliberate instrumentation** — a tracked event per
    meaningful action (e.g., opening the Golden Breakout tab vs. Sectoral vs. Market
    Breadth) — real, scoped frontend work, not something that comes for free just by
    installing the tool.
- **Courtesy note → formal requirement, upgraded per explicit instruction.** Disclosure
  of usage tracking is not just a nice-to-have aside — it is now a real, gated part of
  the login flow: on first access (and reasonably, on any material change to what's
  tracked), the user is shown a plain-language message explaining what's tracked
  (visitor activity, time spent, features used) before they can proceed. **If the user
  declines, they are logged out** — tracking consent is a condition of using the site,
  not an optional toggle that leaves an untracked-but-still-usable path. This is a
  real, deliberate design choice (all-or-nothing consent, not granular opt-out), not a
  default — worth remembering as the reason if it's ever questioned later.
- **Revoking a user's access — the discontinuation mechanism.** Because access is
  enforced at the database level via RLS keyed to a valid Supabase Auth session (not
  just a frontend login screen), revocation is genuinely effective, not cosmetic:
  - **Ban** a user in Supabase Auth — reversible, blocks sign-in while preserving the
    account record. Good fit for "pause," not permanent removal.
  - **Delete** a user — permanent, consistent with the same hard-delete philosophy
    already chosen for the universe/removed-stock policy (§3.1).
  - **A real nuance, not just theoretical:** banning or deleting an account does not
    necessarily kill an *already-active* session instantly. Supabase also supports
    explicitly invalidating a user's active sessions ("sign out everywhere") — the
    belt-and-suspenders step to make revocation take effect immediately rather than
    waiting for a token to expire naturally.
  - At the current scale (~100 invited users), this is a manual action directly in the
    Supabase dashboard — no custom admin UI needed inside Meridian itself. Worth
    revisiting only if user count or revocation frequency grows enough to make the
    manual step genuinely burdensome.
  - **Historical PostHog data is deliberately retained, not purged, on revocation.**
    Revoking access stops *future* tracking (they can no longer log in to generate new
    activity); it does not delete what was already collected about them. Explicit
    decision, made specifically because that history has real, ongoing value for
    future feature development — not an oversight or a privacy afterthought.

### 6.7 Explicitly out of scope for the production app itself
- **Backtesting / parameter experimentation is not an in-app feature.** It has never
  been part of Meridian at any point in this project — every backtest referenced in §4
  was run separately, directly against raw data, outside the app. This is a deliberate,
  confirmed decision, not an oversight: keeping Meridian narrowly focused on displaying
  validated, locked signals avoids reintroducing the kind of untested-parameter-toggle
  sprawl that was deliberately removed from the Golden Breakout model (§4.3.1).
- Backtesting work will live in **Claude Code**, querying Supabase directly for live
  data (avoiding manual CSV export/ETL) — a separate, occasional workflow alongside the
  production app, not inside it.

### 6.8 Tooling & Infrastructure (locked, 2026-09-05)

**Paid, recurring costs — the only two:**
- **DigitalOcean VPS**, ~$5–6/month — hosts the Node.js + Python cron pipeline (§6.3,
  §6.5). Requires a payment method on signup (unlike everything else on this list).
- **Domain name**, ~$10–15/year, optional — a custom URL for the frontend instead of the
  free Vercel subdomain. Forthcoming from the owner; DNS configuration (Vercel + Resend
  sending records) happens once it's provided.

**Free-tier accounts (no cost expected at this scale):**
- **Supabase** — Postgres database + Auth (§6.4–§6.6).
- **Vercel** — frontend hosting (resolved §9 item 6). Chosen over Netlify/Cloudflare
  Pages for the cleanest fit with a Vite-based React build and GitHub auto-deploy on
  push.
- **PostHog** — usage analytics tied to authenticated identity (§6.6).
- **Resend** — transactional/notification email (§6.5's "email" was never assigned a
  provider until now). Free tier (3,000/month) comfortably covers quarterly
  universe-review prompts, annual fundamentals-complete notices, and pipeline failure
  alerts. Full sending capability (a verified domain, not the default test domain)
  depends on the domain name above.

**Free tooling (local machine + the VPS):**
- Node.js + npm/pnpm — pipeline compute and the frontend build.
- Python 3 + pip (`yfinance`, `pandas`) — the Yahoo Finance fetch scripts (§7). The
  pipeline is genuinely two-language on one VPS (Python fetch → Node compute), not a new
  decision, just a real fact about what needs installing.
- Supabase CLI — local Postgres for development, run against before touching production
  data.
- **Vitest** — unit tests for the ported compute functions (point 10 of the earlier
  review; deferred to build phase, not started yet). Chosen over Jest for its native fit
  with a Vite-based frontend build; a pure implementation detail with no cost or
  user-facing effect, not something requiring a decision.
- `exceljs` or `xlsx` (npm) — the admin tool's Excel parsing (§3.1, §6.4).
- pm2 (optional) — process management for the VPS's cron jobs.
- **GitHub Actions — CI, now wired (2026-09-06).** Two workflows:
  `data-integrity.yml` runs on every push (~15s) and asserts the guards in
  `check_data_integrity.py`; `port-parity.yml` is path-scoped to the engine, the
  backtest and the data, and runs `verify_port` (~4min) to assert the two
  implementations still agree. Both are free-tier comfortable.
- UptimeRobot (optional, free tier) — external heartbeat monitoring of the VPS, catching
  "the whole server is down" in a way `fetch_job_log` (which lives *on* that server)
  cannot.
- `preview/` — a local Vite + Playwright harness in this repository that runs
  `meridian.jsx` in a real browser against the real data files, so a change can be
  eyeballed and screenshotted rather than reasoned about. Dev tooling only; nothing
  here ships. See `preview/README.md`.

**Account creation is the owner's own action, not something Claude Code can do on their
behalf** — Supabase, Vercel, DigitalOcean, PostHog, and Resend all tie account creation
to a real identity (and DigitalOcean to a real payment method), which an AI agent cannot
supply. Once accounts exist and credentials (API keys, connection strings) are shared as
environment variables, all subsequent configuration, schema deployment, and code work
is Claude Code's to do.

#### Deployment status (2026-09-08)

**Supabase is live and carries the full dataset.** Project in Mumbai (`ap-south-1`),
schema applied from `supabase-schema.sql` with all ten `verify_deploy.sql` rows matching
on a fresh project and no manual fixes — which is what finally demonstrated the file is
self-sufficient rather than dependent on the corrections it took three attempts to get
right.

Loaded via `load_supabase.mjs` and verified by `verify_load.sql`, **12 of 12 rows
matching**:

| | |
|---|---|
| universe | 2,138 instruments, 2,138 distinct ISINs |
| prices_daily | **2,140,491 rows**, 2,089 instruments, 2021-09-06 → 2026-09-04 |
| fundamentals_annual | 6,477 rows, 1,648 instruments |
| clearing the §3.1 200-bar rule | 1,980 |
| revised-ISIN companies carrying fundamentals | 3 of 3 |

**3.6 minutes**, against the 15–40 estimated. A direct dividend of the region decision
below: the same load to Sydney would have paid ~150 ms of latency on each of ~2,150
batched requests.

**Vercel is live (2026-09-09).** The production frontend deploys from `web/`, reads the
published screens from Supabase Mumbai, and is invite-only: accounts are created by the
owner in the Supabase dashboard and `shouldCreateUser: false` means an address that was
never invited receives no email at all.

Two deployment failures worth recording, because neither error message points at its cause:

1. **`vite: command not found`, exit 127, in 26 seconds.** The Root Directory was not set to
   `web`, so Vercel built from the repository root — which has no `package.json`, so it
   skipped install entirely and then ran its Vite preset's default build command. The tell
   was in the error itself: Vercel reported running `vite build`, not the `npm run build`
   that `web/vercel.json` specifies, which proved it had never read that file. Fix: set
   Root Directory to `web`, and tick *Include files outside of the Root Directory* — `web/`
   imports `meridian.jsx` from one level up by design.
2. **`JWT issued at future` on every query.** A clock-skew rejection: the token's issued-at
   timestamp was ahead of the clock on the service validating it, which a freshly
   provisioned project can produce for a few minutes. Signing out and back in cleared it.
   Worth knowing it is a *good* symptom in one respect — reaching a JWT validity check means
   the deployment, the environment variables, the Supabase client and the redirect
   allow-list are all already working.

**Measured on the live app (2026-09-09): all five sub-tabs render, first load ~2 seconds.**
That covers 2,138 instruments across eleven paged requests in six parallel chains. It also
settles the region question empirically rather than by estimate: the same load from Sydney
would have added roughly 150 ms to every one of those round trips, so the §6.8 decision is
worth something like a second and a half on every cold load — and the migration it would
now require was avoided by making the call while the database was still empty.

Also required, and not obvious: Supabase → Authentication → **URL Configuration** must list
the Vercel URL as Site URL and in Redirect URLs. Left at its default the magic link
redirects to `http://localhost:3000` and fails on any machine with nothing running there.

Still to come, as of 2026-09-16: **PostHog**, **Resend** (the code is written and wired
— it needs an account, an API key, and the two repository secrets named in §11e), and
**the domain**. DigitalOcean is no longer on this list: the nightly job runs on GitHub
Actions (§7.3), so there is nothing to provision unless Yahoo starts throttling
GitHub's shared ranges.

#### Region (locked 2026-09-07)

**Supabase: South Asia (Mumbai), `ap-south-1`. DigitalOcean: Bangalore, `BLR1`.**

Users and usage are in India, mostly Mumbai. §6.2 makes Meridian a pure display layer —
the browser reads Supabase directly on every screen, with no server in between — so
database round-trip latency is felt on every interaction rather than hidden behind an API.
From India that is roughly **5–30 ms to Mumbai against 150–180 ms to Sydney**: a 5–10×
difference on every query, and the Stocks screen fires several. Vercel serves the frontend
from a global CDN either way, so this is purely the database hop.

The first project was created in Oceania (Sydney) and **moved before any data was loaded**.
Supabase cannot move a project between regions — it means creating a new one — so the cost
was ten minutes of re-running `supabase-schema.sql` and its two verification queries against
an empty database. After the 2.1M-row load it would have been a data migration. Worth
recording as a sequencing lesson: region is decided at project creation, and the only cheap
moment to revisit it is before the first load.

DigitalOcean's Indian region is Bangalore (`BLR1`), ~20–30 ms from Mumbai. Latency matters
far less for the VPS than for the browser — the nightly job writes ~2,100 rows on an ordinary
day (§3.5) — but there is no reason to pay for distance that costs nothing to avoid.

#### Password recovery (added 2026-09-11, after it was found missing in use)

Switching sign-in from magic-link to password on 2026-09-07 added
`signInWithPassword` and **no way to recover a password**. The gap surfaced only when
someone needed it: the Supabase dashboard's "Send password recovery" mailed a link to
`http://localhost:3000`, and following it produced
`error_code=otp_expired` on a page that does not exist.

Three separate faults in one URL:

1. **Supabase's Site URL was still the shipped default**, `http://localhost:3000`. Every
   recovery mail pointed at a dead address. Fixed in the dashboard, and belt-and-braces
   in code: `resetPasswordForEmail` now passes `redirectTo: window.location.origin`
   explicitly, so the link returns to whatever host asked for it rather than to the
   project-wide default.
2. **The link had expired or been consumed.** Recovery links last one hour and work
   once; mail scanners that prefetch links can spend one before the recipient clicks.
3. **The app had nowhere for a recovery link to land.** No `PASSWORD_RECOVERY`
   handling, no set-password screen. Even a valid link would have dropped the user on
   the sign-in box with no explanation.

Now: `SetPassword.jsx` renders when Supabase fires `PASSWORD_RECOVERY` — that session
is real but provisional, so the app shows nothing else until a new password is set.
A "Forgot your password?" path on the sign-in screen requests the mail. And auth
failures, which Supabase returns in the URL **fragment** where no server ever sees
them, are parsed and explained on screen instead of vanishing.

Two production checks cover it, and were negative-tested by removing the recovery
branch: both fail without it.

**The pattern, again:** this was a path that existed in the documentation's intent and
in no code, and nothing tested it because there was nothing to test. Same shape as the
sectoral columns, the 200-bar rule, and the 500MB limit.

#### Sign-in method per account (locked 2026-09-07)

Not a cosmetic preference. GitHub OAuth across every service would make one account a
skeleton key to source, deployments and database at once, so the choice is deliberately
mixed — convenience where GitHub is already in the loop, an independent path where
losing access would be worst.

| Account | Sign in with | Why |
|---|---|---|
| **Vercel** | GitHub | Its deploy model *is* Git-driven — it watches the repository and builds on push. GitHub is in the loop regardless, so a second identity buys nothing |
| **Supabase** | GitHub | Offered and smooth, and GitHub gets connected anyway if branch/preview databases are ever used |
| **DigitalOcean** | **Email + password + its own 2FA** | The deliberate exception. This holds the billing relationship and the server the pipeline runs on. If GitHub is ever compromised, locked, or stuck in recovery, there must be a route to the infrastructure that does not pass through GitHub. This is the break-glass path |
| **PostHog** | either | Low stakes; 2FA matters more than the method |
| **Resend** | either | Low stakes for access, but it sends *as the domain* — see the registrar note below |
| **Domain registrar** | **Email + strong 2FA, never GitHub** | The root of trust for the app's URL and for Resend's sending reputation. It must not sit downstream of the same account as everything else |

**What this decision does not affect.** The pipeline authenticates to Supabase with the
**service-role key** held in the VPS environment (§6.3), not with anyone's account. Login
method governs *human* access only; it has no bearing on how the nightly job or
`publish_workbook.mjs` connect.

**Because GitHub becomes the key to two of the five, harden it first:**
- **Passkey or hardware key, not SMS.** SMS 2FA is the weak link in most account-takeover
  cases, and here it would expose source, deployments and database together.
- **Store the recovery codes offline.** GitHub 2FA recovery without them is slow and does
  not always succeed.
- **Confirm GitHub's primary email is one that will be kept** — it is the root of the
  recovery path for everything downstream of it.

**When the domain arrives:** add a domain address (`shuja@<domain>`) as a *recovery* email
on these accounts rather than migrating them to it. A second recovery path is the real
benefit; migration is friction for no gain.

**One caveat, stated rather than glossed:** the sign-up options each provider offers can
change, and this was written without being able to verify them from inside this
environment (a check found only Supabase's *product* auth documentation, which is about
building auth into an app and says nothing about dashboard accounts). If a provider no
longer offers the method named above, the reasoning in the "Why" column is what should
decide the substitute — not the literal cell.

---

## 7. Data Sourcing Scripts — Evaluation & Reuse Plan

Three existing Python/Colab scripts were reviewed in detail. None can run unattended
as-is (all use Colab-specific `files.upload()`/`files.download()` I/O and broad
`except: pass`/`continue` error-swallowing that would hide failures in an unattended
job) — but they differ significantly in how much of their *logic* is reusable.

### 7.1 Historical fundamentals fetch (Yahoo Finance)
**Reusable as-is (once I/O is swapped for Supabase read/write):**
- ISIN→ticker mapping via official NSE (`EQUITY_L.csv`, `SME_EQUITY_L.csv`) and BSE
  (`scrip.txt`) master lists — reliable, structurally sound approach.
- Direct extraction from `tk.financials` / `tk.balance_sheet` with fallback field-name
  matching (`safe_get()`).
- **Output schema matches Meridian's existing fundamentals pipeline schema closely** —
  a genuinely favorable finding, meaning this can plausibly replace the dropped
  Trendlyne source with minimal downstream disruption.

**Needs fixing before production use:**
- Add real logging (per-stock success/failure), not silent exception-swallowing.
- Add rate-limiting between the ~2,000 sequential Yahoo calls.
- Note: no meaningful "incremental" version needed — fundamentals only change annually;
  the real fix needed is making the *existing* bulk logic unattended and idempotent
  (upsert by ISIN+Year), not building a new incremental mode.

### 7.2 Standalone fundamental composite-scoring script — discarded
Reviewed and found to reintroduce four issues already identified and fixed in
Meridian's own logic:
1. CAGR-based growth calculation (the exact mathematical landmine — undefined for
   negative base years — that Meridian's mean-growth approach was built to avoid).
2. No financial-sector exemption at all.
3. Fixed 80/60/40 tier thresholds (the version with the known 51–59.9 scoring gap,
   already replaced in Meridian with population-quintile tiers).
4. Neutral-fill (50.0) for missing metrics rather than rescaling weights over available
   data.

**Locked decision: discarded entirely, not merged.** Meridian's own Composite Score
logic remains the single source of truth (§4.2, §6.2).

### 7.3 Historical price fetch (Yahoo Finance) — bulk now built; daily still to do
**Superseded by `fetch_prices.py` (2026-09-06).** The evaluation below stands as the
reasoning that shaped it; the bulk half is now written, run against the full universe,
and validated (§9 item 0a). It calls Yahoo's chart endpoint directly rather than going
through `yf.download`, and takes the adjustment from `adjclose` — the equivalent of
`auto_adjust=True`, which the original evaluation correctly identified as essential.

*Original assessment, retained:* reusable as-is (once I/O is fixed) were the ISIN/ticker
mapping (shared with §7.1), batched `yf.download(threads=True)` mechanics, and
`auto_adjust=True` for corporate actions — a strong fit for the one-time initial backfill
and the quarterly full-universe re-pull (§3.4).

**The daily job is still unwritten, and `fetch_prices.py` is not it.** It re-fetches the
full 5-year window every run, which is correct for a backfill and wrong for a nightly.
A true daily incremental job needs a fundamentally different design:
- A stored **watermark** (last successfully-fetched date) per instrument, in Supabase.
- A hard distinction between **"no new data"** and **"fetch failed"** — a failure must
  not advance the watermark, so the next run naturally retries the missed day. This is
  the single most important correctness property for the daily job.
- **Idempotent writes** (upsert by ISIN+Date), not blind append.
- The detect-and-isolate reconciliation of §3.5 layered on top.

**Implementation contract (locked 2026-09-07, per §3.5).** The job is two passes, not one:

```
PASS 1 — sweep, every instrument, range=1mo&events=div,splits   (~2,138 requests)
   for each instrument:
     upsert the bars newer than the watermark
     flag if  events{} is non-empty
     flag if  any overlapping date's stored adjclose != fetched adjclose
     flag if  watermark gap exceeds the window (the sweep cannot bridge it)
     advance the watermark ONLY on success

PASS 2 — deep re-pull, flagged instruments only, 5y            (~7 requests, ~20 at peak)
   overwrite that instrument's entire stored series
   clear the flag only after the overwrite commits
```

Details that are load-bearing rather than incidental:

- **A failure must never advance the watermark.** This is the single most important
  correctness property in the job. "No new data" (holiday, halted scrip) and "fetch failed"
  are different outcomes and must not share a code path — conflating them freezes an
  instrument's history while every dashboard stays green. This is what made the older Colab
  scripts unusable unattended (§7.1).
- **The overlap comparison runs on `adjclose`, not `close`.** Raw close does not move when a
  dividend or split is applied, so comparing it would detect nothing. This is the same
  distinction that caused the first backfill to come out 2% wrong (§9 item 0a) — the
  detector depends on precisely the field that bug was about.
- **Compare with an epsilon, not `!=`.** Yahoo returns floats; a bit-exact comparison would
  flag the entire universe every night. The threshold should be relative, not absolute — a
  fixed epsilon means something different for a ₹12 scrip than a ₹90,000 one.
- **Flags are persisted, not in-memory.** If pass 2 dies halfway, the survivors must still
  be re-pulled on the next run rather than silently dropped.
- **`clean_price_calendar.py` runs after both passes**, not just after a backfill. Phantom
  holiday bars from a few BSE tickers NaN out every rolling window and collapsed the
  backtest from 459 episodes to 21 (§9 item 0a). Nothing about incremental fetching makes
  that trap go away.
- **Deep re-pulls overwrite, never merge.** The point of a re-pull is that the stored series
  is known-wrong; merging would preserve the very rows being corrected.

**Superseded 2026-09-09 — the daily job now runs on GitHub Actions.** The rejection below
rested on "committing a 127MB dataset nightly would bloat the repository". That premise is
gone: prices live in Supabase, so `.github/workflows/nightly.yml` commits nothing at all. The
second objection, unreliable cron timing, was overweighted — the job runs at 20:00 IST and
only has to finish before the 09:15 open, so a thirty-minute delay is irrelevant. The
repository is public, so Actions minutes are free.

The one genuinely new risk, that Yahoo throttles datacentre IPs harder than residential ones,
was measured before committing to it: **60 requests at the job's own pacing from a datacentre
IP returned zero 429s**, median latency 82ms, extrapolating to ~12 minutes for all 2,240
instruments. GitHub's ranges are shared more widely than that test's, so if throttling does
appear it will surface as 429s in the workflow log — at which point a VPS becomes the answer
after all. DigitalOcean is therefore deferred, not cancelled.

**Historic — decided 2026-09-07, superseded above: nothing fetches until the accounts exist.** The repository holds a
static snapshot as of 2026-09-04, and it goes one trading day more stale each day until
the pipeline is live — including the workbook, which is one dated build of a thing
designed to become daily. That is accepted rather than worked around.

A scheduled GitHub Action committing prices back to the repository was considered as a
way to close the gap sooner, since it needs no accounts at all, and **rejected**:
GitHub-hosted cron is unreliable on timing under load, and committing a 127 MB dataset
nightly would bloat the repository badly. It stays available as a fallback if account
setup drags on for weeks, but the VPS is the intended home and waiting is cheaper than
building a throwaway.

The daily job is the **first thing to build once Supabase and the VPS exist** — before
any frontend work, because everything downstream reads from it. It is the last genuinely
unbuilt piece of the pipeline.

---

## 8. Explicitly Locked Decisions — Consolidated Checklist

For quick reference; each item traces to a fuller explanation above.

- [x] Universe: user-defined ISINs, quarterly review, corporate-action-adjust-or-exclude
      gap policy, permanent hard delete on removal
- [x] Commodities/Currencies/Indices/Crypto: static lists, manual on-demand maintenance
- [x] Sectoral: derived compute on the granular Industry Name field (127 categories, in
      the `Sector` column; changed 2026-09-06 from the 29-category field), not separately
      maintained
- [x] Daily price job: 1-month sweep for all + 5-year deep re-pull for instruments flagged
      by either detector (explicit events, or overlap `adjclose` mismatch) — §3.5.
      *Supersedes the earlier 60-day-window-for-everyone lock, 2026-09-07*
- [x] Daily sweep runs 14:30 UTC / 20:00 IST, retries 16:30 and 18:30 UTC — §3.5
- [x] Quarterly full re-pull retained as backup check, not redundant with daily job
- [x] Compute: backend, Node.js, reusing Meridian's existing JS functions unmodified
- [x] Meridian: pure display/filter layer in production, zero compute — with one
      recorded exception: `loadScreens.js` runs `runGoldenBreakoutScreener` over the 120
      already-published industry rows to derive the Sectoral Breakout list. It is the
      engine's own function over published values, not a second implementation, and it
      is O(120); publishing it instead would need a table keyed on industry_group,
      since `golden_breakout_candidates` keys on a `universe_id` that industries do not
      have. Noted here so the lock and the code agree on paper. (Audit 2026-09-09.)
- [x] Database: Supabase (Postgres, free tier)
- [x] Compute host: **GitHub Actions** (changed 2026-09-09; §7.3 records the reversal).
      DigitalOcean deferred as the fallback if Yahoo throttles GitHub's ranges
- [x] Notifications: email — **built 2026-09-16**, two channels (§11e): a failure hook
      on the nightly job, and an independent watchdog cron that checks how old the
      published data is, because the first cannot fire for a job that never runs
- [x] Table schema: as specified in §6.4
- [x] Fundamentals/price source: Yahoo Finance (Trendlyne dropped — API-vs-manual
      status was never resolved, and became moot)
- [x] Fundamental-scoring methodology: Meridian's own logic only, third-party script
      discarded
- [x] Golden Breakout model: 5-gate bullish-only model as specified in §4.3, no
      toggles for rejected parameters
- [x] Backtesting: stays outside the production app, moves to Claude Code long-term,
      querying Supabase directly
- [x] Access control: invite-only, up to 100 users, Supabase Auth + Row Level Security
      (not just a frontend login screen)
- [x] Analytics: PostHog free cloud tier, tied to authenticated identity, tracking
      visitor counts, time spent, and feature usage
- [x] Tracking disclosure: mandatory, gated login step — decline logs the user out
      (all-or-nothing consent, not an optional toggle)
- [x] User revocation: Supabase Auth ban (reversible) or delete (permanent), plus
      explicit active-session invalidation, handled manually via the Supabase
      dashboard at current scale; historical PostHog data is retained, not purged, on
      revocation — deliberately kept for future feature-development value
- [x] Asset classes: five (Equities, Commodities, Currencies, Global Indices, Crypto) —
      Currencies added 2026-09-05
- [x] Universe maintenance: separate standalone admin tool (§6.4), not a Meridian
      feature, never deployed to invited users; minimum 200 trading days of history for
      universe inclusion (§3.1), IPOs/short-history scrips excluded outright
- [x] Frontend hosting: Vercel, free tier
- [x] Notification email provider: Resend, free tier — **wired 2026-09-16**; the shared
      sender needs no DNS, so the domain below is not a prerequisite for alerts to the
      owner's own address. Awaiting `RESEND_API_KEY` and `ALERT_EMAIL` as repo secrets
- [x] Schema and RLS verified by execution, not by reading — `verify_rls.sql`, §6.6
- [x] Region: Supabase Mumbai `ap-south-1`, DigitalOcean Bangalore `BLR1` — §6.8
- [x] Full tooling & infrastructure list: §6.8
- [x] Sign-in method per account: GitHub for Vercel and Supabase, email + independent 2FA
      for DigitalOcean and the domain registrar — §6.8

**Added 2026-09-11 → 2026-09-16, from taking the pipeline live (§11c–§11f):**

- [x] Price retention: 1,100 days, pruned nightly, floor of 900 — the table stays flat
      instead of growing ~112 MB a year (§11b). Shared with the 800-day compute window
      as one constant so the margin between them cannot silently close
- [x] Equity tickers resolved once against Yahoo and committed
      (`meridian-yahoo-tickers.csv`), never rediscovered nightly — ISINs are not Yahoo
      tickers, which is what made the first scheduled run impossible (§11c)
- [x] Every paged read declares a total order, unique per row. A read without one
      returns the right number of rows and the wrong ones (§11c)
- [x] Prices round through `rPrice`, not `r4` — four decimals cannot hold an instrument
      trading at $0.000005, and a wider column does not help a value already destroyed
      in JavaScript (§11c)
- [x] Bars inside a four-day settlement window are rewritten, not judged: the job runs
      while New York is mid-session, so its newest non-equity bars are provisional
      (§11c)
- [x] The deep re-pull cap scales with arrears and is bounded by a share of the
      universe (20% in one night), not by a flat count that assumes the job ran
      yesterday (§11c)
- [x] The workbook builds from the database, never from the committed CSVs, so it and
      the screens cannot disagree by vintage (§11d)
- [x] Alerting degrades rather than lies: unconfigured, it still checks and still fails
      loudly; broken, it cannot disguise the failure it was reporting (§11e)
- [x] Every snapshot table is cleared before it is written, on a column it actually has
      (`meridian-schema.js`, §11f)
- [x] `check_pipeline.mjs` runs first in the nightly job — seconds, no network, no
      database, no secret. Every check negative-tested by reverting the fix it covers

---

## 9. Open Items — Not Yet Resolved
*(Reviewed 2026-09-16. Items resolved since the last review are struck through and kept,
not deleted — the reasoning is usually the useful part.)*

**Resolved 2026-09-11 → 2026-09-16, recorded in full in §11c–§11f:**

- ~~The nightly pipeline has never completed.~~ Green end to end, unattended, since
  2026-09-16. Five defects, each invisible in its own output (§11c, §11d, §11f).
- ~~Nothing tells the owner when the pipeline stops.~~ Two alert channels (§11e).
  *Blocked only on two repository secrets — see §8.*
- ~~The workbook is twelve days behind the screens and drifting.~~ Both build from the
  same rows over the same window (§11d).
- ~~The database has no retention policy and nothing compares its size to a limit.~~
  1,100-day retention pruned nightly, capacity checked with a measured trajectory
  (§11b).
- ~~Password recovery was never built.~~ `SetPassword.jsx`, shipped and covered by two
  production checks.

**Still open, and what each is waiting on:**

- **Egress is the last unmeasured ceiling.** Supabase's free tier allows 5 GB/month and
  nothing measures it. Every other quota now has a gauge; this one has a number in
  prose, which is exactly the state §11b's incident began from. Not yet designed.
- **The research sandbox** (five years of history, queryable, reachable from anywhere)
  — discussed 2026-09-15, recommendation Colab + Parquet with a DuckDB-WASM page if it
  needs to work phone-first. Not built, and deliberately not started while the pipeline
  was still failing.
- **Append-only nightly price history to git** — designed and measured, not built. It
  was gated on the nightly job being proven, which it now is.
- **PostHog, the consent gate, and a domain name** — §8 locks all three; none is built.


0. **Equity universe delivered and verified (2026-09-06)** — `meridian-company-master-2138.csv`,
   2,138 stocks, converted from a Trendlyne extract (2,165 supplied, less 27 REITs/InvITs
   removed — see below). Deliberately larger than the eventual
   universe: some will drop out on the §3.1 200-trading-day rule once history is fetched.
   Verified directly, not assumed:
   - **Integrity is clean.** 2,165 unique ISINs, zero duplicates, zero malformed, zero
     nulls in any field except the two exchange codes (where absence is meaningful).
   - **Exchange split:** 1,728 dual-listed, 128 NSE-only, 309 BSE-only, none unlisted.
     So **1,856 route to Yahoo as `SYMBOL.NS` and 309 must fall back to `<bsecode>.BO`** —
     14% of the universe would silently fail a fetcher that only tried NSE. `BSE Code`
     arrives as a float and needs an int cast before forming a ticker.
   - **Versus the previous 742:** 740 carried over, 1,425 new, and 2 dropped
     (TD Power Systems `INE419M01027`, Kirloskar Pneumatic `INE811A01020` — worth a
     glance if unintended).
   - **§4.2's financial exemption re-verified:** all 11 locked categories present,
     covering 220 stocks (10.2%). The documented naive-substring trap is still live —
     matching on "housing" would still wrongly catch *Warehousing & Logistics*.
   - **164 stocks sit below ₹500 Cr market cap**, against the ">₹500 Cr" convention
     §3.1 cites. Not resolved either way; flagged rather than silently filtered.
   - **REITs and InvITs removed entirely (27 stocks), per explicit instruction.** They
     are structurally leveraged pass-through vehicles for which D/E, Asset Turnover and
     Capex Intensity are all conceptually wrong, and they are not the kind of instrument
     this screen is for. Removed by *identity*, never by name pattern: the whole
     `REITs-InvITs` category (25) plus the two genuine InvITs Trendlyne had filed under
     `Others` (NDR InvIT Trust, Sustainable Energy Infra Trust). **Master Trust Ltd.**
     and **The Investment Trust of India Ltd.** were deliberately kept — both are
     operating financial companies whose names merely contain "Trust", the same class of
     trap as the "housing"/"Warehousing" case in §4.2. This leaves 125 industry
     categories, of which 120 have the 3+ constituents needed to form an index.
   - ~~Consequent work: ~1,400 stocks have no price history.~~ **Backfill completed
     2026-09-06** — see item 0a below.
0a. **Price-history backfill completed (2026-09-06)** — `fetch_prices.py` pulled 5 years
   of daily adjusted OHLCV for the full universe: **2,140,635 rows across 2,089 of the
   2,138 instruments**, 2021-09-06 to 2026-09-04, zero duplicates, zero non-positive
   prices. **1,980 instruments clear §3.1's 200-trading-day bar**; 1,922 clear 252.
   Three findings worth keeping, each caught by validating against the existing history
   rather than trusting the fetch:
   - **Adjusted vs. raw close — the one that mattered.** Yahoo's chart API returns *raw*
     `close`; the corporate-action adjustment lives in a separate `adjclose` field. The
     first pilot came back a median 2% off the existing file with a *constant* per-stock
     offset (HCL Tech: exactly 23.0127% on every date) — the signature of dividend
     adjustment, not noise. Shipping that would have quietly corrupted every MA-based
     signal, exactly as §3.5 warns. The fetcher now uses `adjclose` and scales High/Low
     by the same per-bar ratio so OHLC stays internally consistent (equivalent to
     yfinance's `auto_adjust=True`). Re-validated after the fix: median difference
     **0.00000%**, volume matching **100%**, and the single residual stock differed by a
     constant 0.989313 ratio — a dividend that went ex- after the old file was cut, which
     is precisely the retroactive re-basing §3.5 describes.
   - **Yahoo's Indian tickers are inconsistent in two ways**, so a two-candidate chain
     is not enough: BSE symbols are sometimes numeric and sometimes alphabetic
     (`NSDL.BO`, not `544467.BO`), and the Trendlyne extract leaves NSE Code blank for
     stocks that *are* NSE-listed (Kennametal, Kirloskar Ferrous). The four-way fallback
     (`NSECode.NS → BSECode.BO → Symbol.NS → Symbol.BO`) recovered **305 of 353**
     initial failures. This logic carries straight into the quarterly re-pull.
   - **A self-inflicted bug worth recording:** 353 instruments failed the first run
     because the master's `BSECode` had been rewritten as `544467.0` by a pandas
     read/write round-trip, producing tickers like `544467.0.BO`. The trap was
     identified and handled when the master was first built, then silently reintroduced.
     **The master must be read with `dtype=str`** to stop it recurring.
   - **Elcid Investments excluded.** Its adjusted series runs −₹4,082 to ₹330,340 —
     Yahoo's dividend adjustment exceeds its pre-2024 price of ~₹3, a genuine artefact of
     that stock's one-day repricing. Unusable for moving averages, so dropped under
     §3.1's exclude-rather-than-carry policy.
   - **Phantom trading days — found only by re-running the backtest, and it would have
     hit production identically.** Yahoo emits bars for four BSE-only tickers (Kovai
     Medical, Novartis India, Goodyear India, Vishal Fabrics) on 36 days the Indian
     market is closed — Diwali, Republic Day, Holi and so on. Only ~4 of 2,089
     instruments report on those dates against a median of ~1,700 on a real trading day.
     This is not cosmetic: pandas `rolling(200)` counts *rows*, not valid observations,
     so one near-empty holiday row inside a 200-row window makes MA200 NaN for every
     instrument that correctly did not trade. **The first backtest run on the full data
     collapsed from 459 episodes to 21** before the cause was found. The same failure
     would hit §6.2's nightly compute job, which runs the identical moving averages over
     whatever `prices_daily` holds. `clean_price_calendar.py` strips these (144 rows) and
     must run after any bulk fetch.
   - **48 instruments remain unfetchable** — small recent listings Yahoo does not carry
     (median ₹680 Cr; largest ₹2,751 Cr; ₹40,359 Cr combined, against Reliance's ₹17.9
     lakh Cr alone). Most would fail the 200-day rule regardless.
0b. **The Node port is built and proven against the Python backtest (2026-09-06).**
   §6.2 committed to the production compute job reusing Meridian's JS functions rather
   than reimplementing them, precisely to avoid the dual-codebase drift §7.2 caught in a
   third-party scorer. That commitment is now structural rather than aspirational:
   - **`meridian-engine.js`** holds all 22 pure computation functions, extracted out of
     `meridian.jsx` so the app and the pipeline import *the same module*. Nothing in it
     touches React, the DOM or `window.storage`, so it runs unchanged under Node. The
     browser behaviour was verified identical after the extraction (same stock count,
     same 12 candidates, same 120 industries, no errors).
   - **`verify_port.mjs` + `verify_port.py`** run both implementations over the same real
     history and diff the resulting Golden Breakout candidate set. It exits non-zero on
     any disagreement, so it can gate a build. **Current state: full parity** — 12 of 12
     candidates shared, separation agreeing to ~1e-13, freshness exact.
   - **It found two real bugs on the first run**, neither visible from reading the code:
     - **A floating-point tie decided gate #4.** Golden-cross state was a bare
       `ma50 > ma200`. Whenever price is flat across both windows the two are
       *mathematically equal*, and the comparison then resolves on summation noise: for
       one stock JS computed a difference of 1.7e-13 while pandas computed exactly 0, so
       the two disagreed on the state and their freshness streaks came out **195 days vs
       4**. Freshness *is* gate #4. Both now compare with a relative tolerance
       (`MA_TIE_EPSILON = 1e-9`, far above the ~1e-15 noise and far below the 3% gate #3
       already demands), so a tie resolves to "not above" in both languages.
     - **The backtest was scoring a different population than production.** It computed
       MAs over the pivoted market grid, so an instrument missing one bar inside a
       200-row window had its MA blanked and vanished from that day — seven instruments
       were being dropped from the 2026-09-04 set that way. Production walks each
       instrument's own bars, which is the analytically correct reading of "200-day
       moving average". The backtest now matches. This is what moved the published
       58.6% to 59.6% on the original file (§4.3).
   - **Still to come:** this proves the *engine* ports. The pipeline around it — Supabase
     I/O, the nightly schedule, the staging-swap writes (§6.3) — is unwritten, and the
     unit tests deferred as point 10 of the original review remain deferred; `verify_port`
     is a strong end-to-end assertion, not a substitute for them.
1. ~~Precise Supabase storage-footprint calculation.~~ **Resolved (2026-09-05), against
   real data.** `prices_daily` dominates the footprint by a wide margin (fundamentals and
   universe tables are trivial even at full scale). Using the real 742-stock price file
   (807,339 rows, 67.4MB as CSV) as a baseline: a normalized table (surrogate `stock_id`
   instead of repeating the ISIN text, `numeric`/`date` types instead of full-precision
   text floats) plus its index lands around 60–70MB at that partial universe, scaling
   to **roughly 150–200MB at the full ~1,800–2,000-stock target** — comfortably under the
   500MB free tier, **provided `technicals_daily`/`sectoral_technicals_daily` are built
   as snapshot tables, not append-only daily history** (now locked, §6.4) — that
   distinction was the single biggest swing factor and is why this is resolved rather
   than still open.

   **Confirmed against the actual full dataset (2026-09-06).** The completed backfill is
   2,140,635 rows / ~127MB as CSV — 2.65× the 742-stock baseline, almost exactly the
   ratio the estimate assumed. The normalized `prices_daily` projection therefore lands
   at **~150–170MB including its index**, inside the range predicted above and leaving
   roughly two-thirds of the free tier free for everything else. No revision needed.
2. ~~Real data sourcing for Commodities, Currencies, Global Indices, and Crypto~~
   **Master universe lists delivered and verified (2026-09-05)** — 27 Commodities, 27
   Currencies, 26 Crypto, 23 Global Indices (`meridian-{commodities,currencies,crypto,
   indices}-master.csv`). Every ticker was checked directly against Yahoo Finance's
   chart API before inclusion, not assumed from the owner's list as-given:
   - **2 tickers corrected:** Hyperliquid (`HYPE-USD` matched an unrelated token;
     corrected to `HYPE32196-USD`) and Toncoin (`GRAM-USD` is Yahoo's legacy/renamed
     symbol; corrected to the live `TON11419-USD`). One evident typo also fixed
     (`NEAR-US` → `NEAR-USD`).
   - **5 commodities excluded — no valid Yahoo Finance ticker exists:** Coal (Newcastle
     Futures), Nickel, Tin, Barley (all 404), Lead (resolves but returns no real quote
     data). These are LME-only or niche-exchange instruments Yahoo's free tier simply
     doesn't carry — not a data-quality bug, a real source-coverage gap.
   - **2 indices excluded by explicit decision:** Nifty Midcap 150 and Topix have no
     direct index-level Yahoo ticker, only ETF proxies (e.g. `HDFCMID150.NS`) — owner
     chose to drop both rather than substitute a fund for an index.
   - **Still open:** these are *master/instrument* lists only — real OHLCV price
     history for all four asset classes is separate, not-yet-done work (§3.4/§7.3's
     Yahoo Finance backfill, unchanged in mechanism, just not yet run against these
     universes). The `-prices-sample.csv` files remain synthetic until that happens.
3. **Golden Breakout thresholds for non-Equity asset classes and Sectoral are
   unvalidated.** The 5-gate model (§4.3) was backtested exclusively against equities.
   Commodities/Currencies/Indices/Crypto/Sectoral currently reuse the identical thresholds with an
   explicit in-app disclaimer that they haven't been separately tested — not a
   confirmed-safe assumption.
3a. **158 instruments in the loaded universe fall below the §3.1 200-bar minimum, which
   §3.1 says should have excluded them outright.** Found by audit 2026-09-09, measured
   from the committed price files rather than estimated:

   | | |
   |---|---|
   | in the master, no price history at all | 49 |
   | priced, but fewer than 200 bars | 109 |
   | of those, under 50 bars | 50 |
   | fewest | 1 bar (Priority Jewels, Tipco Engineering, ESDS Software) |
   | **total below the rule** | **158 of 2,138 — 7.4%** |

   §3.1's wording is unambiguous: "Any scrip with less — IPOs, above all — is excluded
   outright, **not carried with nulled signals until it ages in**." That is exactly what
   is happening: they load, they appear in the Stocks table with blank technicals, and
   they inflate the "2,138 stocks loaded" count. The document already records the
   consequence as a bare number in §6.8's load table ("clearing the §3.1 200-bar rule |
   1,980") without connecting it back to the rule it violates.

   No model output is corrupted by them — RS Rating needs 63 bars minimum and the Golden
   Breakout gates need a 200DMA, so short-history instruments drop out of both on their
   own. The one real effect is on the **Composite Fundamental Score**: 62 of the 158
   carry fundamentals and so sit in the percentile population, 3.8% of the 1,648 stocks
   being ranked. Quintile boundaries are therefore drawn over a population 3.8% larger
   than the spec intends.

   **Not fixed unilaterally** — removing 158 instruments from a live universe is a data
   decision, and §3.1's removal policy is a permanent hard delete. Three options:
   (a) enforce the rule as written and drop them; (b) keep them and amend §3.1 to say
   short-history instruments are carried but excluded from the scoring population;
   (c) keep them as-is and accept the 3.8% dilution. Needs a decision, not a default.

   Also: `check_data_integrity.py` asserts the 200-bar rule for all four non-equity
   classes and **not** for equities — which is why 158 violations sit under an
   all-green report. Whichever option is chosen, the equity assertion should exist.

3b. **Crypto universe: 5 of 26 instruments were wrong. Fixed 2026-09-09; two removed.**
   Found by auditing every master ticker against what Yahoo actually returns, rather
   than trusting the file. Two were **not the asset the master named**:

   | Symbol | Master ticker | What it actually is | Corrected to |
   |---|---|---|---|
   | UNI | `UNI-USD` | **UNICORN Token**, a dead sub-cent token — not Uniswap | `UNI7083-USD` (Uniswap, $23.31 → $6.61, current) |
   | CC | `CC-USD` | **CloudCoin**, not Canton; dead since 2023-01-12 | none exists on Yahoo — **removed** |
   | MATIC | `MATIC-USD` | Polygon, but frozen at the POL rebrand | `POL28321-USD` (Polygon (prev. MATIC), current) |
   | USDE | `USDE-USD` | USDe, but the series stops 2025-01-19 | `USDE29470-USD` (Ethena USDe, current) |
   | TON | `TONCOIN-USD` | Toncoin, stops 2022-10-09 | `TON11419-USD` has 2 bars — fails §3.1 — **removed** |

   The screens had been showing all five as current prices, up to 3.9 years stale, and
   UNI's chart was a different asset's price history under Uniswap's name. The master
   already used Yahoo's disambiguated form for `HYPE32196-USD` and `SUI20947-USD`, so
   the pattern was known and applied inconsistently.

   TON and CC are removed rather than left for a decision because neither has a source
   that can ever be right: Canton is not on Yahoo at all, and Toncoin's correct ticker
   carries 2 bars against §3.1's 200-bar minimum. That is the spec's own rule applied to
   verified facts, not a judgement call — unlike the 158 equities in item 3a, whose data
   is correct and merely short, and whose removal is a policy choice. Restoring either
   is one line in `meridian-crypto-master.csv` if that reading is wrong.

   `check_data_integrity.py` passed all five: it checked bar counts, duplicates,
   non-positive closes and date coverage, and never asked whether an instrument's last
   bar was anywhere near its class's. It does now — a 30-day staleness guard, which is
   what caught TON and CC after the three ticker corrections landed.

3c. **Shiba Inu's entire price history was stored as zero.** `prices_daily.close` was
   `numeric(12, 4)`, which cannot represent a price below 0.00005. SHIB trades around
   $0.000005, so 1,807 of its 1,827 bars were the literal value 0 in the database, and
   every technical computed from them — all six moving averages, RSI, the 52-week range,
   the golden-cross state — was derived from a series of zeros and rendered on the Crypto
   screen as if it meant something.

   The source CSV was correct throughout (`7e-06`, faithfully fetched). The loss happened
   at the column. `check_data_integrity.py` reads the CSVs and reported them clean;
   `verify_load.sql` reads the loaded rows and found 1,857 non-positive closes. **Neither
   guard would have found this alone — it surfaced because the two disagreed**, which is
   an argument for keeping both rather than consolidating them.

   Migration 004 widens `close`/`high`/`low` and every stored price and moving average to
   `numeric(20, 10)`: ten integer digits and ten decimals, which holds the costliest
   equity in the universe (Rs 162,005) and a token at 0.0000000001 exactly. numeric is
   arbitrary-precision and stores only the digits present, so the 2.28M rows that were
   already fine cost nothing. Verified by reloading SHIB into the widened column: 1,827
   bars, zero zeros, range 0.000004–0.00008.

4. **Timing of the Claude Code migration** — deliberately deferred ("closer to
   production" was the original trigger condition); this document is intended to make
   that transition low-friction whenever it happens, not to force the timing.
5. **Whether a genuine, non-mirrored bearish/short signal gets built eventually** —
   shelved, not abandoned (§4.3.2).
6. ~~Where the Meridian frontend itself gets served from in production.~~ **Resolved
   (2026-09-05): Vercel**, free tier. The cron pipeline was scoped to a DigitalOcean VPS
   at the time; it runs on GitHub Actions instead (§7.3, 2026-09-09) and DigitalOcean is
   not currently provisioned at all. Full tooling list: §6.8.
7. **PostHog event instrumentation is not yet scoped.** Which specific actions get
   tracked (which tabs, which interactions) beyond the automatic visitor/time-on-site
   metrics has not been defined — a real, small design task, not just a config setting.
0d. **~~Three companies silently carried no fundamental score~~ — FIXED 2026-09-07.**
   Found while validating the Supabase loader, not by anything looking for it. Five ISINs
   in `meridian-fundamentals-742.csv` were absent from the 2,138-stock master. Three were
   not missing companies but **revised ISINs** — a corporate action changes the series while
   the issuer prefix stays put:

   | Was | Is | Company |
   |---|---|---|
   | INE419M01027 | INE419M01035 | TD Power Systems |
   | INE811A01020 | INE811A01038 | Kirloskar Pneumatic |
   | INE0LZF01013 | INE0LZF01039 | Waterways Leisure Tourism |

   **ISIN is the join key for the entire system, so a stale one errors nowhere.** The row
   simply stops matching and the company drops out of `computeFundamentalScores` — in the
   app, the workbook and the pipeline alike. TD Power scores **80.09 (High)** and Kirloskar
   Pneumatic **73.19 (High)**: two top-tier companies were invisible in the fundamental
   screen, and nothing anywhere said so. Scored population 1,645 → **1,648**.

   The remaining two ISINs match nothing in the master and are correctly outside the
   universe per §3.1.

   Fixed in the data at rest rather than in the loader, so every consumer sees it. Guarded
   in `check_data_integrity.py`: an ISIN absent from the master whose 9-character issuer
   prefix matches **exactly one** master ISIN is a revision and fails the build. Two matches
   means the issuer has several listed lines (DVR, partly-paid) and must not be rewritten,
   so only unambiguous matches are flagged. Negative-tested by reverting one ISIN.

0c. **~~Every CI run had failed since CI was added~~ — FIXED 2026-09-07.** Checked five
   runs after wiring the workflows in; all five were red. The cause was in neither the
   data nor the model: both workflows pass `cache: pip` to `actions/setup-python`, which
   **errors out when there is no `requirements.txt` or `pyproject.toml` to hash**. The
   failure happens during setup, so `check_data_integrity.py` and `verify_port` never
   executed once. Five red badges that said nothing at all about the repository.

   Worth recording as a lesson rather than just a fix: a check that fails for its own
   reasons is *worse* than no check, because the red is indistinguishable from a real
   finding and stops being read. Adding the workflows was reported as done at the time on
   the strength of the scripts passing locally — the runs themselves were never opened.

   Fixed by adding `requirements.txt` (which the repository lacked entirely, and should
   have had regardless) rather than by dropping the cache. Both guards verified passing
   locally against the committed data before the fix was pushed.

8. **~~The Excel workbook is well behind the dashboard~~ — RESOLVED 2026-09-07.**
   The decision this item asked for ("whether the workbook remains a live deliverable or
   is retired") was taken: **it stays alive, rebuilt rather than patched.** Bringing the
   formula-driven workbook current would have meant re-deriving four more screens in
   Excel and keeping a third implementation of the model in sync forever. Instead the
   model was removed from the workbook: `build_workbook.mjs` computes every screen with
   `meridian-engine.js` and `build_workbook.py` formats the result, so the workbook can no
   longer disagree with the app about anything — including which stocks are financials,
   which was the concrete failure that made this item urgent.

   Everything the old item listed as missing is now present: the five-gate Golden Breakout
   model, Sectoral, Market Breadth, the full 2,138-stock universe, granular Industry Name
   grouping (§4.5), and the corrected 12-category exemption. The dead
   `Benchmark Price History` sheet is gone with the workbook it belonged to.

   Two things the old item did not ask for came with the rebuild: a **self-check** on the
   Dashboard that rebuilds the gate funnel with `COUNTIFS` and flags any disagreement with
   the screener, and **daily publication** to Supabase Storage with a signed-URL download
   (§2.2.3). Verification is by `verify_workbook.py` rather than `recalc.py`, which cannot
   run in this container — see §2.2.2 for the isolation of that failure and what replaced
   it.

   **Still open, deliberately:** the workbook covers Equities only. Commodities,
   Currencies, Crypto and Global Indices are blocked on the same thing item 3 is blocked
   on — real price history and validated thresholds — not on workbook work. They get
   sheets when those universes are backfilled the way equities were.

---

## 10. File Inventory — Inputs & Outputs

A complete, verified accounting of every file associated with the project, checked
directly against the actual workspace rather than reconstructed from memory — meant to
be the authoritative list of what belongs in the GitHub repository.

### 10.1 Current, relevant files (repository-ready)

| Type | File | What it is |
|---|---|---|
| Input | `meridian-company-master-2138.csv` | **The equity universe** — 2,138 stocks, delivered 2026-09-06 (§9). Carries both taxonomies plus NSE/BSE codes for Yahoo ticker routing |
| Input | `meridian-price-history-2090-part{1,2,3}of3.csv` | **The price history** — 5yr daily adjusted OHLCV, 2,140,635 rows, 2,089 instruments (~127MB, split three ways; see §10.3) |
| Artifact | `meridian-company-master-742.csv` | Superseded by the 2,138-stock master. **Kept deliberately as a historical artifact** — the original pilot universe |
| Artifact | `meridian-price-history-742.csv` | Superseded by the full backfill. **Kept deliberately as a historical artifact** — the dataset the original §4.3 figures were computed against, and the fixed reference the 2026-09-06 re-run reproduced exactly to prove the new engine sound |
| Tooling | `fetch_prices.py` | The bulk historical fetcher (§3.4's one-time backfill and quarterly re-pull). Not the daily incremental job, which is separate engineering (§7.3) |
| Output | `meridian-engine.js` | **The computation engine** — all 22 pure functions, imported by both `meridian.jsx` and the production pipeline so neither holds a copy (§6.2) |
| Tooling | `check_data_integrity.py` | Fast guards over the committed data — every assertion corresponds to a bug that actually happened (float BSE codes, phantom trading days, non-positive adjusted prices). Run in CI on every push |
| Tooling | `.github/workflows/` | **Seven.** `data-integrity.yml` (every push), `port-parity.yml`, `workbook.yml` and `rls.yml` (path-scoped), `nightly.yml` (the production pipeline, 14:30 UTC weekdays), `watchdog.yml` (03:30 UTC daily, §11e), `maintenance.yml` (`workflow_dispatch` only — report / reload / republish / prune, the laptop-free operating surface) |
| Tooling | `probe_corporate_actions.py` | Measures corporate-action frequency and restatement magnitude against the live API — the evidence §3.5's detect-and-isolate design is sized from. Re-run if the universe changes materially |
| Tooling | `load_supabase.mjs` | One-time initial load of the CSVs into Supabase — resumable, idempotent, streamed. `--dry-run` shapes every row without sending it, so the output can be COPYed into a real Postgres to prove it fits |
| Tooling | `verify_load.sql` | Post-load check in the SQL Editor — 13 counts the CSVs and `check_data_integrity.py` already agree on |
| Tooling | `verify_deploy.sql` | Read-only check that a live Supabase deployment matches §6.6 — run in the SQL Editor after applying the schema, since "Success. No rows returned" says nothing about what was created |
| Tooling | `verify_rls.sql` | Executes `supabase-schema.sql` against a real Postgres 16 and asserts the §6.6 access model — 30 expectations, negative-tested. Runs in CI |
| Tooling | `requirements.txt` | Python dependencies. Its absence is why every CI run from 2026-09-06 to 2026-09-07 failed before reaching a single check — see §9 item 0c |
| Tooling | `verify_port.mjs` + `verify_port.py` | Port parity check: runs the Node engine and the Python backtest over the same history and fails on any divergence in the candidate set |
| Tooling | `clean_price_calendar.py` | Strips phantom trading days (holiday bars from a few BSE tickers) that silently NaN out every rolling window. Must run after any bulk fetch — see §9 item 0a |
| Input | `meridian-fundamentals-742.csv` | Real Equities fundamentals |
| Input | `meridian-{commodities,currencies,indices,crypto}-prices.csv` | **Real 5-year daily history for all four non-equity classes** (2026-09-09): 137,025 rows, 102 instruments, adjusted, dated in each exchange's own timezone. Replaces the synthetic samples |
| Tooling | `fetch_asset_prices.py` | The non-equity backfill. Sibling of `fetch_prices.py`, kept separate because these carry explicit Yahoo tickers and four different trading calendars |
| Input | `meridian-commodities-master.csv` | Real, verified universe (26 instruments after CANOLA was removed — see below) |

**Added 2026-09-09 → 2026-09-16 — the production pipeline and its guards.** The
inventory above predates all of it.

| Type | File | What it is |
|---|---|---|
| Output | `meridian-io.js` | **Shared pipeline plumbing** (§11a): CSV reading, numeric coercion, transient-failure retry, the paged reads (`readAll`, `readAllChunked` — both of which now *require* a total order, §11c), `readEquityPrices`, and the retention/compute-window constants that must not drift apart |
| Output | `meridian-detect.js` | The two restatement detectors and the deep-re-pull cap, kept apart from the job so they can be tested with no network (§11c) |
| Output | `meridian-health.js` | `collectHealth` (touches the database, does not judge) and `evaluateHealth` (judges, touches nothing). Shared by the capacity report and the watchdog so they cannot disagree about whether Meridian is healthy (§11e) |
| Output | `meridian-schema.js` | The snapshot tables and the column each is cleared by. Exists because a predicate valid for four tables out of five failed on the fifth, and the fifth was quietly excluded (§11f) |
| Tooling | `daily_fetch.mjs` | **The nightly price job** (§3.5): a 1-month sweep over every instrument, then a deep re-pull only for those whose history actually moved. Carries the budgets, heartbeats, HTTP tally and refusals that made its failures diagnosable |
| Tooling | `compute_and_publish.mjs` | Recomputes every screen from the database (`--from-db`) and republishes all five snapshot tables. Refuses to publish if the parity self-check finds a column empty on every row |
| Tooling | `build_workbook.mjs` | Stage 1 of the workbook. `--from-db` since 2026-09-16 — without it the workbook republished the backfill every night while reporting success (§11d) |
| Tooling | `publish_workbook.mjs` | Uploads `meridian.xlsx` to Supabase Storage |
| Tooling | `resolve_tickers.mjs` | Resolved all 2,138 equity ISINs against Yahoo, four candidates each, once. Its output is committed data, not a nightly cost |
| Input | `meridian-yahoo-tickers.csv` | **ISIN → Yahoo ticker**, 2,090 rows. 1,790 route `.NS` and 300 `.BO`; 48 have no listing that returns data and are skipped by name rather than retried into 404s |
| Tooling | `prune_prices.mjs` | Retention (§11b). Deletes date-slice by date-slice so one big WAL cannot be the thing that fills a full disk. Refuses below 900 days or above half the table |
| Tooling | `db_report.mjs` | Rows, per-class freshness, recent jobs, byte sizes, redundant indexes — and a **trajectory** with bytes/row measured from the live database, not assumed. Exits non-zero past 80% |
| Tooling | `notify.mjs` | The alerts (§11e). `--failure` for the nightly hook, `--watchdog` for the independent cron, `--dry-run` to see the mail without sending it |
| Tooling | `check_pipeline.mjs` | **58 self-checks**, no network or database, run first in the nightly job. Its fake database reproduces Postgres's synchronised-seqscan behaviour, which is what makes the paging checks real |
| Migration | `supabase-migration-00{2..6}-*.sql` | UI fields; sectoral parity (the table held 13 of 26 columns); price precision (`numeric(12,4)` stored SHIB as a literal zero); the capacity helper functions; the redundant-index drop that reclaimed 137 MB |
| Migration | `cleanup-005-obsolete-crypto.sql` | Removes the crypto instruments a verification pass found to be the wrong asset entirely — UNI-USD was UNICORN Token, CC-USD was CloudCoin |
| Tooling | `verify_screens.sql` | 21 invariants over the published tables, rewritten 2026-09-09 after 3 of the originals were found to be asserting things that were no longer true |
| Output | `web/src/SetPassword.jsx` | The set-password screen. The 2026-09-07 switch from magic-link to password added `signInWithPassword` and never built the way back (§11 password recovery) |
| Input | `meridian-currencies-master.csv` | Real, verified universe (27 instruments) — new asset class; no price file yet, synthetic or real |
| Input | `meridian-indices-master.csv` | Real, verified universe (23 instruments) — `-prices-sample.csv` remains synthetic, real price history not yet sourced |
| Input | `meridian-crypto-master.csv` | Real, verified universe (26 instruments) — `-prices-sample.csv` remains synthetic, real price history not yet sourced |
| Output | `meridian.jsx` | **The application** — one interface for both prototype and production. Given a `dataset` prop it renders what the pipeline published; given nothing it uploads CSVs and computes in-browser as before |
| Output | `web/` | The production shell: Supabase client, invite-only auth, the row-shaping layer, and Vercel config. Imports `meridian.jsx` unmodified rather than reimplementing it |
| Tooling | `compute_and_publish.mjs` | Runs the engine and writes the five screen tables — the compute half of the nightly job, run by hand until the VPS exists |
| Tooling | `verify_screens.sql` | Post-publish check: 16 counts against the workbook's figures, including a gate funnel rebuilt from the published columns |
| Tooling | `web/check-production.mjs` | Drives the built app in a real browser against a fixture of the exact rows Supabase holds — every screen, from database rows, without credentials |
| Output | `meridian.xlsx` | **The workbook** (§2.2) — 8 sheets, generated from the engine, published daily to Supabase Storage. The committed copy is the 2026-09-04 build kept as a reference; daily copies live in Storage, not in git |
| Tooling | `build_workbook.mjs` | Stage 1 — computes every screen via `meridian-engine.js`, emits `workbook-data.json` |
| Tooling | `build_workbook.py` | Stage 2 — formats that JSON into `meridian.xlsx` with openpyxl |
| Tooling | `verify_workbook.py` | Evaluates every formula in pure Python and asserts 44 values against the JSON. Stands in for `recalc.py`, which cannot run here (§2.2.2) |
| Tooling | `publish_workbook.mjs` | Uploads the workbook to Supabase Storage under a dated key plus `latest.xlsx`, and prunes past 90 days |
| Artifact | `meridian-sample.xlsx` | The original formula-driven workbook (§2.2.4), 6 sample stocks. **Superseded 2026-09-07** — kept as a prototype artifact, not a live deliverable |
| Output | `meridian-requirements.md` | This document (vision, methodology, locked architecture) |
| Output | `meridian_backtest.py` | The consolidated, authoritative backtest script |
| Tooling | `preview/check-as-of.mjs` | Browser check on the freshness header (§5) — date follows the active tab, no cross-class leak, and the lag warning provably fires |
| Tooling | `preview/` | Local dev harness — runs `meridian.jsx` in a real browser against the real data files, for eyeballing changes and screenshotting every screen. Not part of the production build; see `preview/README.md` |

**Superseded 2026-09-06** by the full-universe backfill (§9 item 0a) — the notes below
describe the original 742-stock file and the universe as it stood before the 2,138-stock
master arrived. Retained because the §4.3 backtest figures were computed against that
data, and because the partial-history analysis it records is the reasoning behind §3.1's
200-day threshold.

**Status check (2026-09-05):** `meridian-price-history-742.csv` is now present in the
repository (67.4MB, delivered compressed and reconstituted directly rather than through
GitHub's web uploader, which caps well below this file's size). Verified directly:
`ISIN,Date,High,Low,Close,Volume` schema matching `meridian_backtest.py`'s loader, 742
distinct ISINs matching the Company Master, no duplicate (ISIN, Date) rows, no malformed
or null fields, date range 2021-08-09 to 2026-08-07 (~5 years).

**A finding surfaced during that verification, corrected after clarification:** row
counts per ISIN range from 159 to 1,239 trading days (a full 5-year span is ~1,250). An
initial read flagged this against the *5-year backtest depth* and looked like a large
policy violation — but the 5-year depth is a backtest-sample-size need, not what the
*live* signals require. The longest lookback any production signal actually needs is
~252 trading days (RS Rating's 12-month window; the 200DMA itself needs 200). Measured
against that, the real bar, the picture is materially smaller:

- **707 of 742 stocks (95.3%)** have ≥252 days — fully fine for every live signal.
- **16 stocks (2.2%)** have 200–251 days — enough for the 200DMA-based Golden Breakout
  gates, just short of full RS Rating depth.
- **19 stocks (2.6%)** have <200 days — genuinely can't support live signals yet. Checked
  against the Company Master by name: these are all identifiable recent IPOs (e.g. ICICI
  Prudential AMC, Meesho, Groww, Lenskart, Pine Labs, PhysicsWallah, Wakefit, Capillary
  Technologies) — exactly the "recent listings without enough trading history yet" case
  §3.1 already anticipated, not a data-quality problem.

**Resolved (2026-09-05):** hard-excluded, per §3.1's now-explicit 200-day threshold —
IPOs and any scrip with short history are excluded outright, not carried with nulled
signals. These 19 are excluded from the universe until they individually cross 200
trading days of real history.

### 10.2 Deliberately excluded — historical, not current

Kept out of the repository-ready set on purpose, not by oversight. Listed here so a
later reader doesn't wonder why an earlier-referenced file is missing, or mistake it
for something still current:

- **`bharat-screener.jsx` and `bharat-screener-sample.xlsx`** — the project's original
  pre-rename files, from before the Golden Breakout redesign and multi-asset framework
  (§2.1 notes the original "Bharat Screener" name). Superseded completely, not
  incrementally, by `meridian.jsx` and `meridian-sample.xlsx`.
- **`nifty50-company-master.csv` and the two `meridian-universe-isins-*.xlsx` files** —
  early-stage universe-scoping artifacts from before the 742-stock Company Master
  became the real, current input.
- **`refresh_technicals.py`** — the original NSE bhavcopy daily-automation script. This
  predates the later, locked decision to use Yahoo Finance for daily fetching (§3.6,
  §7.3), and it was never tested against a live server from within this chat
  environment (§2.3). Excluded specifically so it isn't mistaken for current guidance
  when it no longer reflects the locked architecture.

### 10.3 A real redundancy, resolved by context rather than by data difference

**Historical note.** An earlier set of 8 split files (`meridian-price-history-742-part1of8.csv`
through `part8of8.csv`) held the same data as the single `meridian-price-history-742.csv`.
They were a workaround for a browser-upload crash in the client-side artifact (§2.3), and
were excluded from the repository because Claude Code reads files directly and the crash
did not apply.

**The current history ships split for an entirely different and non-negotiable reason.**
`meridian-price-history-2090-part{1,2,3}of3.csv` exists because the combined 127MB
exceeds **GitHub's hard 100MB per-file limit on push** — not a preference, a rejection.
The split is **by instrument, never mid-series**, so each part is independently loadable
and reassembly is a plain concatenation (drop the repeated header). `preview/trim-prices.mjs`
reads all three transparently.

---

## 11. Code Map — every function, what it does, and the order it runs in

Written for someone opening this repository cold. Functions are listed in **call
order**, not alphabetically, because the sequence is the thing that's hard to
reconstruct from the files themselves.

Five bundles, and it's worth being clear which are load-bearing:

| Bundle | Role | Ships to users? |
|---|---|---|
| `meridian-engine.js` | Every pure computation. The actual IP | Yes — and the pipeline imports it too |
| `meridian.jsx` | React UI, storage, sample data | Yes |
| `meridian_backtest.py` | Independent Python implementation, for validation | No |
| `fetch_prices.py`, `clean_price_calendar.py`, `check_data_integrity.py` | Data acquisition and guards | No |
| `verify_port.*`, `preview/` | Proof and inspection harnesses | No |

### 11.1 `meridian-engine.js` — the computation engine

The only file where the model actually lives. No React, no DOM, no
`window.storage` — plain functions over plain arrays, which is what lets the
browser and the Node pipeline import *the same module* rather than each holding
a copy (§6.2).

**Entry point.** `computeAll(master, fundamentals, prices)` is what callers
actually invoke. It buckets the flat price and fundamentals arrays by ISIN, then
per stock calls `computeFundamentalBlock` and `computeTechnicalBlock`, returning
`{...master, fund, tech}` per row. Everything below is reached through it, except
the population-level functions (RS, breadth, sectoral, the screener) which need
the whole universe at once and so are called separately afterwards.

**Per-instrument technicals** — `computeTechnicalBlock(priceRows)` is the busiest
function in the codebase and produces most of what the Stocks screen shows:

| Function | Does |
|---|---|
| `rollingSMASeries(closes, n)` | n-period SMA as a full series, `null` until enough bars. Called for every MA period the app displays |
| `computeRSI(closes, period=14)` | Wilder-smoothed RSI |
| `maAbove(a, b)` | **Read this one.** `a > b` with a relative tolerance (`MA_TIE_EPSILON = 1e-9`). Two MAs are *mathematically equal* whenever price is flat across both windows, and a bare `>` then resolves on floating-point noise — which is how a freshness streak came out 195 days in JS and 4 in Python (§9 item 0b) |
| `streakFromStateSeries(series, maxLookback=750)` | Walks backwards counting consecutive identical states. Returns `{value, streak, capped}`; `capped` marks a streak that hit the lookback wall rather than a real flip |
| `avg(arr)` | Mean, `null` on empty. Used throughout |

It emits: `cmp`, `changePct`, `mas` (per period), `sSignals`/`sStreaks`
(price-vs-MA), `mSignals`/`mStreaks` (MA-vs-MA), `rsi`, `volBreakoutPct`,
`ma200SlopePct` / `ma200Rising`, `goldenCrossState` / `goldenCrossStreak`,
`separationPct`, and the raw `closes`/`dates` (exposed deliberately, so
population-level functions don't re-parse).

**Per-instrument fundamentals**

| Function | Does |
|---|---|
| `computeFundamentalBlock(fundRows)` | Turns per-FY rows into 3-year averages, mean YoY growth (**not CAGR** — §4.2), latest-year values, `cwipPct`, `epsLatest` |
| `flagFor(lastYr, avg3, invert)` | Classifies latest-vs-3yr-average as improving/deteriorating for the UI arrows |

**Population-level — must run over the whole universe, after `computeAll`**

| Function | Does |
|---|---|
| `closesByKeyFromPrices(rows, keyField)` | Pivots flat price rows into `{id: [closes]}`. The input shape for everything below |
| `rawRSScoreAsOf(closes, daysAgo)` | The weighted 63/126/189/252-day performance score (`RS_COMPONENTS` holds the 40/20/20/20 weights) |
| `computeRSUniverse(closesById, maxLookbackDays=500)` | Percentile-ranks those raw scores into 1–99 **against the loaded population**, for today and historically — which is why RS shifts when the universe changes |
| `bandOfRSRating(rating)` | Red <60 / Amber 60–79 / Green ≥80 |
| `percentileRank0to100(pairs, invert)` | Generic rank-to-percentile; `invert` for metrics where lower is better (D/E) |
| `computeFundamentalScores(stocks)` | The 7-factor Composite Score and quintile tiers. Holds the `FINANCIAL_INDUSTRIES` exemption — for those 12 categories D/E, Asset Turnover and Capex are dropped entirely *and* the −20 D/E penalty is skipped (§4.2) |
| `computeSectoralSeries(masterList, prices)` | Builds a synthetic equal-weighted index per **Industry Name** (§4.5), skipping groups under 3 constituents. Output is shaped like real price rows, so it feeds straight back into `computeTechnicalBlock` |
| `computeBreadthSeries(stockList, closesById, lookbackDays=500)` | Walks all history to produce % above 200DMA plus new-high/new-low counts as a time series, not a snapshot |

**The model itself**

| Function | Does |
|---|---|
| `passesGoldenBreakout(stock, params)` | The five gates, in order, against `GOLDEN_BREAKOUT_PARAMS` (`minSeparationPct: 3`, `freshnessMaxDays: 15`). **The single place the model is defined** |
| `rankGoldenBreakoutCandidates(candidates)` | Sorts survivors by separation desc, then freshness asc. Presentation only — §4.3 found no predictive edge among survivors |
| `runGoldenBreakoutScreener(computedStocks, params)` | Filter, then rank. What the screens call |

### 11.2 `meridian.jsx` — UI, storage, sample data

Everything left after the engine was extracted. Nothing here computes a signal.

- **Storage** — `saveChunkedArray` / `loadChunkedArray` / `deleteChunkedArray` /
  `verifyChunkedArraySaved`. Splits large arrays across many keys because
  `window.storage` caps each at ~5MB. Artifact-environment only; production reads
  Supabase instead, so none of this survives the migration.
- **Sample data** — `seededRandom`, `genSamplePrices`, `genSampleFundamentals`.
  Deterministic synthetic data for the demo button. Never real.
- **Formatting** — `fmtCr` (₹ crore, Indian digit grouping), `fmtNum`, `fmtPct`,
  `pluralizeLower` (the consonant-y rule plus `index → indices`).
- **Alerts** — `quarterEndsForYear`, `nextQuarterEndOnOrAfter`, `advanceDueDate`,
  `todayStr`. Drive the quarterly-review reminders; §5 notes these only fire when
  the app is opened, which production replaces with real email.
- **Filtering** — `matchesMASignals` plus the `NumFilterPopover` /
  `MASignalFilterPopover` components.
- **Screens** — `GoldenBreakoutScreen`, `SectoralScreen`, `MarketBreadthScreen`,
  `AlertsPanel`, and the config-driven `GenericAssetScreen` /
  `GenericGoldenBreakoutScreen` pair shared by the four non-equity classes.
- **Badges** — `FlagBadge`, `RSRatingBadge`, `FundTierBadge`, `SignalPill`,
  `FundRow`.

### 11.3 `meridian_backtest.py` — the independent implementation

Deliberately a *separate* implementation, not a port. Its value is that it can
disagree — and it has (§9 item 0b).

Sequence: `load_price_data_from_csv` (accepts the three-part glob, pivots to a
wide Date × ISIN frame) → `compute_all_signals` → `passes_golden_breakout` →
`run_backtest` → `print_results`.

| Function | Note |
|---|---|
| `rolling_sma(close, n)` | **Not** a plain `.rolling(n)` on the grid. Drops NaNs per column first, so an instrument's MA spans its own last n bars — matching the JS engine. The grid version silently dropped any stock with a missing bar |
| `ma_above(a, b)` | Mirrors `maAbove`, same `MA_TIE_EPSILON` |
| `compute_200dma_slope`, `compute_golden_cross_state_and_streaks`, `compute_separation_pct` | Python equivalents of the engine's internals. The streak version counts over each instrument's own bars, not grid rows |
| `run_backtest(signal, close, horizons)` | Forward returns at 20/60 days, reported both raw and episode-level. **Episode-level is primary** — raw signal-days overstate sample size because streaks persist |

**Preserved but not called** — `compute_rs_rating`,
`compute_bollinger_squeeze_percentile_CORRECTED`,
`compute_atr_contraction_percentile`, `compute_market_cap_buckets`. Each was
tested and rejected (§4.3.1). They are kept so the rejections can be
*re-verified*, not so they can be quietly re-enabled. The Bollinger one carries
the corrected formula whose earlier buggy version pointed the wrong way.

### 11.4 Data acquisition and guards

**`fetch_prices.py`** — the §3.4 bulk backfill and quarterly re-pull. `main()`
loads the universe, skips ISINs already written (so an interrupted run resumes),
and per instrument calls `tickers_for` → `fetch`.

- `tickers_for(row)` returns **four** candidates in priority order —
  `NSECode.NS`, `BSECode.BO`, `Symbol.NS`, `Symbol.BO`. Not two, because Yahoo's
  BSE symbols are sometimes numeric and sometimes alphabetic, and the source
  extract leaves NSE Code blank for stocks that *are* NSE-listed. The extra two
  recovered 305 of 353 initial failures.
- `fetch(ticker)` handles 429 backoff and retries, and **takes the price from
  `adjclose`, not `close`**, scaling High/Low by the same per-bar ratio. Yahoo's
  `close` is unadjusted; using it would corrupt every MA-based signal (§3.5).
  Returns `(rows, note)` so failures are logged per instrument rather than
  swallowed.

**`clean_price_calendar.py`** — strips dates where under 5% of instruments
report. Yahoo emits holiday bars for a few BSE tickers, and since `rolling(200)`
counts rows, one near-empty row NaNs out MA200 for every stock that correctly
didn't trade. **Must run after any bulk fetch.**

**`check_data_integrity.py`** — `check(name, ok, detail)` collects failures and
exits non-zero. Every assertion corresponds to a bug that actually happened:
float-contaminated BSE codes, phantom trading days, non-positive adjusted prices,
duplicate keys, malformed ISINs, orphaned price rows, REITs re-entering.

### 11.5 Proof and inspection harnesses

**`verify_port.mjs` + `verify_port.py`** — the parity check. The Node side runs
the real engine and emits today's candidate set as JSON (`parseCSV` is a small
RFC4180-ish parser, needed because 75 master rows carry quoted fields with
embedded commas); the Python side diffs it against its own implementation and
exits non-zero on any divergence. Runs in CI.

**`latestPriceDate` / `stalePriceCount` / `formatAsOfDDMMYYYY`** (engine) — data
freshness for the header (§5). `latestPriceDate` takes the MAX bar date across
instruments rather than assuming they end together; they do today, but a failed
daily fetch would leave one behind, so `stalePriceCount` counts the laggards the
max would otherwise hide. Both default to keying on `ISIN`, which is correct for
all five asset classes: the non-equity upload path normalises `Symbol` into `ISIN`
as it parses.

**`PricesAsOn` / `priceAsOfSummary`** (meridian.jsx) — the header badge. The four
non-equity screens own their price state and the header sits above the tabs, so
they report `{iso, stale}` upward through an `onAsOf` callback; the App keys those
by asset class and renders whichever is active. The reporters are memoised and the
setter no-ops on an unchanged date, so the child effect cannot drive a render loop.

**`preview/`** — `trim-prices.mjs` cuts the history to the last 320 bars per
instrument (enough for every live signal: RS needs 252, the 200DMA slope 220) so
a browser can parse it; `capture.mjs` drives the uploads and screenshots every
screen; `src/main.jsx` shims `window.storage` in memory.

### 11.5a The workbook build (§2.2)

**`build_workbook.mjs`** (stage 1, Node) — the only stage that touches the model.
Reads the three CSVs, calls `computeAll`, `computeRSUniverse`,
`computeFundamentalScores`, `computeSectoralSeries`, `computeTechnicalBlock`,
`computeBreadthSeries` and `runGoldenBreakoutScreener` — the same sequence
`meridian.jsx` runs — and flattens the results into `workbook-data.json`.

Three details in it are load-bearing rather than incidental:
- **`computeRSUniverse` returns an object per id**, `{rating, band, streakDays,
  capped}`, not a bare number. An early version passed that object into
  `bandOfRSRating`, where every numeric comparison is silently false, so all 2,089
  stocks came out banded green. Caught by eyeballing the band distribution, not by
  any error.
- **The two price-vs-MA gates are emitted as columns** (`PriceAbove50DMA`,
  `PriceAbove8DMA`) purely so the workbook can rebuild the whole five-gate funnel
  in-sheet and check it against the screener. Without them the Dashboard's
  self-check could only get as far as gate 3.
- **A ragged-row guard runs before writing.** `JSON.stringify` drops keys whose
  value is `undefined`, so the 49 instruments with no price history were emitting
  33 fields where the rest emitted 35. Anything reading the file positionally
  would have been quietly misaligned.

**`build_workbook.py`** (stage 2, openpyxl) — formatting only; it never
recomputes. `write_sheet` is a small table writer driven by a column spec
(`header, key-or-lambda, number format, width, kind`), where `kind` is `v` for an
engine value (styled blue, the input convention) or `f` for a workbook formula
(black). Percent-point figures are divided by 100 once, up front, so Excel's
percent format behaves and the columns stay usable in the reader's own formulas.
The `S` dict maps field names to column letters and is the single place the Stocks
sheet's column order is written down — the Dashboard's `COUNTIFS` are built from
it. Sets `fullCalcOnLoad`, because openpyxl writes no cached values and nothing in
this container can bake them in.

**`verify_workbook.py`** — evaluates the workbook with `formulas` (pure Python),
fails on any Excel error cell, then asserts 44 values against
`workbook-data.json`. The assertions are the point: they are computed from the
JSON rather than read back from the sheet, so a range that points one column or
one row off is caught. `scalar()` exists because `formulas` returns `Ranges`
wrapping numpy arrays rather than plain values.

**CI (`workbook.yml`)** — runs the same three steps the nightly pipeline runs
before publishing, path-scoped to the engine, the builders and the data. ~2.5
minutes. A green run means the publish step will not be the thing that breaks at
2am, which matters more here than for a normal build check: the workbook is read
away from the app, so a wrong number in it has no dashboard beside it to
contradict it.

It deliberately does *not* check whether the committed `meridian.xlsx` is stale.
The first version did, and its notice fired on the first run and would have fired
on every run after it — the workbook embeds a `generated_at` timestamp, so two
builds from identical data are never byte-identical. A signal that cannot vary is
not a signal; it is the same failure as a check that is always red (item 0c),
arrived at from the other direction.

**`publish_workbook.mjs`** — uploads to Supabase Storage under
`daily/meridian-<as-of>.xlsx` and `daily/latest.xlsx`, then prunes past 90 days.
Two deliberate choices: it takes the date from `meta.as_of` in the JSON rather
than the clock (a retried job must not publish yesterday's screen as today's), and
it prunes on the date in the filename rather than `created_at` (a re-published
file would otherwise look young and survive). A failed prune exits 0 — the upload
already succeeded, and failing there would mask a good publish.

### 11.5b The pipeline self-checks — `check_pipeline.mjs` (added 2026-09-16)

58 checks, no network, no database, no secret, run as the first step of the nightly
job. They exist because the defects of §11c–§11f were all invisible in their own
output: a paged read with the right row count and the wrong rows, a workbook that
rebuilt and republished the same numbers, a table that logged `500/500` while holding
508.

Two things make them more than decoration:

- **Every check is negative-tested** by reverting the fix it covers and confirming it
  fails. That found one check that had its settlement sentinel inverted and was passing
  while comparing nothing at all.
- **The fake database is hostile.** It serves each query from a different rotation of
  the table, which is what `synchronize_seqscans` does in practice. The rotation is
  811, not a token 7, because a small one models an *unordered* read but not one
  ordered by a non-unique column — a group smaller than a page comes back correct
  however it is rotated, and two checks passed on known-broken code until that was
  fixed.

### 11.6 The sequence, end to end

**Today (manual):** upload CSVs → `computeAll` → `computeRSUniverse` →
`computeFundamentalScores` → screens render; Sectoral and Breadth computed lazily
when their tabs open.

**In production — `.github/workflows/nightly.yml`, 14:30 UTC weekdays.** Verified green
end to end on 2026-09-16; measured times are from that run.

```
check_pipeline.mjs                          1s   58 checks, no network, no database
        ↓                                        (first, so a known-bad build wastes no night)
daily_fetch.mjs                            20m   sweep 2,238 at range=1mo
   ├─ guard: >50% must hold history              (refuses to re-pull an emptied table)
   ├─ detect: unabsorbed event | restatement     (meridian-detect.js)
   ├─ append new + rewrite unsettled bars        (4-day settlement window)
   └─ deep re-pull, capped by arrears            (~3/night at steady state)
        ↓
   prices_daily  (Supabase)
        ↓
compute_and_publish.mjs --from-db           7m   reads an 800-day window, blocked by
   imports meridian-engine.js unchanged:         instrument (readAllChunked)
     computeAll → computeRSUniverse
     → computeFundamentalScores
     → computeSectoralSeries → computeBreadthSeries
     → runGoldenBreakoutScreener
        ↓
   clear + write all five snapshot tables        (meridian-schema.js)
        ↓
   Meridian reads the results. It computes nothing.
        ↓
build_workbook.mjs --from-db  →  build_workbook.py  →  verify_workbook.py   10m
   the SAME rows over the SAME window, so the workbook and the screens
   cannot disagree by vintage (§11d)
        ↓
publish_workbook.mjs → Supabase Storage → signed-URL download in the app
        ↓
prune_prices.mjs        retention: 1,100 days, one aged-out day per night
        ↓
db_report.mjs           rows, freshness, size, trajectory — exits non-zero past 80%
        ↓
notify.mjs --failure    only `if: failure()`, and `continue-on-error` so a broken
                        alerter cannot disguise which step actually failed
```

**And separately, on its own cron** — `watchdog.yml`, 03:30 UTC daily, because every
line above is silent when the job does not run at all:

```
notify.mjs --watchdog   how old is the data on the screen?
                        → stale, or a failed job log, or past 80% capacity → email
                        → exits non-zero either way, so a red run is the fallback
                          channel when the mail channel is the broken thing
```

The engine is identical in the prototype and in production. Only what feeds it and
what consumes it changes — which is the whole point of §6.2, and what `verify_port`
exists to keep honest.

**Two things the old version of this diagram got wrong**, both worth naming because
they were true when it was written and quietly stopped being true: it showed
`fetch_prices.py` feeding the nightly job (that is the one-time backfill; the nightly
job is `daily_fetch.mjs`), and it showed a staging-table swap that was never built —
the publish is a clear-then-write per table, which is why §11f's missing `clear` call
mattered.

---

## 11b. Operations — the 2026-09-10 read-only incident and what came out of it

**What happened.** The database reached Supabase's 500MB Free-plan ceiling and was put
into read-only mode. Recovery was not straightforward, because the operations that
reclaim space need space: `DELETE` must write a transaction log and `VACUUM FULL` must
write a second copy of the table, and both failed with `No space left on device`.
`TRUNCATE` was the only lever left, since it unlinks files rather than rewriting them.

**Why it was avoidable.** Reconstructed against the real data afterwards, `prices_daily`
was **368MB on the day of the first successful load** -- 74% of the budget before a
single nightly append -- and **118MB of that was two indexes serving nothing**: a
primary key on an `id` column no query reads, and a `(universe_id, trade_date DESC)`
index duplicating the unique constraint, in a codebase where every read orders
ascending. §6.5 records "500MB storage". The limit was written down and never once
compared against a measurement.

**The three failures, in order of how much they cost:**

1. **No retention policy.** Production reads an 800-day window; the table held five
   years. 1.17M of 2.28M rows had never been read by anything. Without deletion the
   table grows ~87MB/year forever, so the ceiling was a matter of when.
2. **No measurement.** Nothing anywhere compared a size to a limit.
3. **Every recovery path ran through one laptop** -- which was about to be a thousand
   miles away for eleven days. The disk was the trigger; this was the real exposure.

**What was built in response:**

| | |
|---|---|
| `prune_prices.mjs` | Deletes bars past a retention window (default 1,100 days), in date slices so no single transaction is large. Refuses below a 900-day floor, because compute reads 800 and pruning into that window changes the model's answers silently. Refuses to delete more than half the table. Runs nightly. |
| `db_report.mjs` | Rows per table, per-class freshness, the last five job-log entries, byte sizes. Exits non-zero past 80%. Runs nightly and on every maintenance job. |
| `supabase-migration-005-capacity.sql` | A read-only, `service_role`-only function returning table and index sizes -- PostgREST cannot issue the SQL these need. |
| `.github/workflows/maintenance.yml` | report / reload-prices / republish-screens / reload-and-republish / prune, as a `workflow_dispatch` dropdown triggerable from a phone browser. The laptop is no longer a single point of failure. |
| Two guards in `daily_fetch.mjs` | Aborts if under half the universe has stored history (an empty table looks like universal corporate actions one row at a time, and would trigger 2,240 five-year re-pulls). Aborts if more than 150 instruments are flagged for a deep re-pull, which is systemic rather than a day's worth of splits. |

**A percentage was not enough, and this is the part worth remembering.** The first
version of the capacity check failed the build above 80%. Checked against day one, 74%
**passes** -- it would have printed the number and let it through. What was missing was
not a gauge but a **date**. The report now projects one, and measures bytes-per-row from
the live database rather than assuming it: a trimmed table is ~106 B/row and projects 19
months of headroom, while day one's real figure, carrying both redundant indexes, was
169 B/row and 13 months. The tidy assumption would have produced reassurance exactly
where a warning belonged.

**What is still not tracked:** Supabase egress (5GB/month; the screens payload is 0.68MB
gzipped, so roughly 7,500 full page loads), and Vercel bandwidth. Neither is close, and
neither has a check.

---

## 11a. Shared pipeline plumbing — `meridian-io.js` (added 2026-09-09)

`meridian-engine.js` holds the model. `meridian-io.js` holds everything the pipeline
scripts need that is *not* the model: the quote-aware CSV reader, the numeric coercions
(`num`/`r2`/`r4`), the transient-failure retry, and `readAll` — the PostgREST paging
loop.

It exists because each of those had been copied by hand into three to seven scripts.
`readCSV` and `withRetry` were byte-identical across files; `splitCSVLine` was the same
algorithm written twice with different variable names, and a third time inline in
`web/make-fixture.mjs`. **`readAll` had seven separate hand-written copies** — seven
mitigations for the single failure this codebase fears most, that PostgREST caps a
response at 1,000 rows and returns the first page with no error at all.

Copies drift, and the drift is silent. Both bugs found on 2026-09-09 were exactly that:
the sectoral technical row was a third copy of a builder that had gained thirteen
columns elsewhere, and the test fixture's `select` was a second implementation of
PostgREST's that did not project columns. §7.2 rejects duplicate implementations of the
model; the same reasoning applies to a CSV parser and a paging loop.

`readAll` **requires** an `orderBy`, for reasons §11c records at length: a paged read
without a total order returns the right number of rows and the wrong ones, and no row
count will show it.

`readAll` takes an optional `onPage` callback so reads that fold into something smaller
stay streaming — the 800-day `prices_daily` window is over two million rows, and
materialising it before reducing it would hold both at once for nothing.

**Verified behaviour-preserving by output diff, not by inspection:** the full
`compute_and_publish.mjs --dry-run` output is byte-identical before and after, and the
loader dry run reproduces every recorded count exactly (universe 2,240; prices 2,277,516
of which 2,140,491 equity; fundamentals 6,477).

`web/src/loadScreens.js` deliberately keeps its own `readAll`: it runs in the browser
against the anon-key client, and importing a Node module into the bundle to save nine
lines would be the wrong trade. The cost of that choice is real and was paid — it
carried the missing-`ORDER BY` defect independently and had to be fixed twice — so the
fixture now refuses an unordered paged read, which is what makes `npm run check` catch a
regression in the copy rather than only in the original.

---

## 11c. The nightly job's first four runs — three defects, and what they had in common
*(2026-09-16)*

The nightly pipeline was scheduled on 2026-09-11 and failed on every run before this
change. Three different causes, and none of them announced itself:

| # | Date | Ran for | Cause |
|---|------|---------|-------|
| 1 | 09-11 | 80 min | Equities fetched by ISIN. Yahoo has never heard of an ISIN, so every one 404'd and retried. Fixed 09-11 (`meridian-yahoo-tickers.csv`). |
| 2 | 09-14 | 64 s | The "half-loaded table" guard fired: it saw 1,067 of 2,238 instruments with stored history. |
| 3 | 09-15 | 21 min | 1,009 instruments flagged for a deep re-pull, over the cap of 150. |

Runs 2 and 3 were the same code against the same unchanged data, one night apart, and
they disagreed about how much of the database existed. That disagreement is the finding.

**DEFECT 1 — paged reads without a total order.** `readAll` walked `range(from, from+999)`
with no `ORDER BY`. SQL makes no promise about which rows those are, and Postgres
genuinely varies it: `synchronize_seqscans` is on by default, so a sequential scan joins
one already in flight and starts wherever that one has reached. Fifty-five pages are
fifty-five separate queries, each free to begin somewhere else.

What makes this nearly undetectable is that **the row count stays exactly right**.
Offsets 0..N return N rows however the scan is ordered. The 09-15 read returned 54,817
rows — to the row, the number of bars the committed CSVs hold since 2026-08-01 — while
covering 1,553 of 2,189 instruments, roughly 40% of it duplicates. Every length check,
every "read N rows" log line and every row-count assertion passed. The daily fetch
concluded that 637 instruments, TCS and ITC and BHARTIARTL among them, had no recent
history and each needed five years refetched.

`orderBy` is now required by `readAll` and `readAllChunked`, and must be unique per row;
the web app's own paged reads take an order too, and the test fixture refuses a
multi-page read that has none. **The rule: a check that only counts rows cannot see
this class of bug at all.**

**DEFECT 2 — the corporate-action detector was a calendar.** It flagged any dividend or
split anywhere in the one-month sweep window. Across 2,238 instruments an ordinary month
holds ~335 ex-dividend dates, so it flagged 335 instruments on a quiet Tuesday — by
itself more than twice the re-pull cap. A dividend applied before our newest stored bar
was already in the fetch that produced that bar. Only an event dated *after* it can have
restated history we hold, and that is now the test.

**DEFECT 3 — the restatement epsilon was below the storage precision.** Everything the
pipeline writes goes through `r4`; the original five-year load did not, so a handful of
instruments still hold values like `0.330915`. Against a relative epsilon of 1e-6 the
rounding alone reads as a restatement — 4.5e-5, forty-five times the threshold, for two
numbers that are the same number. Those instruments would have been re-pulled nightly
forever. The stored value is now rounded the same way the fetched one was before they
are compared, which removes the class exactly rather than hiding it under a looser
epsilon.

**And one thing that was right.** The cap refused to act on 1,009 flags, which is why
the database was never refilled and no history was overwritten from a bad signal. But it
was a flat count, and a flat count assumes the job ran last night: eleven nights of
arrears carry eleven nights of ordinary corporate actions, and the cap would have
refused the catch-up forever — the guard becoming the reason the pipeline stayed broken
while looking like the reason it was safe. It is now an allowance per trading day of
arrears (40/day, floor 150, ceiling 400), which still refuses 1,009 without hesitating.
Deep re-pulls are also trimmed to the retention window, since Yahoo's smallest range
covering 1,100 days is `5y` and the ~700 surplus bars were being written only for that
night's prune to delete them — dead tuples being exactly what filled this database on
2026-09-10 (§11b).

**Two more, found by the verification run rather than by reading.** Fixing the three
above took the flag count from 1,009 to 255 and the "no recent stored history" count
from 637 to 1 — and made two smaller defects visible that the noise had been hiding.

**The newest bars had never settled.** The job runs at 14:30 UTC, which is 10:30 in New
York, so every commodity, index, FX and crypto bar it writes is an intraday snapshot of
a session still open. Yahoo settles them hours later. 86 of the 91 restatements the
verification run reported fell on exactly two dates — 2026-09-09, the last bar in the
committed non-equity CSVs, and 2026-09-15, the last bar the previous run appended — and
between them they accounted for **every commodity, currency, index and crypto
instrument in the universe**, at a mean of ~1%. Every night, forever, for the crime of
having been fetched before the close. Bars inside a four-day settlement window are now
rewritten rather than judged: an upsert of the settled value costs one row and fixes
what a five-year re-pull was being asked to fix. The append path used to skip any date
it already held, so a provisional value was never corrected at all.

**`r4` cannot hold a price.** `Math.round(0.000005 * 1e4)` is 0, so the daily fetch
would have written SHIB to the database as a literal zero — the exact defect migration
004 was written to fix, reintroduced from the other side, since widening the column
does nothing for a value already destroyed in JavaScript. `rPrice` is `r4` exactly at
or above 1 and keeps four significant decimals below it. It also ends a quieter
problem: `0.70815` sits a hair under the representable halfway point, so `r4` gave
`0.7081` where Yahoo gave `0.7082`, and seven instruments were flagged nightly on a
one-step disagreement.

**And the cap needed a better denominator.** Scaling it by the *median* instrument's
arrears failed on the first bimodal universe it met: a partially-completed run had left
half the instruments caught up to yesterday and half eleven days behind, the median
said four days, and 149 of the 163 corporate actions came from instruments nine days
behind. It is now the summed instrument-days of arrears — which is also the honest
model, since each instrument-day carries its own independent chance of an event — with
the binding term a flat share of the universe: 20% in one night. A feed change or a
partial load moves everything, not a fifth of everything, so 1,009 of 2,238 stays
refused.

**`check_pipeline.mjs`** covers all of it without a network or a database, and runs as
the *first* step of the nightly job: both defects it guards wasted the whole night
before saying anything. Its paging checks run against a fake database that reproduces
the synchronised-seqscan behaviour, and each check was negative-tested by reverting the
fix it covers.

---

## 11d. The workbook was reading frozen files
*(2026-09-16)*

The nightly pipeline ran green end to end for the first time on 2026-09-16 — and the
workbook it published was as of **2026-09-04**, twelve days behind the screens beside
it, with every check passing.

`compute_and_publish.mjs` runs with `--from-db`. `build_workbook.mjs` had no such
option: it read the committed price CSVs, which are frozen at the backfill and will
never advance. So it rebuilt, reformatted, verified and republished every night while
emitting the same numbers — and the gap widens by a day, every day, forever. The
nightly workflow already carried the warning in a comment above the compute step
("computing from them would republish the same screens every night while looking
entirely healthy"); the workbook was doing precisely that, one step below.

Three things came out of it.

**The read is shared now.** `readEquityPrices` in `meridian-io.js` is the one
implementation, used by both the compute step and the workbook. Copying the
`readAllChunked` walk into a second script would have been the §11a mistake made
deliberately, and the version being copied was three days old.

**`--from-db` refuses rather than falls back.** Missing credentials exit 1. A flag
whose failure mode is "quietly use the stale files" is the defect wearing a fix. The
build also asserts its own freshness: with `--from-db`, a newest bar more than seven
days old fails the step, because a stale workbook is invisible in its output — every
sheet renders, every check passes, only the date in the header is old.

**The workbook and the screens now agree by construction.** Both compute from the same
rows over the same 800-day window, so a number that differs between them is a real
disagreement rather than a difference of vintage. `DEFAULT_DB_WINDOW_DAYS` sits beside
`DEFAULT_RETENTION_DAYS` for the same reason: what matters is the 300-day gap between
them, and a check asserts it.

The workbook's private CSV parser — a fourth copy of `readCSV`, kept only because it
predated `meridian-io.js` — went with it. **Verified behaviour-preserving by output
diff, not by inspection:** the 2,006,341-byte payload is byte-identical before and
after, once the build timestamp is normalised.

**One check got sharper along the way.** The fake database in `check_pipeline.mjs`
rotated its rows by 7 between queries, which models an unordered read but not a read
ordered by a *non-unique* column — a group smaller than a page comes back correct
however it is rotated. Ordering by `universe_id` alone over many bars per instrument
is the same bug in a hat, and the fake said it was fine. It rotates by 811 now, and
ties genuinely cross page boundaries. Two checks that had been passing on known-broken
code now fail on it.

---

## 11e. Failure alerts — the two channels, and why one is not enough
*(2026-09-16)*

§6.5 has said since the beginning that `fetch_job_log` backs "failure alerts for the
daily and quarterly jobs". The table was written after every run and read by nothing.
The nightly pipeline then failed on four consecutive nights, and the way that was
discovered was a person opening the Actions tab and looking.

**Channel one — `notify.mjs --failure`, wired to the nightly job's `if: failure()`
hook.** Fast, and it names the step. It fires for any failing step including the
capacity check, and never on a green night.

**Channel two — `notify.mjs --watchdog`, on its own cron in `watchdog.yml`
(03:30 UTC / 09:00 IST, after the nightly run and before the market opens).** This is
the one that matters, because channel one can only fire when the job *runs* and fails.
It is silent when the workflow is disabled, when GitHub skips a cron under load, when
a dormant repository has its schedules suspended, and when a run succeeds while
publishing nothing. Every one of those has precedent or near-precedent here —
`daily.yml` spent a day disabled because the button to re-enable it does not render on
a phone, which is precisely the situation the owner travels in.

The watchdog asks the only question that survives all of them: **how old is the data
on the screen?** It runs from a workflow the nightly job cannot affect, so two
independent crons would both have to fail on the same night.

**Design rules, each one earned:**

- **An unconfigured alerter must not look healthy.** With no API key, `notify.mjs`
  still performs every check, still exits non-zero when something is wrong, and prints
  the full alert to the log. The failure mode of alerting is silence, so silence is
  never the answer to a real finding.
- **A broken alerter must not disguise the failure it was reporting.** The nightly
  hook is `continue-on-error: true`, so an undeliverable alert cannot rewrite which
  step the run's conclusion points at.
- **Only errors are mailed.** Warnings — a class lagging the rest, a two-year capacity
  trajectory — are printed as annotations. An inbox that receives something every day
  is one nobody opens, which is the state this replaces rather than repeats.
- **The staleness threshold is 4 days**, tolerating a weekend plus a holiday. An Indian
  holiday cluster can occasionally exceed it and produce one false alert. That is the
  right way round: a spurious mail costs a minute, and the silent pipeline cost four
  days.
- **A check that could not run is a finding, not a pass.** An unreadable capacity RPC
  reports itself rather than evaluating to healthy.

**`meridian-health.js` holds both halves, separated on purpose:** `collectHealth`
touches the database and does not judge; `evaluateHealth` judges and touches nothing.
Only the second needs testing, and it can be tested exhaustively with no network, no
database and no secret — 13 checks, each negative-tested by deleting the check it
covers. `db_report.mjs` now prints from the same two functions, so the report and the
alert cannot disagree about whether Meridian is healthy.

**Setup is the owner's, and until it is done the alerts degrade rather than lie:** a
Resend API key and the destination address go in `RESEND_API_KEY` and `ALERT_EMAIL`.
Resend's shared sender `onboarding@resend.dev` needs no DNS and is the default, so a
domain (§8) is not a prerequisite for mail to the account owner's own address —
anything wider needs the verified domain. Note that Resend's public documentation does
not spell that restriction out; if the first alert bounces, the response body is
printed in full in the run log and names the cause.

---

## 11f. The snapshot table that was never cleared
*(2026-09-16)*

Found by reading the capacity report the alerting work had just refactored:
`market_breadth_daily` held **508 rows** where every run publishes exactly **500**.

`compute_and_publish.mjs` replaces its snapshot tables wholesale — clear, then write.
`clear()` issued `DELETE ... WHERE as_of_date >= '1900-01-01'`, and four of the five
snapshot tables carry `as_of_date`. `market_breadth_daily` is keyed by `trade_date` and
does not. Deleting from it would therefore have errored, so it was left out of the
clear list and upserted only — and as the 500-day window slides forward, the dates
falling off the back were never removed. The chart the app draws carried eight points
the current computation does not produce, and the table grew by one row a night.

Nothing would have surfaced it. Every run logged `market_breadth_daily: 500/500`,
because 500 is what it *wrote*. The count of what was *there* appeared only in a report
nobody was comparing against the expected number.

`meridian-schema.js` now holds the list with the column each table is cleared by, and
three checks cross-reference it against `supabase-schema.sql`: that every `clearOn`
column exists on its table, that `market_breadth_daily` is in the list, and that every
table the publish step writes is one the clear step clears. All three were
negative-tested by reintroducing the original defect in both of its forms — the wrong
column, and the missing entry.

**The pattern worth naming:** a predicate that is valid for four tables out of five
fails on the fifth by erroring, and the cheapest response to an error is to exclude the
case that produced it. That exclusion is invisible afterwards. It is the same shape as
§11c's paged read — the count was right, so nothing complained.

---

## 11g. Egress, and the gauge that read 2% of 118%
*(2026-09-16)*

Egress was the last quota with a number in prose and nothing comparing anything to it —
"5GB bandwidth" in §6.5, exactly the state the 500MB storage limit was in on the day the
database filled up (§11b). Measuring it took one metered run to find a real problem and
one more to find the problem in the measurement.

**What the run measured:**

| step | down | requests |
|---|---|---|
| fetch | 5.0 MB | 2,270 |
| compute | 139.1 MB | 1,187 |
| workbook | 131.3 MB | 1,098 |
| **per run** | **275.4 MB** | |

275 MB × 22 weekday runs is **6.06 GB a month against a 5GB allowance — 118%.** Meridian
had been over its egress budget, silently, for as long as the pipeline had been working.

**And the gauge reported 2%.** Only `daily_fetch` wrote an egress tag, and `daily_fetch`
is 5MB of a 275MB night; the two steps that are 98% of the consumption were invisible to
the instrument built to watch them. A number that looks fine and measures the wrong
thing is worse than no number, and it is the same defect as §11c's row count — right
about what it counted, wrong about what it was for.

Every step now appends its meter to a workspace file. The capacity check runs last, sums
them, prints the breakdown, and persists the night's total as its own job-log row.
`daily_fetch`'s row is untagged: it describes one step and was never entitled to speak
for the night.

**The overage was fixed, not just reported.** `compute` and `build_workbook` each pulled
the same 800-day window, as separate processes; the second read bought nothing but a
chance to disagree. Compute caches what it read and the workbook uses it:

| | before | after |
|---|---|---|
| per run | 275.4 MB | **144.2 MB** |
| per month | 6.06 GB | **3.10 GB** |
| of allowance | 118% | **62%** |

Measured on the next run: the workbook step went from 131.3 MB in 1,098 requests to
**0.0 MB in 1 request** — that one request being the check that the cache is current.
Without it a stale cache would produce a workbook internally perfect and a day old,
which is precisely the failure §11d existed to fix. It also makes §11d's guarantee
stronger: the workbook and the screens no longer merely read the same window, they read
the same *read*.

Two things this does not cover, stated so they are not mistaken for covered: browser
traffic (at most 100 invited users reading ~6,700 published rows a session — small
beside the pipeline, but not zero), and Supabase's own accounting, which may differ from
what the client sees. The Management API would give the authoritative figure and needs a
personal access token; the self-measurement covers the dominant consumer today with no
new secret.

---

## 11h. The git price mirror — where "append-only" turned out to be the wrong rule
*(2026-09-16)*

The committed CSVs are the only copy of this data outside a free-tier database. They are
what made 2026-09-10 survivable, and they are what the research sandbox reads. Frozen at
the backfill, both got less true every night.

The rule carried into this was "append-only, because rewriting a 127MB dataset nightly
would bloat the repository". **Measuring it showed append-only was not the property that
mattered.** Three designs, on a real 42MB base file over 21 nights of real bars, taking
the pack git would actually push:

| | per night |
|---|---|
| append to the 42MB base file | 14,442,858 bytes |
| append to one growing file | 931,080 bytes, and rising |
| **one immutable file per run** | **45,587 bytes, flat forever** |

Git deltifies all three equally well *once it garbage-collects* — the gc'd repository
ends the same size whichever is chosen. What differs is every night in between: a commit
touching the base file writes and pushes a fresh ~14MB blob until a gc it does not
control deltifies it. A file written once and never reopened costs its own bytes and
nothing else. **317×, measured rather than reasoned about.**

**Watermarks are per asset class**, and that is not a preference: the committed equity
history ended 2026-09-04 and the four non-equity files ended 2026-09-09. One global
watermark at the later date would have skipped five days of equity bars — invisibly,
because a gap in a price CSV looks exactly like a market holiday.

**Corrections ride the same mechanism.** A deep re-pull rewrites history *below* the
watermark, so the mirror cannot find those rows by asking what is new; it has to be told.
`daily_fetch` writes the re-pulled list where `append_history` reads it in the same job.
The merge rule — base, then every append file in filename order, last value for a
(Key, Date) wins — is correct for a new bar, which collides with nothing, and for a
correction, which is meant to overwrite.

First run, verified: 16,662 bars — 14,437 new and 2,225 corrected, the corrections
reaching back to 2023-09-12 for the three instruments deep re-pulled that night. All five
watermarks now read 2026-09-16. `meridian-history.js` holds the merge rule as code and
`history/README.md` documents it, so the sandbox does not have to re-derive it.

---

## 11i. Inviting the first outside users — what "email invite" turned out to mean
*(2026-09-16)*

The owner invited several people to evaluate Meridian, and asked whether the email
invite function was working. Three separate things were wrong with that path, and only
one of them was a bug.

**There is no self-registration, and there never was.** §6.6 locks Meridian invite-only;
`Auth.jsx` carries no `signUp` call and the sign-in screen says so on its face. Anyone
told to "register" will reach a sign-in box they cannot get past. That is the system
working as specified — but "register" and "be invited" are different verbs, and only
one of them exists here.

**Supabase's built-in email cannot reach them at all.** Its documentation is explicit:
the default service "will refuse to deliver messages to addresses that are not part of
the project's team", and it is capped at **2 messages an hour**. So a dashboard "Invite
user" sent to a friend does not arrive late or unreliably — it does not arrive. Adding
each invitee to the Supabase team so that it would arrive is not a workaround: it hands
them the dashboard, and with it the database.

Custom SMTP is the real fix and needs a verified sending domain (§8, not bought).
Resend's shared sender cannot substitute — it delivers only to the Resend account
holder's own address. **Until the domain exists, this project has no way to send email
to anyone but its owner.** That is worth stating plainly, because two features now
depend on it: invitations, and "forgot password".

**And the invite link itself was a trap.** A Supabase invite establishes a REAL session
for an account with **no password set**. The app treated it as an ordinary sign-in, so
an invitee would land in Meridian, look around, close the tab — and never get back in,
because the primary sign-in path is a password nobody asked them to choose. The failure
happens *after* they are let in and is indistinguishable from success until their second
visit. Same shape as §11d and §11f: the output looks entirely healthy.

The fix reads `type` from the URL fragment rather than waiting for an auth *event* —
which event Supabase fires for an invite is not something its documentation states, and
a fix built on an untestable guess is not a fix. `invite`, `signup` and `recovery` all
force the set-password screen before anything else renders.

**What was built instead of email.**

- `invite_users.mjs` creates accounts through the Admin API with the password already
  set and the address already confirmed. No mail server is involved at any point.
- **A change-password control inside the app**, because an invited user arrives with a
  password somebody else chose and "forgot password" cannot help them — it sends a link
  this project cannot deliver. `updateUser` on a live session needs no inbox.
- The maintenance workflow gained an `invite` task, so accounts can be created from a
  phone.

**The public-repository constraint, and the guard it forced.** This repository is
public, so its Actions logs are world-readable. A script that generates passwords and
prints them is fine in a terminal and catastrophic in a public run log. `invite_users.mjs`
refuses to generate inside Actions unless `INVITE_PASSWORD` is supplied as a repository
secret — Actions masks secrets, and the owner already knows the value, so nothing needs
reading back out. One shared password per batch is a real weakness, accepted knowingly:
the alternative on a public repository is publishing distinct live credentials, and the
app can now change it from inside in two clicks.

**A check that passed for the wrong reason, caught by writing it twice.** The invite
checks drive the real URL fragment rather than a fixture hook, because mocking the event
would assert the guess rather than the behaviour. The first version navigated with
`page.goto()` changing only the fragment — a same-document navigation, so React never
remounted, the state initialisers never re-ran, and the page kept what the *previous*
check had left on screen. Its "an invite does not open the screens" assertion passed
because the recovery check before it had already opened the set-password screen. It
reloads now; reverting the fix fails both invite checks, and that assertion flips to
true — the trap, reproduced.

Browser checks: 29 → 36.

---

## 11j. Narrow screens
*(2026-09-17)*

Every browser check in this project had only ever run at 1680×1050. The first outside
users were about to open Meridian on phones, so it was measured at 390px for the first
time: **the document was 500px wide in a 390px viewport.** Every vertical scroll fought
a horizontal one, and the Currencies tab sat entirely off-screen — one of five asset
classes, unreachable.

**The rule, now asserted rather than eyeballed: the page never scrolls sideways. Wide
things scroll inside their own containers.**

The cause was narrow. The six tab strips were flex rows with no overflow handling and
children that shrink by default, so "Global Indices" squeezed onto two lines and
"Currencies" pushed the document wider than the screen. The tables — eighteen columns,
1,413px — were never the problem: they were already wrapped in scrollers. Hence a small
fix: `overflow-x: auto` on the strips, `flex-shrink: 0` on their buttons, and a
`clamp()` gutter so 24px of side padding on a desktop is not a tenth of the width on a
phone. The header's meta row also wrapped mid-phrase — "2138 stocks / loaded" — because
the count was a bare string in a flex row with nothing telling it to stay whole.

**Something that did not earn its place.** A media query tightening cell padding and
font size below 640px seemed obviously worth having. Measured: **4 of 18 columns visible
before, 4 after; 3 rows before, 3 after.** Column widths come from content, not padding.
The change did nothing, its comment claimed otherwise, and it was removed rather than
kept on the strength of the claim.

Three viewports are now checked — 360, 390 and 768 — asserting both that the page does
not overflow and that the table still scrolls inside its container, because fixing
overflow by clipping the data would be worse than the overflow. Negative-tested:
reverting the strip fix fails 360 and 390 and leaves 768 passing, which is right — the
tabs fit at 768.

**Not addressed, and worth knowing before the feedback arrives:** a phone shows four of
eighteen columns and the rest need a horizontal swipe within the table. That is inherent
to putting a dense table on a 390px screen, and a genuine fix is a different layout for
small screens, not a tweak. Browser checks: 36 → 42.

---

## 11k. Filtering by sector, and a scrollbar nobody could see
*(2026-09-28)*

Two things the first outside users asked for within a week of each other, both about
reaching data that was already on the screen.

**The sector filter existed and was the wrong shape.** There was a `<select>` above the
Stocks table listing every sector plus "All". It worked, and nobody found it: it sat in
the filter bar while every *other* column filtered from its own header, behind the
funnel icon. The one control that did not follow the pattern was the one being looked
for. It was also single-select — "IT **and** Financials" was not a question it could
answer — and it stayed invisible to the "*n* filters active" chip, so a sector filter
left on could silently narrow the table with nothing on screen saying so.

So the dropdown is gone and Sector filters from its column header like everything else.
That needed a second filter kind: `FILTERABLE_COLUMNS` entries were all min/max ranges,
and a sector is not a range. Entries may now carry `kind: "text"`, which renders
`TextFilterPopover` — a checkbox list of the values actually present in the loaded
universe, multi-select, with a search box (the live universe has **125 distinct
sectors**, so a bare list would be unusable). Selections are staged locally and applied
on Apply, so half-built selections do not re-render 2,138 rows. Applying with nothing
ticked clears the filter rather than emptying the table, because an empty table behind
an active filter chip is a dead end the reader has to guess their way out of.

Two smaller decisions worth recording. A row with a missing sector is bucketed under
`(unclassified)` and offered as a choice rather than dropped from the options — without
that, those rows match no choice and there is no choice that finds them, so they are
simply unreachable. (The live universe has none today; the bucket is there so that a
future one is not lost.) And the per-row predicate is now one shared `matchesColFilters`
used by all three filtering tables, rather than the same eight lines copied three
times — the two kinds cannot drift apart between screens.

**The scrollbar.** Each table lives in its own `70vh` scroller, so its scrollbar is the
only thing saying there are more rows below the fold, and the only handle for dragging
to them. It was styled `8px` wide with a thumb in `T.border` — the same colour as the
table's own gridlines, on a dark background. Technically present, effectively absent.

It is now full width and coloured `T.textDim` on `T.surface`. Two mechanisms, which do
not fight: a browser that understands `scrollbar-color` ignores the `::-webkit-`
pseudo-elements entirely, and one that does not ignores `scrollbar-color` and takes the
pseudo-elements. `scrollbar-width` is deliberately *not* set — `thin` would make the bar
narrower than the default, which is the opposite of the point. The tab strip keeps its
hidden scrollbar under both (§11j: a visible bar there costs a row of height on the
phone screens that have none to spare).

**What the browser checks can and cannot prove here.** The bar's *width* is not
measurable: headless Chromium draws overlay scrollbars, which take no layout space, so
`offsetWidth - clientWidth` is 0 whatever the CSS says. What is checked is that the rule
reaches the element and the browser accepted the colours (a rejected value computes to
`auto`), that the container really scrolls, and that the tab strip is still hidden. The
width check that remains — `scrollbar-width` is `auto` — passes on an unstyled page too;
it is a regression guard against a future `thin`, not evidence the fix works, and is
labelled as such.

**Also fixed here:** the harness now serves an empty stylesheet for Google Fonts instead
of fetching it. That request was its only dependency on the outside world, and behind a
TLS-terminating proxy it failed and reported two page errors that had nothing to do with
the app. The checks measure fallback fonts as a result, which is acceptable — none of
them assert on typography and the layout checks pass either way — and the run is now the
same offline as on.

Browser checks: 50 → 65. Negative-tested: making the categorical branch always match
fails four of the sector checks; removing `scrollbar-color` fails the colour check.

---

## 11l. Six red nights, three defects, and the alert nobody set up
*(2026-10-06)*

The nightly pipeline failed on **every one of its six runs** between 2026-09-28 and
2026-10-05. It was found by a person going and looking, a week later — which is the
same sentence §11e was written to make impossible, and the reason it did not work is
that `RESEND_API_KEY` and `ALERT_EMAIL` have still never been set. Every failing run
printed the alert it could not send, to a log nobody reads.

**What the week actually cost, measured rather than assumed.** Less than it sounds,
because the design's failure containment held: screens published **2026-10-02** carrying
data as of **2026-10-01**, so the app was one trading day behind (2026-10-02 was Gandhi
Jayanti; the only session genuinely missed was Monday 2026-10-05). The workbook was two
sessions behind, at 2026-09-29, and the git mirror likewise. No watermark advanced on
any failure, and the 2026-10-05 run had already upserted ~2,079 instruments' Monday bars
before it died, so the next successful sweep picks up the remaining ~138 untouched. The
header read `prices as on 01-10-2026` throughout: stale, and saying so.

Three independent defects, which is why six nights produced three different errors.

### 1. Two bars for one date, and Postgres refusing the upsert

Four of the six nights died in the fetch step, on the first currency pair reached:

```
Error: upsert EUR: ON CONFLICT DO UPDATE command cannot affect row a second time
```

Yahoo appends a **live, partial bar** for the session in progress, stamped with the
*current time*, beside the settled bar for the same exchange-local date stamped at local
midnight. For `EURUSD=X` the exchange timezone is Europe/London, so a run starting at
21:57 UTC sees one bar at `2026-10-04T23:00Z` (London 2026-10-05 00:00) and another at
`2026-10-05T21:57Z` (London 2026-10-05 22:57). **Both format to 2026-10-05.** A single
`INSERT ... ON CONFLICT DO UPDATE` may not touch the same row twice, so Postgres
rejected the whole batch and the step exited non-zero.

`barsOf` had assumed at most one bar per local date. It now keys on the date and takes
the **later timestamp**, which is the more recent observation of that day — the same
last-wins rule the git mirror merges on (§11h), and consistent with the settlement
window, which already holds that a bar inside it is provisional and gets rewritten
rather than judged (§11c). A `Map` rather than a de-duplicating pass, because re-setting
a key replaces the value and keeps the original position, so the rows stay in Yahoo's
chronological order.

It moved to `meridian-detect.js` to get tested. It is the *shape of the payload*, not the
mechanics of fetching it, and there was no way to assert anything about it while it sat
inside a script that cannot start without a database.

**Why it had never happened before, and the uncomfortable part.** Scheduled runs are
firing **five to seven hours late** — the cron is `30 14 * * 1-5` and the six runs
started between 18:32 and 21:57 UTC. GitHub delays scheduled workflows on shared
runners, and nothing in this repository can fix that. Every run that started near 14:40
UTC predated the collision window; every run that started after ~19:00 UTC hit it. The
defect was always there and the queue delay is what found it. The fix does not depend on
the schedule, which is the point.

### 2. One instrument of 2,238 turning a complete night red

The 2026-09-29 run did everything: 4,509 bars, screens published, workbook published and
uploaded, 3,363 rows mirrored and committed, retention pruned. Then `db_report` exited 1:

```
[error] job-failed: The most recent daily run did not succeed: swept 2238, +4509 bars, 2 re-pulled, 1 failed
```

**One instrument.** 0.04% of the universe, inside a 15% tolerance that exists precisely
so a dud instrument does not cost the other 2,237 their day (§11c). The tolerance let
the data through and the health check failed the run anyway.

This was deliberate — `check_pipeline.mjs` carried a check asserting exactly it, with a
comment reading *"Tolerating is not forgiving"*. The intent was right and the
consequence was not: a pipeline that goes red whether or not it worked is not a signal,
it is camouflage, and here it was literally the camouflage that four genuinely broken
nights hid behind. Had the only red runs been real, a week would not have passed.

`fetch_job_log.status` still says `failure` whenever anything missed, because the
watchdog reads it. What was missing is the *other* fact about that row — whether the run
published anyway — and `evaluateHealth` now takes a tolerated shortfall as a **warning**
(reported every night, in the report, with the counts) and reserves **error** for a run
that refused to publish. Tolerating is still not forgiving; it is just no longer fatal.

Carried as a tag in the message (`| published=tolerated`), parsed in the collect half,
exactly as the egress tag already is (§11g) — **not** as a third status value, because
`status` has a `CHECK (status in ('success','failure'))` constraint and widening it means
a migration that has to land before the code that writes the new value. That ordering
fails closed on a live pipeline, for a cosmetic gain.

### 3. A workbook verifier that assumed the screen was never empty

2026-10-02 fetched and published the screens, then failed building the workbook:

```
FAIL Golden Breakout rank 1: None   expected 1
FAIL Golden Breakout rank 0: 'Rank' expected 0
```

Nothing cleared gate 5 that day — 503 instruments through gate 1, 447 through gate 2,
436 through gate 3, **1** through gate 4, **0** through gate 5, with breadth at 49.8% and
new lows outnumbering new highs 242 to 76. An empty Golden Breakout screen is a market
outcome, not a fault; the five gates are strict and the candidate count had already
thinned from 12 on 2026-09-25 to 3 on 2026-09-29.

The two rank checks read `A2` and `A{len+1}`. With no candidates that is a blank cell and
the header, so a **correct** workbook failed verification and the publish step was
skipped. They are now guarded — and the empty case is still *checked*, not skipped: the
first data row must be blank, because a screen that is empty and a screen that silently
lost its rows look identical from a row count. (The same checks were also degenerate at
*one* candidate: both labels and both cell references collapsed to `A2`, so 2026-09-29
printed `ok Golden Breakout rank 1` twice. First and last rank are now distinct checks.)

### Verified in production, 2026-10-06

The pipeline was dispatched by hand at 10:17 UTC, after the Indian close rather than
during the session, because publishing an intraday snapshot stamped as a close is the
thing §5 forbids. Every step green, and **all three fixes were exercised for real**:

- **Fix 1** — fetch completed, 2,238 swept, +5,132 bars, no upsert error. All five asset
  classes `as of 2026-10-06 (0 days old)`. Partly circumstantial: 10:38 UTC is outside
  the 19:00–22:00 window that produces the collision, so this shows the refactor is
  sound rather than that the collision is handled. The deterministic proof is the unit
  check; tonight's scheduled run lands in the window again.
- **Fix 2** — exercised, because one instrument failed again (the third night running):
  `[warning] job-failed: The most recent daily run published with instruments missing`.
  Warning, not error; the run went green. On the old code this night would have been red
  for the fourth time in six.
- **Fix 3** — exercised the same day it shipped. `gate 5: 0` again, and
  `ok Golden Breakout is empty, and the sheet says so`. The condition that broke
  2026-10-02 recurred within four days.

Backlog cleared in one run: the mirror commit carries **10,916 bars (9,504 new, 1,412
corrected)**, and 2026-10-05 landed for the full priced universe of 2,089 equities — the
~138 instruments the dead run never reached self-healed exactly as the no-moving-watermark
design intended. Workbook published as of 2026-10-06. Database 210 MB of 500 MB (42.0%),
egress unchanged at ~2.94 GB/month of 5 GB.

One cosmetic defect the same report exposed: the recent-jobs list printed `FAIL` for the
tolerated row and `^ the most recent run did not succeed` beneath it, while the health
block two screens down called it a warning. The report contradicted itself. There are now
three marks — `ok`, `part`, `FAIL` — and the note under a tolerated run says it published.

### What was added

Pipeline self-checks 89 → 99: six on `barsOf` (one row per date; a live bar and a settled
bar collapsing; the later observation winning; order preserved; a gap staying a gap; and
the pre-existing rule that a date is the exchange's, not UTC's), three on the tolerated
distinction including the tag round-trip beside the egress tag, one asserting
`daily_fetch` decides tolerance *before* it writes the row it has to appear on, and one
on the verifier's guard. Negative-tested: all six of the new or changed assertions fail
when their fix is reverted, including the source check, which catches the tolerance
boundary drifting from `<=` to `<`.

**Still open, and it is the one that matters.** Alerting remains unconfigured. Every fix
above shortens the next outage; none of them shortens the time before someone hears
about it.

---

## 11m. The market was shut and we wrote 693 sessions anyway
*(2026-10-06)*

Found by reading the git mirror while verifying §11l, which is the first use the mirror
has been put to beyond existing. The question was innocent — which instruments failed
three nights running — and the answer was something else entirely.

**2026-10-02 was Gandhi Jayanti. The NSE was closed. The database holds 693 equity bars
for that date.** Every single one of them:

- volume **null**
- high **==** low **==** close
- close **identical** to the instrument's 2026-10-01 close

```
equity,INE002A01018,2026-10-02,1167.7,1167.7,1167.7,     <- RELIANCE, Oct 1's close
equity,INE040A01034,2026-10-02,721.2,721.2,721.2,        <- HDFCBANK, Oct 1's close
```

693 of 693 matched that shape. Not a sample — all of them. Yahoo emits a placeholder bar
for an exchange holiday, carrying the previous session forward with no volume and no
range, and the pipeline had always written them as real trading days.

**It is not one holiday.** The same artifact appears in the mirror on at least eight
earlier dates — 2026-09-14 (932 bars), 2026-06-26 (213), 2026-05-28 (212), 2026-05-01
(118, Maharashtra Day), 2026-01-15 (124), 2025-03-18 (141), 2024-01-15 (47) — **5,834
such bars across the 171,684 equity bars the mirror holds.** Confirmed independently
against live Yahoo: `RELIANCE.NS` over a one-month window returns 22 bars of which
**2 are placeholders**, which is exactly the two NSE holidays in that window.

### The rule, and why both halves of it are load-bearing

**A day on which nothing traded is not a trading day.** A bar is dropped when it has no
volume **and** no range. Neither half works alone:

- *No volume alone* would delete **every FX bar ever fetched** — Yahoo reports no volume
  for currency pairs at all. `EURUSD=X` has null volume on all 22 of its real bars.
- *No range alone* would delete a genuine **single-trade day** on an illiquid stock,
  where high == low == close is the honest record of one print.

Together they say nothing changed hands and the price did not move, which is a closed
market — or a halted instrument, where dropping is equally right, because a day with no
trades has no price to record. Measured against live payloads across all five classes:
the rule removes the two NSE holidays from `RELIANCE.NS` and `HDFCBANK.NS` and touches
**nothing** in FX, gold, the S&P, the Nifty or bitcoin. Nifty 50 needs no help — Yahoo
gives an index a proper null close on a holiday, which the pre-existing gap rule already
dropped, which is part of why this went unnoticed: the headline index looked right.

And conservative where it cannot see: if Yahoo returns no high or low, the bar is kept,
because absence of a range is not evidence of no range.

The count is now printed. A holiday takes several hundred bars out of a night's payloads
and that should be a line in the log, not a number that quietly fails to appear.

### What the existing rows cost, and what has not been done

The ingestion fix stops new ones; **the rows already stored stay**, because the sweep
upserts and never deletes, so they age out only with the 1,100-day retention window.
What a flat zero-volume bar inside a window does: an SMA spans one fewer real session
than its name claims, RSI gains a zero-change period, and — the one that matters for the
screens — the volatility-contraction gate reads a zero-range day as contraction it did
not earn, which can only make a breakout signal easier to fire, not harder.

The DB-wide count is not knowable from here; 5,834 is what the mirror holds, and the
mirror is skewed toward deep re-pulls, which carry full retained history and therefore
accumulate holidays. **Deleting production rows is not something to do unannounced**, so
it is reported rather than done: a `DELETE FROM prices_daily WHERE volume IS NULL AND
high = low AND low = close` is the whole of it, and it belongs behind a maintenance
option with a dry-run count first.

Self-checks 99 → 104. Negative-tested in both directions, which is the only way to test
a conjunction: dropping on no-volume alone fails the FX check, and dropping on no-range
alone fails the single-trade check.

**A note on the test helper, because it nearly hid this.** `payload()` in
`check_pipeline.mjs` defaulted an unspecified bar to `h = l = c` and `v = 0` — which is
precisely the shape of a holiday placeholder. The moment `barsOf` learned to drop those,
five existing checks began asserting against an empty array. They failed loudly, so no
harm done; but a fixture whose defaults are indistinguishable from the pathology is a
check that cannot see it. Unspecified bars now get a range and a volume.

---

## 11n. Three questions today's checks left open, and the holes in the answers
*(2026-10-06)*

§11l and §11m each ended on something unmeasured. This closes all three.

### How many placeholder bars are actually stored

§11m could say 5,834 of the 171,684 equity bars in the git mirror and nothing about the
1.39M in the database, because the mirror is skewed toward deep re-pulls, which carry
full retained history and therefore accumulate holidays. The delete-or-wait decision
needs the real number and there was no way to ask for it from outside the pipeline.

The obstacle looked like SQL: the defining test is `volume IS NULL AND high = low AND
low = close`, and PostgREST cannot compare two columns. **Measuring the mirror dissolved
it.** Of its 171,684 equity bars:

| | flat | has a range |
|---|---|---|
| **no volume** | 5,784 | **0** |
| **has volume** | 2,765 | 163,135 |

Not one no-volume equity bar has a range. For equities, "no volume" and "placeholder"
are the same set, so a plain `volume IS NULL` count — one `head` request with an inner
join to `universe` for the asset class — is **exact**, not an approximation. Equities
only, because Yahoo reports no volume for currency pairs at all and indices and
commodities are mixed.

That table also retro-justifies §11m's conjunction with a number: **2,765 bars are flat
*with* volume.** Those are real single-trade days on illiquid stocks, and a
no-range-only rule would have deleted every one of them.

`db_report` now prints the count nightly whether or not it is a finding, because the
number is the input to a decision rather than an alarm. What *is* an alarm is a
placeholder dated **after** the fix shipped: deep re-pulls rewrite old history and those
bars are dropped on the way in now, so nothing at any date should ever arrive as a
placeholder again. If one does, the drop in `barsOf` is not holding, and that is an
error. The check verifies my own fix in production every night and goes quiet once the
residue is old.

The count query is new, untested against the live schema, and deliberately **cannot fail
a night on its own** — it degrades to the existing `unreadable` warning, like the
optional capacity helper.

### Which instrument keeps failing — and the answer is that none of them does

29 September, 2 October and 6 October each reported exactly `1 failed`, and §11l went
looking for the symbol, found the holiday bars on the way, and never came back. The
honest reading of three identical counts is a ticker that is quietly dead.

**It is not.** The mirror settles it without reading a single log:

```
2026-09-30: 2089 priced equities     identical sets 09-30 vs 10-01: True
2026-10-01: 2089                     identical sets 09-30 vs 10-05: True
2026-10-05: 2089                     present 09-30, absent on both later days: 0
```

Every one of the 2,089 priced equities has a bar on every real trading day. An
instrument that kept failing would be absent from all of them; an instrument that failed
once was **backfilled by the next successful sweep**, which is the no-moving-watermark
design doing exactly what §11c claimed for it, observed rather than argued.

**The limit of that test, stated rather than glossed.** It can only see instruments that
have price history. An instrument whose ticker resolves but whose fetch has *always*
404'd would fail every night and never appear in the mirror at all, so a persistent
failure confined to the 149 equities with no stored history is still possible. That is
the cohort §9 item 3a is already about.

So the symbols now ride in the job-log message (`| failed=MONOLITH,QLINE`, capped at ten
with a `+N`, parsed back out the same way the egress and tolerated tags are). They were
only ever in the fetch step's stderr, several hundred log lines above the report that
counts them, and `db_report`'s message column was clipped at 70 characters — showing a
count and withholding the answer to the question the count raises. Widened to 110.

### The hole the warning level opened, closed

§11l demoted a tolerated shortfall from error to warning, and that was right for a
transient miss and **wrong for a shortfall that never heals**. The entire argument for
tolerating one is "tomorrow's sweep picks them up"; by the third night that argument is
simply false, and the warning would have repeated nightly forever.

Three consecutive sweeps that published with instruments missing is now an **error**,
naming the instruments that failed on *every* night of the streak — the intersection, not
the union, because the instruments that come and go are the transient ones and naming
them as repeat offenders would send someone after the wrong thing. The finding points at
`resolve_tickers.mjs` or deactivating the instrument.

**Why a red run here is fair, where §11l's was camouflage.** The old red was unavoidable
and uninformative: any single transient miss, forever, with no action available. This one
names a specific instrument, has a specific remedy, and clears the moment one sweep comes
back clean. A red that a person can act on and close is a signal; a red that is simply
the pipeline's resting state is not.

Two mechanical details that decide whether it works at all:

- **The streak counts sweeps, not rows.** Each night writes two job-log rows — the sweep
  and the pipeline total — and reading the clean pipeline row between two bad sweeps as a
  good night would make the threshold unreachable. The discriminator is the egress tag: a
  sweep row never carries one and the pipeline row always does, which `daily_fetch`
  documents at its insert and which is now load-bearing rather than incidental.
- **Twelve rows collected, not five.** Two rows a night meant five rows was barely two
  nights, and a three-sweep rule cannot see three sweeps in two nights. `db_report` still
  prints five, which is as many as a person reads.

**What this does to tonight.** Nothing: the 29 September and 2 October rows predate the
tolerated tag, so they do not count as tolerated and the streak currently stands at one.
The threshold can first be reached on the third *tagged* night, which leaves two nights
to see the symbol and act before anything goes red.

Self-checks 104 → 114. Negative-tested, each rule against the specific mistake it
prevents: removing the egress discriminator breaks the streak on interleaved rows,
disabling the escalation leaves three bad nights as a warning, swapping the intersection
for a union names one-off instruments as repeat offenders, and dropping the fix-date
guard makes historical residue raise a nightly error.

---

## 11o. The first night with the new instruments on, including one that blinded itself
*(2026-10-06, 19:41 UTC)*

The scheduled run started at **19:41 UTC — inside the 19:00–22:00 window** where Yahoo
serves both a settled and a live bar for the same London date, and the fetch step
completed clean. **§11l's first fix is now conclusively verified**, not merely
circumstantially: that is the exact condition that killed four nights, met and survived.
Every step green, all five classes current, 2,404 bars appended.

### Two of today's instruments worked on their first night

```
part 2026-10-06 20:05  daily  swept 2238, +2404 bars, 0 re-pulled, 1 failed | failed=ASHIKA | published=tolerated
^ the most recent run published with instruments missing; tomorrow retries them
[warning] job-failed: ... 1 failed | failed=ASHIKA | published=tolerated (2 nights running)
```

The symbol is in the row (§11n), the streak counter reads **2 nights running**, the mark
is `part` rather than `FAIL`, and the note beneath it no longer contradicts the health
block two screens down. Exactly as designed, including the prediction that nothing would
go red tonight.

### The one that failed, and it failed by blinding its own diagnostic

```
integrity
    placeholder bars: not measured (the count query did not run)
health
    [warning] unreadable: Could not read: placeholder bars:
```

**The reason is empty.** Not truncated — empty. `head: true` issues an HTTP HEAD request,
a HEAD response carries no body by definition, and PostgREST writes the reason for a
rejection *in the body*. The query asked for a count in the one way that guarantees any
error about it arrives with nothing written on it.

So the query is gone, and with it the embedded join it needed. Equities are now
identified by **excluding** the other classes — `universe_id=not.in.(...)` over the ~100
non-equity instruments against ~2,138 equities, a short URL, no relationship for
PostgREST to infer, one request for both the count and the newest date, and an error
that comes back legible. It degraded to a warning exactly as it was built to, which is
the one part of this that went right: a new measurement could not fail a night.

**The lesson is narrower than "test it first" and worth keeping**: a diagnostic that
cannot report its own failure is worse than no diagnostic, because it consumes the slot
where the answer should have been. Pinned by a source check — `head: true` in that block,
an unguarded `e.message`, or a return to the embedded join each fail it.

### A correction: ASHIKA *is* a persistent failure

§11n concluded that nothing was persistently failing, on the evidence that the sets of
priced equities on 2026-09-30, 10-01 and 10-05 are identical. The new tag named the
instrument on its first night, and the conclusion does not survive it:

| | |
|---|---|
| ASHIKA (Ashika Global Securities, `INE094B01013`) | **5 bars in the mirror, newest 2026-09-15** |
| `ASHIKA.BO`, `ASHIKA.NS`, `543766.BO`, two name variants | **HTTP 404, every one** |

Yahoo has stopped serving the instrument on every candidate form. It has failed every
night since mid-September and will keep failing.

**Why the mirror test missed it, stated properly.** §11n's caveat said the test could
only see instruments with *price history*. The accurate caveat is instruments with
*recent* price history: ASHIKA has five bars from mid-September, so it was absent from
all three comparison sets and the "identical sets" test never looked at it. The sets
being identical proves that nothing which was reporting on 09-30 stopped reporting — it
says nothing at all about an instrument that had already stopped.

The remedy is not a ticker. There is no working ticker. It is
`update universe set status = ... where identifier = 'INE094B01013'`, a production row,
so it is reported rather than done — and §11n's streak rule reaches its threshold on the
**third tagged night**, which puts a red run on Thursday unless the instrument is
deactivated first. That is the rule working as intended: a red that names one instrument,
carries its remedy, and clears when the remedy is applied.

### A fifth defect, found the same way: the mirror silently stops short

Tonight's mirror step reported `+0 bars after 2026-10-06` for all five classes and
committed nothing, despite the sweep having appended 2,404 rows.

The per-class watermark is a **date**, and §11h's two mechanisms are "bars newer than the
git copy" and "full history for deep re-pulled instruments". A bar that arrives late for a
date the mirror has *already* passed falls between them. Concretely: the mirror holds
**2,029** equity bars for 2026-10-06 and the database holds ~2,089 — the ~60 instruments
that reported after the first run of the day are in the database and will never reach git.

This is systematic, not an artifact of running twice today. An instrument whose bar for
day D lands on day D+1 is upserted by the next sweep, and the next append then looks for
bars *after* D and does not find it. Over months the mirror drifts quietly short of the
database it exists to copy. Reported, not fixed: the fix is a watermark that remembers
what it has written rather than how far it has got, and that is a change to §11h's
design rather than a patch to it.

Self-checks 114 → 116.

---

## 11p. The number, the red run that was meant to happen, and a finding that guessed
*(2026-10-07)*

### The placeholder count, finally measured

```
integrity
    7,492 equity bars have no volume and no range — holiday placeholders, newest 2026-10-05, all predating the fix
```

**7,492**, against the 5,784 the git mirror held. §11n warned the mirror was a skewed
sample because deep re-pulls carry full retained history; it was skewed by about 29% —
in the direction predicted, by more than guessed. The `not.in` rewrite works, and
`newest 2026-10-05` is before the 2026-10-06 fix date, so no finding is raised: the drop
is holding. That is the input the delete-or-wait decision was missing.

(2026-10-05 is a trading day, not a holiday. Those are halted or untraded instruments —
the case §11m said the same rule covers, because a day with no trades has no price to
record whether or not the exchange was open.)

### The red run was the point

The streak rule escalated on its third night exactly as designed. Everything published
first — fetch, screens, workbook, mirror, prune — and then the capacity check failed:

```
[error] job-failed: 3 sweeps in a row have published with instruments missing, so they
are not healing: swept 2238, +4472 bars, 1 re-pulled, 1 failed | failed=ASHIKA | published=tolerated
```

A red run that names one instrument, carries its remedy, and clears when the remedy is
applied. ASHIKA is dead on every candidate ticker (§11o) and the fix is one row in
`universe`. Until then every night is red, which is the rule working rather than failing.

### And a finding that guessed, which is worse than one that fails

The same message ended:

> *A different set each night, so look for a shared cause rather than a ticker.*

**While printing `failed=ASHIKA`.** Two sentences apart, in the same finding, pointing
the reader away from the instrument it had just named.

The streak's three sweep rows were 10-07, 10-06 20:05 and 10-06 10:38 — and the last of
those ran on `6080b9e`, *before* the `failed=` tag existed. Its symbol list was therefore
empty, the intersection with an empty set is empty, and `recurringSymbols` returned the
same empty array it returns when the sets genuinely do not overlap. The message then
asserted the second meaning.

**"No symbols in common" and "no symbols written down" are different facts, and the code
returned one value for both.** It now intersects only over the rows that recorded
symbols and reports how many that was, so the finding has four things it can say:

| | |
|---|---|
| an instrument on every night that recorded symbols | name it, point at `resolve_tickers.mjs` or deactivation |
| no night recorded any | say so — the symbols are only in each fetch step's log |
| every night recorded, nothing shared | a different set each night; look for a shared cause |
| some nights blind, the rest share nothing | *a single stuck instrument is not ruled out* |

Last night's real data falls in the first row: two of the three nights recorded ASHIKA,
so the finding now names it and says it saw two nights. The general lesson is the one
§11o already paid for once in a different costume — **a diagnostic may say it cannot
tell; it may not guess and sound certain.** That one reported an empty reason; this one
reported a confident wrong one, which is worse, because an empty reason at least looks
like a bug.

Negative-tested by reverting to the shipped behaviour: all three new checks reproduce the
exact sentence production printed.

### 2026-10-07 has no equity close, and dropping it is right

Only **6** of 2,089 equities got a 2026-10-07 bar, while all four other classes got full
counts. Not a holiday — Reliance traded 11.9M shares. Yahoo is serving the 10-07 NSE bar
with a real high, low and volume and **`close: null`**, and `adjclose` is null too:

```
RELIANCE.NS  2026-10-06  close=1218  adjclose=1218  vol=18003127
RELIANCE.NS  2026-10-07  close=null  adjclose=null  vol=11878971
```

There is no close to store. `barsOf` dropping the bar is the pre-existing gap rule doing
its job — "a gap, never a fabricated bar" — and it self-heals: nothing is stored for
10-07, so the next sweep upserts it the moment Yahoo publishes. The screens honestly read
one day behind for equities while the other four classes are current, a 1-day skew that
sits under the `class-skew` threshold, correctly.

Worth recording because the shape invites the wrong fix. A bar with a real high, low and
volume looks like a bar we are throwing away, and the obvious patch — fall back to
`adjclose` — was checked before being written and `adjclose` is null in exactly the same
rows.

### Two incidental confirmations

**The EUR collision is a nightly event, not a one-off.** At 22:50 UTC `EURUSD=X` returns
**two bars both dated 2026-10-07** — the settled 1.12535 and a live 1.12045. §11l's fix
is load-bearing every evening the job runs late, which is every evening.

**The holiday placeholder arrives with volume `0`, not null.** Live, `RELIANCE.NS` on
2026-10-02 reads `close=1167.70, vol=0` — the same close as 10-01. The rule tests
`!q.volume?.[i]`, which catches `0` as well as `null`; the stored rows show null because
the writer maps `0` to null. Had the test been `=== null` it would have caught nothing.

Self-checks 116 → 119.

---

## 11q. Health check, 2026-10-28 — and ASHIKA dropped
*(2026-10-28)*

Eleven days on. The product is fine: screens and workbook published every trading day,
all five classes current, database 210.8 MB of 500 (42.2%) tracking to a ~2029 ceiling.
The 2026-10-19 `ubuntu-latest` migration passed with no observable effect: nine nightly
runs since have built and verified the workbook.

> **Corrected 2026-10-29.** This entry originally called that migration "the one item
> with a deadline", and the health check of 2026-10-17 ranked pinning the runner as the
> most urgent action open. **The stated reason was false.** It was that
> `verify_workbook.py` depends on LibreOffice and a new image would change its version
> underneath the workbook build.
>
> There is no LibreOffice in this project's CI — not in any workflow, not in
> `verify_workbook.py`. §2.2.2 had already established why, and `requirements.txt` says
> it in the dependency list: `formulas>=1.3 — evaluates the workbook in pure Python,
> standing in for LibreOffice`. The project solved this at the start and wrote it down;
> the claim came from generic spreadsheet guidance applied without reading the
> repository, and was presented as a dated risk to act on.
>
> **What the image can actually affect is small**, because the toolchain is pinned by
> the actions rather than inherited from the OS — `node-version: "22"` in six workflows
> and `python-version: "3.11"` in three. What is left is what nothing pins: the
> preinstalled git, the certificate store, system libraries if a dependency ever needs
> compiling. Real, but not a deadline.
>
> **Also unverified, and said as though it were not.** "Passed without incident" is
> evidence about outcomes, not about the image: the version appears only in each run's
> `Set up job` header, which is not reachable through the API used here. The migration
> may have happened harmlessly or may not yet have reached this repository.
>
> Runner pinning is therefore withdrawn as an action rather than deferred. The one real
> item in that area is unrelated to Ubuntu: every run warns that `actions/checkout@v4`
> and `actions/setup-node@v4` target Node 20 and are being force-run on Node 24, which
> is the actions' own runtime and wants a bump to `@v5` eventually. No deadline is
> claimed for it.

Three things are not fine, and only one of them is what the alarm says it is.

### The watchdog has been red for a week over a single night

```
[error] egress-over: 262 MB per run x 22 runs = ~5.62 GB/month of 5 GB (112%)
```

Actual steady state is **137 MB a run — 59%**, and has been every night but one:

```
egress, recent runs
  2026-10-26   137 MB     2026-10-21   137 MB
  2026-10-23   137 MB     2026-10-20   262 MB   <-- the only one
  2026-10-22   137 MB     2026-10-19   137 MB
```

What happened on 2026-10-20, from that run's own meter:

```
  compute      132.3 MB down in 1,129 requests
  workbook     124.7 MB down in 1,041 requests     <-- normally 0.0 MB in 1 request
  TOTAL        261.7 MB
```

The workbook re-read the whole 800-day window from the database instead of taking
compute's cache — **§11g's original 118% failure mode, for exactly one night.** The
cache is validated and refused when the database disagrees with it, so this may well be
the safety behaviour working rather than breaking; what is not known is what disagreed.

**The gauge, though, is the thing to look at.** §11g chose the *worst* recent run to set
the projection, deliberately, so a bad night could not be averaged away. It has no decay:
one outlier pins the error for as long as it stays inside the ~6-run window, which here
is over a week of red on a quota that is at 59%. A gauge that cannot tell "this happens
every night" from "this happened once, eight days ago" is reporting the wrong thing, and
the cost is the same cry-wolf failure §11l was about — a red that is permanently on is
not a signal. Worth a rule that distinguishes a recurring overage from a single spike;
not changed here, because the health check was the ask.

### The placeholder count has stopped working

```
[warning] unreadable: Could not read: placeholder bars: canceling statement due to statement timeout
```

The `not.in` count from §11n returned 7,492 on 2026-10-07 and 7,347 on 2026-10-16, and
now times out. Warning-level by design, so it cannot fail a night — but the integrity
number it exists to produce is no longer being produced. (Last good reading, 2026-10-20:
**7,327, newest 2026-10-05** — so the placeholder drop has held for 22 days.)

### The mirror has effectively stopped taking equities

§11o's gap, measured again and far worse:

```
2026-10-16  1,254     2026-10-22   37     2026-10-26    8
2026-10-19     51     2026-10-23   22     2026-10-27    6
2026-10-21     46
```

**~27,305 equity bars missing since 2026-10-07**, against ~2,089 expected a day, and the
daily intake is now single digits. The database self-heals by backfilling on later
nights; the mirror's date watermark has already moved past those dates and cannot. The
independent copy §11h exists to provide has not meaningfully existed for equities for
three weeks.

### ASHIKA, dropped

Authorised conditionally — *"you can drop Ashika if it is isolated"* — so isolation was
checked rather than assumed:

- `ASHIKA.BO`, `ASHIKA.NS` and `543766.BO` all return **HTTP 404**, 22 days after it went
  dark and unchanged from §11o's reading
- every recorded night reports exactly **`1 failed`** — no second instrument comes and goes
- the §11n intersection over six nights names **only** ASHIKA

Dropped by removing its row from `meridian-yahoo-tickers.csv`, which is the honest
statement of the fact: there is no Yahoo ticker for this instrument. `yahooTickerFor`
then returns null, the sweep skips it with the other 48 unmapped equities and never
counts it as a failure, and the tolerated-shortfall streak clears on the next run. The
20%-unmapped guard is nowhere near (49 of 2,138, 2.3%).

Chosen over `update universe set status = ...` because it needs no production write, is
reversible in a commit, and is self-consistent: a future `resolve_tickers.mjs` run tries
all four candidates, gets four 404s, and leaves it out again.

---

## 11r. Three fixes: the mirror, the gauge, and the query that timed out
*(2026-10-28)*

The three open items from §11q, built.

### 1. The mirror now diffs on key and date, not on a date watermark

§11h mirrors "bars newer than the git copy", per class, by date. That can only ask *is
this newer than the furthest I have got* — and the answer is useless when a bar arrives
late for a date already passed. Yahoo publishes the NSE close hours or days after the
run that first mirrored that date; the database picks it up on a later sweep; the
watermark has moved on and the bar is unreachable forever. Measured: **~27,305 equity
bars missing across three weeks, with the daily intake down to single digits.**

Every run now also re-examines a **trailing window** and emits whatever the mirror does
not already hold in it. `heldKeys` builds the set of `Key|Date` the committed files
already carry from a cutoff onward, and the read skips anything in it.

Two questions, one read: the window start and the class watermark, whichever is
**earlier**. A class far behind is still caught up in full — that is what the watermark
was protecting and it keeps doing it — while the window catches the late arrivals the
watermark cannot see. The overlap costs bytes, not duplicate rows.

Ten days by default: a week plus a long weekend of lateness, ~22,000 rows and ~3.5 MB
against a ~137 MB night. `MIRROR_WINDOW_DAYS` widens it, which is how the backfill runs
— a new `backfill-mirror` task in the maintenance workflow sets the window wide enough
to reach the oldest missing day and lets the ordinary nightly path do the work. Nothing
one-off happens, which is the point: a script written for a single occasion is a script
nobody has ever run twice.

The scanners moved to `meridian-history.js` to be testable, which is the same move
`barsOf` made in §11l. They read the files as **text**, never as parsed rows — the
equity base files hold 2.1 million bars and `readCSV` would build an object for each —
and check the date before extracting the key, so bars outside the window cost one
comparison and no allocation.

**Corrections are deliberately not filtered by `held`.** A deep re-pull exists to
overwrite what the mirror already has; suppressing it because it is already there would
invert its purpose. Asserted by a check that reads the corrections pass and fails if
`held` appears in it.

### 2. The egress gauge projects from the mean, not the worst run

The watchdog spent eight days red on `egress 112%` while the allowance sat at 59%. One
night — 2026-10-20 — had the workbook re-read the 800-day window instead of taking
compute's cache (**124.7 MB against its usual 0.0 MB**, 261.7 MB for the run), and the
rule took the worst run in its window with no decay.

**The month's total is the number of runs times the average run, so the average is what
decides whether the month fits.** The worst run answers "what if every night were the
worst night", which is a different question, and answering it instead overstates
whenever there is any variance at all.

The original rule chose the worst deliberately, so a quiet run could not average away a
ruinous one. **That concern turns out not to apply here**, and the reason is worth
writing down: a metered row is written by the capacity check at the *end* of a run, so a
run that died early never writes one and every sample is a completed night. There is no
quiet Saturday in this data.

A spike is now its own finding at warning level — named, dated, with the average beside
it — and says in as many words that it is a spike to explain rather than an allowance
being exceeded. A sustained overage is still an error, and does not also cry spike.

**A bug caught while writing it, which is why the test exists.** `evaluateHealth`'s
`limitMb` option is the **500 MB database ceiling**. The first draft passed it into the
egress calculation, where it would have read an ordinary 137 MB night as ~590% of
allowance. The two limits differ by a factor of ten and share a shape; there is now a
check that measures a 137 MB night with `limitMb: 500` set and fails if any egress
finding appears.

**And a test that was wrong rather than the code.** "An overage half the nights is an
error" asserted an error for an alternating 300/137 pattern. That averages 218.5 MB —
4.80 GB over 22 runs, **94%**, which genuinely fits. The check is kept, pointing the
other way, because "half the nights are over" is exactly the intuition the mean exists
to correct.

### 3. The placeholder count, asked in a shape the database can answer

`canceling statement due to statement timeout`, after working twice. The reason is in
the schema: **the only index on `prices_daily` is the unique btree on
`(universe_id, trade_date)`, and nothing indexes `volume`.** Any question phrased as
"all rows where volume is null" is a sequential scan of 1.4 million rows, and `not.in`
over ~100 non-equity ids makes the planner evaluate that list per row on top of it.

Phrased as `universe_id IN (a chunk of equity ids)` it is an index range scan instead,
and chunking at 250 ids gives each statement its own timeout budget rather than one
statement needing all of it — about nine statements, lost in a 3,400-request night.
Exact, not estimated, because the number feeds a delete-or-wait decision.

The alarm half is now bounded by date as well: `trade_date > PLACEHOLDER_FIX_DATE` rides
**both** columns of the index. It also replaces the global "newest placeholder" with the
question that actually matters — *has anything been written as a placeholder since the
drop shipped* — which is cheap to ask and is the only part that can raise an error.

This is the third shape of this query. The first used an embedded join and failed with
an empty message (§11o); the second was readable but unindexable; this one is on the
index. Each failure taught something the previous one could not: that a HEAD response
carries no body, and that a filter the schema cannot serve will work right up until the
table is big enough that it does not.

### Verified in production the same night

The 2026-10-28 nightly was **the first green run since 2026-10-06**, and it exercised
all four changes at once:

- **The mirror took bars the watermark could not see.** 2026-10-27 went from **6 equity
  bars to 2,071** — 2,065 of them late for a date already mirrored. 2026-10-28 now sits
  at 6, and will fill the same way tomorrow: a one-day lag instead of a permanent loss.
- **ASHIKA is gone from the failure path.** No `failed=` tag, no streak, no job-failed
  finding — the health block carried the egress spike and nothing else.
- **The placeholder count answered**: 7,253, all predating the fix, no timeout.
- **The gauge read the spike as a spike**: `the month still fits at 68%`, warning level,
  and the watchdog went green after eight days red.

**And the run exposed one more place where the report disagreed with itself.** The
printed summary still ended `worst run 262 MB x 22 runs — 112%` two rows above a finding
that said the month fits at 68%. Only the finding had been changed. That is §11p's
defect in a new location — a report stating two different things about one fact — and
the summary now projects from the same `egressProfile` the finding uses, naming the
worst run separately when it exceeds the average by a quarter. Pinned by a check that
reads `db_report.mjs` and fails if the two ever diverge again.

Self-checks 119 → 137. Negative-tested: reverting the mirror to a date watermark, the
window scanner to ignoring its bound, the gauge to the worst run, the count to
`not.in`, and the summary to `Math.max` each fail the checks written for them.

---

## 11s. Bumping the actions, and why "bump to v5" was half a fix
*(2026-10-29)*

Every run had been warning that `actions/checkout@v4` and `actions/setup-node@v4`
target Node 20 and are being force-run on Node 24. §11q named the remedy as a bump to
`@v5`. **Checked before applying, and `@v5` would have fixed half of it.**

What each major actually declares in its `action.yml`, read from the tags rather than
assumed:

| action | was | v5 | v6 | taken |
|---|---|---|---|---|
| `checkout` | v4 — node20 | **node24** | node24 | **v5** |
| `setup-node` | v4 — node20 | **node24** | node24 | **v5** |
| `setup-python` | **v5 — node20** | *is the problem* | **node24** | **v6** |
| `upload-artifact` | v4 — node20 | **still node20** | **node24** | **v6** |

Two traps in one table. `setup-python` was **already on v5** and v5 is the Node 20
build — bumping "to v5" would have changed nothing while looking like a fix. And
`upload-artifact@v5` is *also* Node 20, so that bump would have moved a version and
removed no deprecation at all. Both needed v6.

**Minimum version that reaches Node 24, not the newest.** v7 exists for all four. A
major is where these actions put their breaking changes, `checkout` runs first in every
one of the seven workflows, and a break there takes the nightly with it. The smallest
jump that removes the warning is the one with the least surface for that.

Our usage is the long-stable part of each API and nothing in it is version-sensitive:
`checkout` with no inputs (plus `fetch-depth: 0` in the nightly), `setup-node` with
`node-version`, `setup-python` with `python-version` and `cache: pip`,
`upload-artifact` with `name` and `path`.

**Verification came free from the path filters.** `workbook.yml` and `port-parity.yml`
both list their own file among the paths that trigger them, so a workflow-only push runs
them — and between them they exercise all four actions. `data integrity` runs on any
push to main and `rls` on its own file. The three that are left (`nightly`, `watchdog`,
`maintenance`) use only `checkout` and `setup-node`, both proven by the others.

**One thing this cannot prove.** The `upload-artifact` steps are guarded by
`if: failure()` — they exist to keep a broken workbook for inspection — so a green run
never reaches them. `upload-artifact@v6` is therefore the one bump taken on the strength
of its declared runtime and the stability of `name`/`path` alone. It is also the one
whose failure costs least: it runs only when something has already gone wrong.

---

## 11t. Something had to read the mirror back
*(2026-12-11)*

MANBRO dropped — Manbro Industries, `INE348N01042`, 404 on both `.NS` and `.BO`, exactly
`1 failed` every night and named on all six recorded nights. Same shape as ASHIKA
(§11o–q), same one-line remedy, and the nightly's nine-night red streak clears with it.

The rest of this entry is one missing piece of plumbing that turned out to be two
problems wearing the same clothes.

### The backup the restore could not read

`history/README.md` says the committed history is "what made 2026-09-10 survivable" and
"the input the research sandbox reads". The first half was true of the **base** files and
false of the appends: **`load_supabase.mjs` read only the three frozen part-files.**

So a reload pressed on 2026-12-11 — `maintenance → reload-prices`, the recovery path
built after the read-only incident — would have returned `prices_daily` to **2026-09-04**
and dropped three months, silently, with every row it did write being correct. The mirror
had been filled faithfully every night since September, fixed in §11r so it is now
complete, and **read back by nothing at all.** A backup the restore cannot read is not a
backup; it is a habit.

`build_workbook.mjs` had the same hole from the other side. Its non-`--from-db` branch
read the frozen base and nothing else, which is §11d's defect still standing six weeks
after the mirror became current: the nightly works around it by always passing
`--from-db`, so nobody met it.

Both now read base **plus** appends, and each needed the merge rule applied differently:

- **The restore needs no merge.** The rule is last-wins on (Key, Date) and an upsert on
  `(universe_id, trade_date)` is last-wins by construction, so folding the files in
  merge order does it — appends last, after the base, so a correction overwrites the bar
  it corrects. `ids` is keyed by `identifier`, which is the ISIN for equities and the
  Yahoo ticker otherwise, exactly what an append's `Key` column holds, so one loop covers
  all five classes.
- **The workbook does need one**, because the engine takes a date-sorted series and a
  duplicate (ISIN, Date) would double-count a day rather than overwrite it. Appends are
  read **first** into a map and the base is filtered against it as it streams: 558,242
  append bars is a map worth holding, 2,140,491 base bars is not.

**Verified by agreement, not by inspection.** `node build_workbook.mjs` with no database
now reads 2,276,635 rows as of 2026-12-11 and produces **4 Golden Breakout candidates** —
the same 4 the nightly's `screener row count` and `golden_breakout_candidates` report
from Supabase. Two independent paths over two independent copies of the data reaching the
same answer, in 16 seconds. The staleness guard, previously gated on `--from-db` because
the CSV path was known-stale, now applies to both.

### The ordering bug, found by sizing the files and proven on real data

`nextAppendName` writes `2026-10-06.csv` and then `2026-10-06.2.csv` for a second run
the same day, and the second file holds whatever the first got wrong. **Sorted as
strings, `.2` lands first** — "2" is below "c" — so a consumer folding them that way
lets the EARLIER file win every collision. The merge rule, exactly inverted.

The existing enumeration in `append_history.mjs` was
`readdirSync(dir).filter((f) => f.endsWith(".csv")).sort()`, and copying it into the two
new consumers was the obvious thing to do. Measured instead:

```
2026-10-28.csv vs .2.csv:  overlap 30,    disagreeing 30
2026-11-10.csv vs .2.csv:  overlap 36,    disagreeing 36
2026-11-17.csv vs .2.csv:  overlap 2,970, disagreeing 711
2026-11-25.csv vs .2.csv:  overlap 591,   disagreeing 0
                           total 3,627,   disagreeing 777
```

**Five days already carry a `.2` file and 777 bars genuinely disagree between the pair.**
Nothing downstream was ever wrong, because nothing read the mirror — the bug was latent
precisely *because* the backup was write-only. But the first two consumers to read it
would have taken the superseded value for 777 bars, and would have looked perfectly
healthy doing it.

`appendFileNames` now owns both the pattern and the order: date first, then the suffix
**as a number** (so `.2` precedes `.10`), with no suffix meaning 1. It also rejects a
name whose date could not exist — `\d{2}-\d{2}` matches month 13 and day 99, and a file
the pipeline could not have written should not be folded in. That check wanted care of
its own: `toISOString()` **throws** on an invalid date rather than returning something
that compares unequal, so the NaN test has to come first. All 58 files on disk are
recognised; `append_history.mjs`'s two local globs are gone, so one place knows what an
append file is called.

Self-checks 137 → 146. Negative-tested: plain `.sort()`, a workbook that stops filtering
the base against the appends, and a restore that loads appends before the base each fail
the checks written for them.

### Still not fixed

Alerting. Nine red nights this month, each printing an alert to a log nobody reads.
MANBRO was dead for six nights before anyone looked.

---

## 12. Source of Truth for Code

`meridian.jsx` in this repository is the current, authoritative application source —
read it directly rather than a copy. This document covers the *why* (vision, validated
methodology, locked architecture decisions and their rationale); the code itself,
along with `meridian_backtest.py` and `supabase-schema.sql`, covers the *what*.

**Not embedded here on purpose, as of 2026-09-05.** An earlier version of this document
carried the complete `meridian.jsx` source verbatim in this section. That was useful
early on, but it created a real, demonstrated maintenance cost: a single one-line
threshold change (the Golden Breakout freshness gate, §4.3) had to be hand-synced across
two files, and this document briefly went stale relative to the code as a result. Going
forward, any future backend implementation (§6.2) should extract the pure computation
functions — `computeTechnicalBlock`, `computeRSUniverse`, `runGoldenBreakoutScreener`,
`computeFundamentalScores`, `computeSectoralSeries`, `computeBreadthSeries`, and their
supporting helpers — directly from `meridian.jsx`, not from a snapshot in this document.
