# Source-accuracy audit #7 — 2026-11-29

**Pool:** every agent confirm whose date had passed and that no earlier audit had checked. That is the 20 rows confirmed in the
11-23 → 11-25 sessions with dates 11-19 → 11-25. No September or October rows were left (the October census closed 11-15).
**Census, not a sample:** the pool is 20, below the 40 target, so I checked all of it. 2 blind subagents with 10 symbols each
got the symbol, the claimed date/time and the verification rules, but not the source.
Rules: Item 2.02 8-K / 6-K on EDGAR (index-page Accepted time in ET + Item 2.02 sentence + Ex-99.1 dateline), or the company's
own release/call page; aggregators not allowed. I re-read 4 accession index pages myself (CRWD, ZS, LI, DE) and all 4 matched
the subagents' reports. No mismatches came back, so there was nothing else to re-check.

## Per-symbol

| SYM | source type | confirmed | actual | source of the actual | result |
|-----|-------------|-----------|--------|----------------------|--------|
| A | IR / newsroom direct | 11-23 amc | 11-23 amc | 8-K acc. 16:06 ET, dateline 11-23 | match |
| ADSK | IR / newsroom direct | 11-24 amc | 11-24 amc | 8-K acc. 16:05 ET | match |
| DLTR | IR / newsroom direct | 11-24 bmo | 11-24 bmo | 8-K acc. 06:30 ET | match |
| NTNX | IR / newsroom direct | 11-24 amc | 11-24 amc | 8-K acc. 16:01 ET | match |
| SJM | IR / newsroom direct | 11-24 bmo | 11-24 bmo | 8-K acc. 07:04 ET | match |
| WDAY | IR / newsroom direct | 11-24 amc | 11-24 amc | 8-K acc. 16:01 ET | match |
| MDT | IR / newsroom direct | 11-24 bmo | 11-24 bmo | 8-K acc. 06:32 ET | match |
| LI | PR copy (finviz/cnevpost) | 11-25 bmo | 11-25 bmo (Beijing evening, before US open) | 6-K acc. 06:09 ET; call 07:00 ET | match |
| ADI | search-result summary of company PR | 11-24 bmo | 11-24 bmo | 8-K acc. 07:03 ET | match |
| AMTM | time inferred (call next morning) | 11-23 amc | 11-23 amc | 8-K acc. 16:39 ET, Item 2.02 "On November 23" | match |
| CRWD | time inferred (8am call) | 11-23 bmo | 11-23 bmo | 8-K acc. 06:04 ET | match |
| ZS | time inferred | 11-23 bmo | 11-23 bmo | 8-K acc. 07:33 ET | match |
| HPE | time inferred (5pm webcast) | 11-23 amc | 11-23 amc | 8-K acc. 16:12 ET | match |
| HPQ | time inferred (5pm webcast) | 11-24 amc | 11-24 amc | 8-K acc. 16:17 ET | match |
| DELL | time inferred (3:30pm CST call) | 11-24 amc | 11-24 amc | 8-K acc. 16:09 ET | match |
| KSS | time inferred (prior-year wire) | 11-24 bmo | 11-24 bmo | 8-K acc. 07:00 ET | match |
| DE | time inferred (furnish clock) | 11-25 bmo | 11-25 bmo | 8-K acc. 06:00 ET | match |
| BBY | time inferred (8am call; date from 8-K) | 11-24 bmo | 11-24 bmo | 8-K acc. 07:00 ET | match |
| ZM | post-release 8-K (not independent) | 11-23 amc | 11-23 amc | 8-K acc. 16:05 ET | match* |
| KEYS | post-release 8-K + IR list (not independent) | 11-19 amc | 11-19 amc | 8-K acc. 16:09 ET | match* |

\* I confirmed ZM and KEYS from the same 8-K the check used, so these two rows only show the confirm was copied correctly. They don't test a source.

## By source type

| source type | n checked | date matched | date wrong | time wrong | unverifiable |
|-------------|-----------|--------------|------------|------------|--------------|
| IR / newsroom direct | 7 | 7 | 0 | 0 | 0 |
| PR copy | 1 | 1 | 0 | 0 | 0 |
| search-result summary | 1 | 1 | 0 | 0 | 0 |
| aggregator / calendar | 0 | — | — | — | — |
| yfinance/finnhub agreement | 0 | — | — | — | — |
| time inferred (date sourced) | 9 | 9 | 0 | 0 | 0 |
| post-release 8-K (not independent) | 2 | 2 | 0 | 0 | 0 |
| **total** | **20** | **20** | **0** | **0** | **0** |

**Reading:** every type except "time inferred" has n of 7 or less, and copy/search have n = 1. That is too small to rank sources.
The useful result is the 9/9 on inferred times. This includes AMTM, the shape that broke rule 6 in October (a morning call, with
the release the evening before). This time it was inferred correctly from the prior-quarter 8-K clock. 9 is still a small n,
and it's one week of large-cap names.

**Misses:** none. Nothing to fix in the cadence table or ledger beyond marking the rows audited.
