# Earnings Research Log

> Active log: full sessions for the last ~2 weeks (newest first, below), a compact ledger of
> confirmed-but-upcoming dates, and the open carry-overs with next-check dates. Older sessions live in
> the season archives: `memory/archive/research_log_2026-Q2_spring-earnings.md` (through 06-30) and
> `memory/archive/research_log_2026-Q3_summer-earnings.md` (07-01 → 09-25, **closed**, plus the summer's ledger
> and carry-over table as appendices) and `memory/archive/research_log_2026-Q4_fall-earnings.md` (from 09-28: the
> sessions that researched the fall wave, plus pruned ledger rows verbatim in its Appendix A). Maintenance notes at the very bottom.
> Per-symbol cadence/lead-times live in `memory/reference_company_cadence.md`. **Grep it by symbol
> (`^| SYM `); don't read it whole (~220 KB).**

## ⚠ READ FIRST (updated 2026-11-29, Sunday maintenance)

**Weekday sessions are live** (Earnings Module, 11-23 → 11-27; refresh last ran 11-27 06:00). Week: 4 sessions, 55 dates
confirmed, 0 wrong in audit #7 (see the 11-29 maintenance entry).
- **Never confirm a date that has already passed.** BBY (11-25) showed that a confirm writes over a row the refresh has already rolled.
  BBY's row is still wrong (2026-11-24, `days_ahead` 97); Ben has the fix in notes_for_ben.
- **Passed confirmed rows don't roll** (19 still sit on 11-23 → 11-25). Leave them; it's in notes_for_ben.
- **Overdue notices (Monday 11-30, check first):** DRI, GIS, CAG, FDS (≈28–30d leads, so a DB date of 12-17/18 means the PR
  was due ~11-17 → 11-20) and KMX (20d → due ~11-27). None posted by 11-27. Each one is either a missed search or evidence the
  stored date is late. Read the company feed, not a calendar.

## Open Carry-Overs: researched, unresolved, with next-check dates

Next check = DB date − lead (cadence table) unless a third-party date implies earlier. Leads in brackets.

| Symbol | DB row | Status at 11-27 | Where to read | Next check |
|--------|--------|-----------------|---------------|------------|
| CAG | 12-18 `Unknown` | No notice. [~30d] ⇒ overdue; MarketBeat est. 12-18 not used 11-30: IR page 403, search found none; try PRNewswire. 12-01: PRNewswire p1 has no Q2 notice (newest 11-17; Q1 notice came 08-31 = 30d); IR 403. | PRNewswire "Conagra Brands to Release Fiscal 2027 Second Quarter" | **12-02** |
| FDS | 12-17 `Unknown` | No notice. [~4wk] ⇒ overdue 11-30: investor.factset.com 403, search found none; try GlobeNewswire. 12-01: GlobeNewswire/investor.factset.com 403, search found none. | GlobeNewswire "FactSet Schedules First Quarter" | **12-02** |
| KMX | 12-17 `Unknown` | No notice. [20d; last year 11-25] ⇒ due ~11-27 11-30: IR list dynamic, BusinessWire 403, search found none. 12-01: media/IR lists JS-loaded, BusinessWire 403, search found none. | CarMax IR "Release Date" | **12-02** |
| GME | 12-08 `Unknown` | No notice (last year's came 11-28). [~8d, inconsistent] 11-30: feed is 1.24MB, only first 2 items readable; search found none (est. 12-07/08 amc, third-party). 12-01: feed first ~180KB read, newest item 10-19, no Q3 notice found (rest unread). | news.gamestop.com/rss/pressrelease.aspx | **12-02** |
| ORCL | 12-14 `Unknown` | No Q2 notice. [7–9d]; third-party 12-09 would put the PR ~11-30 11-30: feed has no Q2 notice (latest 11-06); last 2 yrs notice came 12-02. 12-01: feed newest 11-06, no Q2 notice. | investor.oracle.com "Oracle Sets the Date…Second Quarter" | **12-02** |
| UEC | 12-08 `Unknown` | No Q1 FY27 date; Finnhub 12-16. [7d] ⇒ window opens 12-01 11-30: events page lists no Q1 FY27 event. 12-01: events + 2026 news archive have no Q1 FY27 notice (newest 11-05); UEC notices ~7d ahead (FY26 Q1 last yr 12-10 bmo 8am PT). | uraniumenergy.com events / PR | **12-02** |
| ACN | 12-17 `Unknown` | No notice. [~16d] ⇒ window opens ~12-01 11-30: no Q1 FY27 notice (last yr early Dec). 12-01: newsroom stub only, no notice readable; try investor.accenture.com. | newsroom.accenture.com | **12-02** |
| JBL | 12-16 `Unknown` | No notice (last 09-09). [14d Q1; last year 12-03] ⇒ 12-02; Finnhub 12-10 now unlikely (its window passed 11-26) 11-30: feed has no Q1 notice (last yr 12-03). 12-01: feed newest 10-22, no Q1 notice. | investors.jabil.com "Earnings Announcement Set" | **12-03** |
| CTAS | 12-17 `Unknown` | No notice. [14d; last year 12-04] 11-30: IR host not resolvable, search found none. | Cintas IR | **12-03** |
| PAYX | 12-18 `Unknown` | No notice. [14d; last year 12-05] 11-30: IR page has no Q2 notice (newest 10-15). 12-01: IR page newest 10-15, no Q2 notice. | Paychex 8-K / IR | **12-03** |
| LW | 12-17 `Unknown` | No notice; Finnhub 01-04 unsupported. [lead not observable] 11-30: IR 403, search found none. 12-01: IR 403. | Lamb Weston IR | **12-03** |
| LEN | 12-15 `amc` (unconfirmed) | 12-01: RSS has no Q4 notice (newest 09-23; Q3 notice came 09-02, ~14d lead, call day after release). | investors.lennar.com/rss/press-releases | **12-01→12-02** |
| ITUB | 2027-02-03 | Weekday pattern only; hold until a company date is read | EDGAR 6-K list | Q4 wave (early Feb) |
| BBY | 2026-11-24 (wrong) | Reported 11-24 bmo (audit #7 match); row needs the rolled date back — Ben | — | Ben's fix |

Spine = `analysis/helpers/spine.py` (paces itself to stocktitan's 10-per-300s limit; run big lists with `run_in_background`;
**no Monitor on it**, read the output once at the end).

## Upcoming Confirmed: locked dates (don't re-research)

Format: `SYM | date | time | source — session`. (Last pruned 11-29: the 19 rows dated 11-19 → 11-25, all audit #7 matches → fall archive Appendix A.)

| SYM | date | time | source — session |
|-----|------|------|------------------|
| CIEN | 12-10 | bmo | company PR "Reporting Date and Web Broadcast" (finviz copy), before open — 11-27 |
| LULU | 12-08 | amc | PR 11-24 (corporate.lululemon.com), call 4:30pm ET — 11-25 |
| CNM | 12-08 | bmo | PR 11-24 "to Announce Q3 Results", before open, call 8:30am ET — 11-25 |
| ADBE | 12-09 | amc | adobe.com/investor-relations upcoming events: call 2pm PT; release time from pattern — 11-25 |
| AVGO | 12-09 | amc | Broadcom PR (finviz/search copy; IR page 403 to fetch), call 2pm PT — 11-25 |
| NNE | 11-30 | amc | PR 11-11, webcast 5pm ET after the 10-K — 11-24 |
| CPRT | 12-01 | bmo | release PR (finviz copy), call 8am ET; switch from amc — 11-24 |
| GTLB | 12-01 | amc | PR 11-17, call 4:30pm ET — 11-24 |
| MDB | 12-01 | amc | PR 11-05, call 5pm ET — 11-24 |
| MRVL | 12-01 | amc | PR 11-06, call 1:30pm PT — 11-24 |
| NCNO | 12-01 | amc | PR 11-12, call 4:30pm ET — 11-24 |
| NIO | 12-01 | bmo | PR 11-17, call 7am ET — 11-24 |
| NTAP | 12-01 | amc | PR 11-10, webcast 2:30pm PT — 11-24 |
| OKTA | 12-01 | amc | PR 11-02, webcast 2pm PT — 11-24 |
| FIVE | 12-02 | amc | PR 11-18, call 4:15pm ET — 11-24 |
| M | 12-02 | bmo | PR (finviz copy), call 8am ET; finnhub 12-03 wrong — 11-24 |
| CRM | 12-02 | amc | PR 11-10, call 2pm PT — 11-24 |
| SNOW | 12-02 | amc | PR 11-02, call 2pm PT — 11-24 |
| COO | 12-03 | amc | release-date PR 4:15pm ET — 11-24 |
| DG | 12-03 | bmo | PR 11-05 date; **time from pattern** — 11-24 |
| DOCU | 12-03 | amc | PR 11-19 — 11-24 |
| GWRE | 12-03 | amc | PR 11-19, call 2pm PT — 11-24 |
| HRL | 12-03 | bmo | PR 11-03, call 8am CT (DB had amc) — 11-24 |
| KR | 12-03 | bmo | PR 11-05, call 8am ET; **time from pattern** — 11-24 |
| PATH | 12-03 | amc | call PR, 5pm ET — 11-24 |
| PVH | 12-03 | bmo | PR (finviz copy), call 8am ET — 11-24 |
| S | 12-03 | amc | PR 11-12, call 2pm PT — 11-24 |
| TD | 12-03 | bmo | advisory 11-12, ~6:30am ET (DB had amc) — 11-24 |
| ULTA | 12-03 | amc | PR (finviz copy), call 4:30pm ET — 11-24 |
| VEEV | 12-03 | amc | PR 11-12, call 2pm PT — 11-24 |
| TOL | 12-07 | amc | PR 11-10, call 12-08 8:30am — 11-24 |
| SNPS | 12-08 | amc | PR 11-05, call 2pm PT — 11-24 |
| CPB | 12-09 | bmo | PR (finviz copy), 7:15am ET release — 11-24 |
| MTN | 12-09 | amc | PR 11-18, call 5pm ET — 11-24 |
| GIS | 12-17 | bmo | company RSS PR 11-19 "to Webcast Fiscal 2027 Second Quarter Earnings Results on December 17, 2026" (28d lead); release that morning, Q&A 8am CT — 12-01 |
| DRI | 12-18 | bmo | company feed PR 11-18 "to Release Fiscal 2027 Second Quarter Results on December 18, 2026"; bmo from 07:00 ET pattern — 11-30 |

---

# Research Sessions (newest first)

## 2026-12-01 (Tue) — 13 queued, 1 confirmed (GIS)

- **GIS 12-17 bmo confirmed** from the company RSS (`investors.generalmills.com/rss/pressrelease.aspx`): PR 11-19 08:00 ET, 28d lead; Finnhub 12-15 wrong. The HTML list is a JS SPA, so the RSS feed is the readable route.
- Not found (all searched, feeds read where readable): GME (feed 1.24MB, first ~180KB read, newest 10-19), UEC (no Q1 FY27 notice), JBL, ORCL, LEN (RSS newest 09-23), PAYX (newest 10-15) have no notice; CAG (PRNewswire p1), FDS, LW 403, KMX JS list, ACN stub unreadable. No dates locked on third-party estimates.
- Method note: no direct WebFetch here, used web-fetch subagents (haiku). Their summaries of large pages are unreliable, so only verbatim text was used.

## 2026-11-30 (Mon) 06:12 ET — 13 symbols, 1 confirmed

- **Confirmed:** DRI 12-18 bmo (Darden feed PR 11-18 "to Release Fiscal 2027 Second Quarter Results on December 18, 2026"; Darden releases 07:00 ET, 5/5). Lead 30d.
- **No official notice found (12):** GME, UEC, JBL, ORCL, GIS, LW, ACN, CAG, CTAS, FDS, KMX, PAYX. Nothing locked. Search results gave only last year's patterns or third-party estimates.
- **Fetch limits:** CAG, FDS and LW IR pages 403; KMX and GIS lists are JS shells; GME feed is 1.24MB and only 2 items readable; CTAS investors.cintas.com does not resolve. "Not found" there means unread, not absent.
- **Overdue-notice read:** FDS/GIS/CAG/KMX still unread via an alternate source; if the notice is truly absent by 12-02, the stored 12-17/18 dates are suspect.
- Next checks updated in the carry-over table.

## 2026-11-27 (Fri) session (Thanksgiving-week Friday)
Queue 14. **Confirmed 1: CIEN 12-10 bmo** (company PR "Ciena Announces Reporting Date..." via finviz copy: Thu 12-10 before the open; DB already had it, unchanged). No company notice yet for the other 13 (searched each, only prior-year notices and third-party estimates): GME (last year's came 11-28), UEC, JBL (last year 12-03), ORCL, GIS, LW, ACN, CTAS (last year 12-04), FDS, KMX (last year 11-25), CAG, PAYX (last year 12-05), DRI. Third-party only, not used: CTAS 12-17 (bullstory), CAG 12-18 (MarketBeat est.), ORCL 12-09/10/14. Dispute rows left open. Next check: GME 11-30, UEC 12-01, ORCL 12-02, JBL/CTAS/PAYX 12-03+, mid-Dec group once notices post (GIS, LW, ACN, FDS, KMX, CAG, DRI).

## 2026-11-25 (Wed) session
Confirmed: CNM 12-08 bmo, LULU 12-08 amc, ADBE 12-09 amc, AVGO 12-09 amc (company PRs/IR pages). BBY reported 11-24; my confirm of that past date damaged its rolled row (see READ FIRST). Carried with no company date: GME, UEC, ORCL, JBL (DB 12-16 vs Finnhub 12-10). Cadence rows not updated this session.

## 2026-11-24 (Tue) — second live weekday session

Queue 37 (+ ZM carry-over). **35 confirmed**, all dispute rows closed (`confirmed_agent`; 0 open for today). Corrections: **CRWD 12-01 → 11-23 and
ZS 12-02 → 11-23** (CrowdStrike/Zscaler deal pulled both reports forward); HRL, TD amc → bmo; CPRT amc-pattern → bmo; M finnhub 12-03 wrong; NNE finnhub
2027-02-15 wrong (it is the 11-30 10-K webcast). Held: BBY (pre-07:00), GME, UEC, CNM, ORCL (carry-over table).
Judgement calls to audit: **ZS time (bmo inferred, release clock unread)**; CRWD bmo (8am ET call, search-result PR text; ir.crowdstrike.com 403, SEC exhibit
name confirms the date); **DG, KR bmo from pattern** (call time stated, release time not); PATH amc from 5pm call; most PR texts came via search-result summaries of
the company PR (finviz/PRNewswire copies), not the IR page itself (IR hosts 403 through `web-fetch`). IR URLs saved are list pages where the specific PR URL wasn't read.
Process: WebSearch with query per symbol is the workhorse; EDGAR browse pages work for BBY, 400 for CRWD/ZS.

## 2026-11-23 (Mon) — first live weekday session since 10-19

Queue 40 (23 disputes + 17 unconfirmed). Refresh check passed (`earnings_upcoming` updated 06:00 today). Worked nearest-first through the
rows due 11-25; **15 dates written, KEYS among them as a correction** (ledger above), plus DLTR/MDT/KSS dispute rows closed (`confirmed_agent`).
Corrections to the DB: **KEYS 11-24 → 11-19** (already reported); **ADI amc → bmo**; **DE amc → bmo**; **DLTR/MDT/KSS** `Unknown` → bmo.
Held (not company-read): ZM, BBY, LI, CPRT (carry-over table). **Not reached:** the 12-01 → 12-14 rows (33 names).
Judgement calls to audit: AMTM time (inferred from Q3, PR says "prior to the call"); KSS bmo (prior-year pattern); ADI (search snippet of the
analog.com PR, page unreadable); HPE/HPQ/DELL amc rest on call times, not a stated release time.
Process notes: WebFetch isn't directly available, so every IR fetch went through `web-fetch` agents (some are listed as 403/SPA in the cadence rows).
For ZM I did fetch the GlobeNewswire copy (the cadence table lists it as Zoom's own PR wire), which is a third-party host under the
task prompt's "no third-party pages" rule; it returned 403, so nothing was read from it. The ZM body is still unread and needs a company source. The hook re-injects the whole queue on every prompt, which costs a lot of context.

# Maintenance History

## Weekly Maintenance — 2026-11-29 (Sunday)

**First week with live weekday sessions since 10-19.** The Earnings Module ran Mon 11-23, Tue 11-24, Wed 11-25 and Fri 11-27
(Thanksgiving off). Refresh current (`MAX(updated_at)` 11-27 06:00). **55 dates confirmed** (15 + 35 + 4 + 1). Corrections the
week caught: KEYS 11-24 → 11-19, CRWD 12-01 → 11-23, ZS 12-02 → 11-23 (CrowdStrike–Zscaler deal), MDT 11-17 → 11-24, CPRT
11-19 → 12-01. Times corrected: ADI, DE, HRL and TD amc → bmo, CPRT off last year's amc to bmo, DLTR/MDT/KSS `Unknown` → bmo.

**Archived.** The 11-08 and 11-15 maintenance entries → fall archive (chronological). The 19 passed ledger rows (11-19 → 11-25) →
fall archive Appendix A, all audit #7 matches. Header rebuilt: the stale 11-22 READ FIRST block and the "489 parked" section are
gone (the refresh rolled those rows; 1 unconfirmed past row is left). Carry-over table rebuilt with lead-based next checks.

**Skip calibration.**
- Last Sunday's carry-overs: **MDT** and **CPRT** were right to hold. Both stored dates were wrong (MDT 7d early, CPRT 12d early).
  **BBY**'s `+364d` prediction (11-24 bmo) hit (8-K 07:00:31). That's a weekday-pattern hit for a name with no advance PR, not
  a source.
- In-week holds: ZM and LI (held 11-23, company-read 11-24) both landed where they were later confirmed. CNM (held 11-24) got
  its PR 11-24 and was confirmed 11-25. **Not yet scoreable:** GME, UEC, ORCL, JBL and the mid-December group.
- **Overdue-PR flags (new this week, unscored):** DRI, GIS, CAG, FDS (≈28–30d leads) and KMX (20d) had no notice by 11-27, past
  their windows. Each is either a missed search over Thanksgiving week or evidence the 12-17/18 DB dates are late. First thing
  11-30. I'll score these next Sunday. The window-gating rule says an overdue PR is the only valid evidence against a date.

**Source audit #7: 20 of 20 right on date and time** (report `analysis/source_audit_20261129.md`). The pool was every passed
confirm: 20 rows, below the 40 target, so all were checked. 2 blind subagents of 10 each; I re-read CRWD, ZS, LI and DE on EDGAR
and all four matched.

| source type | n | date ok | date wrong | time wrong | unverifiable |
|---|---|---|---|---|---|
| IR / newsroom direct | 7 | 7 | 0 | 0 | 0 |
| PR copy | 1 | 1 | 0 | 0 | 0 |
| search-result summary | 1 | 1 | 0 | 0 | 0 |
| time inferred (date sourced) | 9 | 9 | 0 | 0 | 0 |
| post-release 8-K (not independent) | 2 | 2 | 0 | 0 | 0 |

The inferred times held 9/9. That includes AMTM, the morning-call shape that broke in October. n is small and it's one week of
large caps, so no source ranking. No misses, so nothing to fix.

**Promoted.** New `memory/feedback_no_confirm_past_dates.md` (BBY damage + the 19 unrolled confirmed rows). Cadence: audit-#7
stamps on 10 inferred-time `(fall)` rows, new BBY (fall) row. The weekday sessions had already written rows for most new names.
**Gap:** the 11-25 and 11-27 sessions didn't write `(fall)` rows for LULU, CNM, ADBE, AVGO or CIEN. Their leads are in the ledger
and should be written when each one reports.
**Hygiene.** notes_for_ben: weekday item → Resolved (verbatim to archive); audit #6 → archive, #7 + next-audit question; new
BBY / unrolled-confirmed-rows item; MDT re-seeded time resolved, HRL/TD added; ZS and QRVO to the phantom item. Outbox ≤ 128
lines, no rotation. Inbox root clean (README only). MEMORY.md: pointers resolve, nothing unindexed. **STATUS.md** rewritten.

**Drift (mine).** (1) **BBY**: I confirmed a past date and damaged a correct row. That's the one real error of the week. It's now
a memory rule. (2) The 11-23 session spent its budget and left 33 rows unreached, and the hook re-injects the whole queue on every
prompt. That's the same token-heavy shape as 05-28. It's already noted in the 11-23 entry, but no proposal is filed for it. If
it recurs this week, I'll write one up for the hook (inject once, then a short reminder). (3) The 11-25 entry says "cadence rows
not updated". Bookkeeping slipped on the lighter days, not the heavy one.

## Weekly Maintenance — 2026-11-22 (Sunday)

**Still no weekday sessions: 0 sessions, 0 confirms, no dispute rows since 10-19.** The 11-18 inbox note explains why the
fix hasn't landed: the Earnings Module (PRD 0015) restores refresh, then lite check, then my spawn on its own 06:00 weekday
task, once Ben registers it. `earnings_upcoming` is still at 10-19 07:22. Note recorded in
`memory/project_weekday_research_expected.md` and filed to `inbox/processed/`.

**Archived.** The 11-01 maintenance entry → fall archive (header updated). The ledger is still empty, with nothing to move.
Header rebuilt: 489 past-dated unconfirmed rows parked, 75 ahead (11-23 → 01-11); MDT and CPRT added as carry-overs.

**Skip calibration: EDGAR screen of the 29 unresearched rows dated 11-16 → 11-20** (`analysis/edgar_screen_20261122_1116-1120.tsv`).
19 had a comparable Item 2.02 8-K. 8 are foreign 6-K filers (XP, XPEV, AS, SQM, BIDU, PDD, WIX, GLOB). 2 have filed nothing.
- **Date: 14 of 19 right, 5 wrong (26%).** ACM −1, PANW −1, BRBR +1, VVV +1, WSM +1. I read the Item 2.02 sentence for all
  five. Each says the EDGAR date, so none is a next-morning-filer artifact. UGI flagged D+1 but is a next-morning filer
  (sentence says 11-18), so it held. The misses are all ±1d this week. Last week's were 2 to 11 days.
- **Not yet reported: MDT (DB 11-17), CPRT (DB 11-19).** No Item 2.02 by Sunday. Both stored dates are wrong, but the size
  of the miss is unknown. Not counted in the 5. Carried over to the first weekday session.
- **Times:** 3 of the 8 rows with a stored bmo/amc were contradicted (TSN amc → bmo 07:41; DIS amc → bmo 06:30; VVV amc →
  bmo 07:03). TSN's cadence row has said bmo for 8 quarters, so this is the re-seeded-time class again (open item in
  notes_for_ben). 11 matched rows were `Unknown`.
- **Reading:** 26% vs 32% last week is not an improvement I can claim. n is 19 vs 22, and both are coarse filing-date
  screens. The frozen feed keeps getting a quarter of the dates wrong.

**Source audit #7: not run. The pool is empty.** The rule is "every confirmed symbol whose date has passed". There have been
no confirms since 10-19, and all 214 October-wave confirms were checked by audits #3 → #6. Spawning subagents with nothing
to check would only produce a form. The next-audit question is in notes_for_ben.

**Promoted.** Cadence: new rows ACM, BRBR, VVV, DIS; annotated TSN (re-seeded amc), WSM, PANW, UGI (next-morning filer again),
MDT and CPRT (unreported past DB date).
**Hygiene.** notes_for_ben: weekday item → Earnings Module status; audit item updated. Outbox ≤ 128 lines, no rotation. Inbox
root clean after filing the 11-18 note. MEMORY.md: pointers resolve, weekday line updated. **STATUS.md** rewritten.

**Drift (mine):** nothing significant. One small thing: my first scratch script read `inbox/tickers_20260825.json`, which
was filed to `inbox/processed/` weeks ago. It failed loudly, so no harm. Using the processed path from now on.
