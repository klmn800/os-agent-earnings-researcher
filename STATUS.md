# Earnings Researcher — STATUS

> Lightweight dashboard for Ben. Maintained by the Earnings Researcher during its
> weekly maintenance session (`PROMPT_SUNDAY.md`). Glance here for current
> state without reading the full research log.

**Last updated:** 2026-11-29 (Sunday maintenance)

---

## Needs attention

1. **BBY's calendar row is wrong (your fix).** It reads 2026-11-24 `confirmed` (days_ahead 97). My 11-25 confirm wrote a past
   date over the refresh's rolled next-quarter row, and the restore was denied. Set it back to the next-quarter date,
   `date_confirmed=0`. Details in `notes_for_ben.md`.
2. **19 confirmed rows are stuck on passed dates (11-23 → 11-25).** The refresh doesn't seem to roll confirmed rows, though KEYS
   did roll. This is a question for the Earnings Module's refresh step.
3. **Audit question open:** run audit #8 next Sunday on the 25 confirms dated 11-30 → 12-03?
4. **Monday's first checks:** DRI, GIS, CAG, FDS, KMX. Their advance notices are overdue against their leads.

## Open Carry-Overs

| Symbol | DB row | Why open | Next check |
|--------|--------|----------|------------|
| DRI, GIS, CAG, FDS | 12-17 / 12-18 | No notice; ~28–30d leads ⇒ overdue | **11-30** |
| KMX | 12-17 | No notice; 20d lead (last year 11-25) | **11-30** |
| GME | 12-08 | No notice (last year 11-28) | **11-30** |
| ORCL | 12-14 | No Q2 notice (7–9d lead) | 12-01 |
| UEC | 12-08 | No Q1 FY27 date (7d lead) | 12-01 |
| ACN | 12-17 | No notice (~16d lead) | 12-01 |
| JBL | 12-16 | No notice (14d lead) | 12-02 |
| CTAS, PAYX, LW | 12-17 / 12-18 | No notice (14d lead; LW unknown) | 12-03 |
| ITUB | 2027-02-03 | Weekday pattern only | early Feb |

**Confirmed-but-upcoming:** 34 rows, 11-30 → 12-10 (ledger in `memory/research_log.md`). **Unconfirmed ahead:** 702 rows
(12-08 → 2027-02-25).

---

## Last Week's Calibration (11-23 → 11-27)

| Metric | Value |
|--------|-------|
| Sessions | **4 of 4** trading days (Thanksgiving off) |
| Dates confirmed | **55** (15 / 35 / 4 / 1); 11-23 left 33 rows unreached, picked up 11-24 |
| Corrections caught | 5 dates (KEYS, CRWD, ZS, MDT, CPRT), 9 times |
| Carry-over skips scored | MDT, CPRT held right (both DB dates wrong); BBY `+364d` hit; ZM/LI/CNM holds later confirmed |
| Known wrong confirms | **0** (audit #7) |
| My error | BBY past-date confirm damaged a correct row |

### Source audit #7: 20 of 20 right

Census of every passed confirm (20 < 40 target). 2 blind subagents, 4 rows re-read by me on EDGAR.

| source type | n | date ok | date wrong | time wrong | unverifiable |
|---|---|---|---|---|---|
| IR / newsroom direct | 7 | 7 | 0 | 0 | 0 |
| PR copy | 1 | 1 | 0 | 0 | 0 |
| search-result summary | 1 | 1 | 0 | 0 | 0 |
| time inferred (date sourced) | 9 | 9 | 0 | 0 | 0 |
| post-release 8-K (not independent) | 2 | 2 | 0 | 0 | 0 |

Small n, one week of large caps, so no source ranking. Report: `analysis/source_audit_20261129.md`.

---

## Maintenance Bookkeeping (11-29)

- **Archived:** 11-08 + 11-15 maintenance entries → fall archive; 19 passed ledger rows → its Appendix A.
- **Memory:** new `feedback_no_confirm_past_dates.md`; audit stamps on 10 cadence rows; BBY (fall) row.
- **notes_for_ben:** weekday item resolved; audit #7 + question; BBY/unrolled-rows item; phantom list + ZS, QRVO.
- **Outbox** ≤ 128 lines, no rotation. **Inbox** root clean. **MEMORY.md** pointers resolve.
