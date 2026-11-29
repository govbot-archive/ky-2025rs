# Provenance: Kentucky 2025 Regular Session

This repo is the archive of one finished legislative session: **Kentucky 2025 Regular Session**
(OpenStates session id `2025RS`, 2025-01-07 to 2025-04-15). It holds only that session's folder:

    country:us/state:ky/sessions/2025RS/

| | |
|---|---|
| Bills | 1,441 |
| Files | 3,244 |
| Bills with roll-call votes | 362 |
| OpenStates' count when copied | 1,441 (API 2026-11-28) |
| Source | the raw history: [`govbot-history/ky-legislation-scraper`](https://github.com/govbot-history/ky-legislation-scraper) |
| Source commit | [`fc83e0399c155199cd2c4837e67a6d9f1416abd2`](https://github.com/govbot-history/ky-legislation-scraper/tree/fc83e0399c155199cd2c4837e67a6d9f1416abd2) (2026-01-06T08:31:53+00:00) |
| Built on | 2026-11-29 |

**How it was built**

- The source commit above is the last scrape that held this session. Its `_data/ky/` was formatted
  by Govbot's formatter (`actions/format/main.py`, govbot main at [`c254de996cd164a123d0a7739968c4c5d13cc50a`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a)) into an empty repo.
- `backfill_logs.py` then replayed every scrape in the source repo (290 scrapes), so
  **`first_seen` = the date of the first scrape that had the item**.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
