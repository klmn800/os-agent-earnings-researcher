---
name: no-confirm-past-dates
description: Never run earnings_confirm.py --date for a date that has already passed; the refresh may have rolled the row to next quarter and the confirm writes it back (BBY 11-25)
metadata:
  type: feedback
---

Don't confirm a date that has already passed. If the company has already reported, log it (ledger/cadence row) and close the
dispute row, but leave `earnings_upcoming` alone.

**Why:** On 2026-11-25 BBY had reported 11-24. The morning refresh had already rolled its row to ~2027-03-02. My
`earnings_confirm.py --date 2026-11-24` wrote it back to the past date with `date_confirmed=1`, and the restore UPDATE was
denied, so the row stayed wrong (still wrong 11-29, Ben's fix). Separately, confirmed rows whose date passes don't seem to be
rolled by the refresh at all (19 stuck on 11-29), while KEYS (confirmed at a date already past) did roll. The refresh's
handling of confirmed rows is not understood, so a past-date confirm has no upside and can do damage.

**How to apply:** before any `--date` confirm, check `earnings_date >= today` in the live row and that the date you're writing
is today or later. Same-day releases are fine (confirm before the release). For "already reported" discoveries (CRWD/ZS
11-23, KEYS 11-19), check the live row first: if the refresh has rolled it, don't touch it. See [[earnings-confirm-bare-symbol]],
[[dispute-snapshot-is-stale]].
