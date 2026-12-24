---
title: Gallery Increments
description: Historical increment records — one file per gallery app-count expansion.
generated_at: 2026-12-24
---

# Gallery Increments

Each expansion of the gallery app count produces a separate record file under this directory.

## Naming Convention

`YYYY-MM-DD-A-to-B.md` — UTC date plus the gallery size before and after the expansion.

Examples:

- `2026-06-03-500-to-550.md`
- `2026-07-15-550-to-600.md`

## Frontmatter Schema

| Field | Required | Description |
|---|---|---|
| `date` | yes | UTC date when the increment was recorded (YYYY-MM-DD). |
| `from` | yes | Gallery total before the expansion. |
| `to` | yes | Gallery total after the expansion. |
| `count` | yes | Number of apps added in this increment. |
| `commit` | no | Git commit hash that introduced the apps. |
| `commit_message` | no | Title of the commit that introduced the apps. |
| `source_csv` | no | Source manifest path. Defaults to `data/apps.csv`. |
| `pipeline_version` | no | Increment pipeline version that produced this file. |

## Records

| Date | Range | Added | File |
|------|------|-----:|------|
| 2026-12-24 | 1796 → 1846 | 50 | [2026-12-24-1796-to-1846.md](2026-12-24-1796-to-1846.md) |
| 2026-12-02 | 1760 → 1810 | 50 | [2026-12-02-1760-to-1810.md](2026-12-02-1760-to-1810.md) |
| 2026-11-26 | 1710 → 1760 | 50 | [2026-11-26-1710-to-1760.md](2026-11-26-1710-to-1760.md) |
| 2026-11-11 | 1660 → 1710 | 50 | [2026-11-11-1660-to-1710.md](2026-11-11-1660-to-1710.md) |
| 2026-11-04 | 1610 → 1660 | 50 | [2026-11-04-1610-to-1660.md](2026-11-04-1610-to-1660.md) |
| 2026-10-28 | 1560 → 1610 | 50 | [2026-10-28-1560-to-1610.md](2026-10-28-1560-to-1610.md) |
| 2026-10-21 | 1510 → 1560 | 50 | [2026-10-21-1510-to-1560.md](2026-10-21-1510-to-1560.md) |
| 2026-10-14 | 1460 → 1510 | 50 | [2026-10-14-1460-to-1510.md](2026-10-14-1460-to-1510.md) |
| 2026-10-07 | 1410 → 1460 | 50 | [2026-10-07-1410-to-1460.md](2026-10-07-1410-to-1460.md) |
| 2026-09-30 | 1360 → 1410 | 50 | [2026-09-30-1360-to-1410.md](2026-09-30-1360-to-1410.md) |
| 2026-09-23 | 1310 → 1360 | 50 | [2026-09-23-1310-to-1360.md](2026-09-23-1310-to-1360.md) |
| 2026-09-16 | 1260 → 1310 | 50 | [2026-09-16-1260-to-1310.md](2026-09-16-1260-to-1310.md) |
| 2026-09-14 | 1210 → 1260 | 50 | [2026-09-14-1210-to-1260.md](2026-09-14-1210-to-1260.md) |
| 2026-09-02 | 1160 → 1210 | 50 | [2026-09-02-1160-to-1210.md](2026-09-02-1160-to-1210.md) |
| 2026-08-26 | 1110 → 1160 | 50 | [2026-08-26-1110-to-1160.md](2026-08-26-1110-to-1160.md) |
| 2026-08-19 | 1060 → 1110 | 50 | [2026-08-19-1060-to-1110.md](2026-08-19-1060-to-1110.md) |
| 2026-08-12 | 1010 → 1060 | 50 | [2026-08-12-1010-to-1060.md](2026-08-12-1010-to-1060.md) |
| 2026-08-05 | 960 → 1010 | 50 | [2026-08-05-960-to-1010.md](2026-08-05-960-to-1010.md) |
| 2026-07-29 | 910 → 960 | 50 | [2026-07-29-910-to-960.md](2026-07-29-910-to-960.md) |
| 2026-07-22 | 860 → 910 | 50 | [2026-07-22-860-to-910.md](2026-07-22-860-to-910.md) |
| 2026-07-15 | 800 → 860 | 60 | [2026-07-15-800-to-860.md](2026-07-15-800-to-860.md) |
| 2026-07-08 | 750 → 800 | 50 | [2026-07-08-750-to-800.md](2026-07-08-750-to-800.md) |
| 2026-07-02 | 700 → 750 | 50 | [2026-07-02-700-to-750.md](2026-07-02-700-to-750.md) |
| 2026-06-28 | 650 → 700 | 50 | [2026-06-28-650-to-700.md](2026-06-28-650-to-700.md) |
| 2026-06-17 | 600 → 650 | 50 | [2026-06-17-600-to-650.md](2026-06-17-600-to-650.md) |
| 2026-06-12 | 550 → 600 | 50 | [2026-06-12-550-to-600.md](2026-06-12-550-to-600.md) |
| 2026-06-03 | 500 → 550 | 50 | [2026-06-03-500-to-550.md](2026-06-03-500-to-550.md) |

## How a New Increment Is Recorded

The generator detects new apps by diffing the current manifest against the previous app-id snapshot stored at `data/.app-snapshot.json` in the gallery repo. On every run:

1. Load the previous snapshot (or seed a baseline on the first run).
2. Compute the set of new app IDs in the current manifest.
3. If the diff is non-empty, write `YYYY-MM-DD-A-to-B.md` and prepend a row to this index.
4. Persist the new snapshot for the next run.

Rebuild runs (`RUN_MODE=rebuild`) skip increment generation and reset the snapshot to the current manifest.
