# 🎧 Chris's Audible Library

A snapshot of my Audible library, exported for tracking + personal ratings.

- **Books:** 294 (254 finished · 4 in progress · 36 unread)
- **Total runtime:** 306,990 min ≈ **5,116 hours** ≈ 213 days nonstop
- **Sorted by:** Author → Purchase date
- **Last exported:** 2026-05-25
- **Source:** `audible-cli` library export

A totals row sits at the bottom of `library.csv` (and `totals` block in `library.json`).

## Files

| File | Purpose |
| --- | --- |
| `library.csv` | Spreadsheet-friendly. Open in Numbers/Excel/Sheets, fill in `MyRating`. |
| `library.json` | Same data, programmatic. |

## How to add ratings

Edit `library.csv` (or `library.json`) — fill the **MyRating** column with a number 1–5 (or 1–10, whatever scale you like — just be consistent).

Suggested scale (5-star):

| Rating | Meaning |
| --- | --- |
| 5 | All-timer. Would re-listen. Recommend on sight. |
| 4 | Really good. Solid recommend. |
| 3 | Enjoyable, no regrets, won't push it on people. |
| 2 | Meh. Finished but underwhelmed. |
| 1 | Did not finish / actively disliked. |

Half-stars allowed (e.g. `4.5`).

## Columns

- `MyRating` — *your* rating (blank = unrated)
- `Status` — Finished / InProgress(xx%) / Unread
- `Title`, `Authors`, `Narrators`
- `Series`, `SeriesNum` — series name + position
- `RuntimeMin` — length in minutes
- `AudibleRating`, `AudibleRatings#` — Audible's community rating
- `Genre` — primary genre
- `PurchaseDate` — when I bought it
- `ASIN` — Amazon ID

## Refresh

```bash
audible library export --output /tmp/audible-library.tsv
# then re-run the build script in this repo (TBD) — for now, ping the agent.
```
