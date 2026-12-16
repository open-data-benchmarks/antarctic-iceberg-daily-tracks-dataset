# Antarctic Iceberg Daily Position Tracks Dataset (1980–2026)

> Multi-decade daily Antarctic iceberg tracking positions and trajectories — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-515,393-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`515,393` total rows, `2.4 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/antarctic-iceberg-daily-tracks-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `antarctic_iceberg_daily_tracks_dataset.parquet` | 515,393 | 2.39 MB | [Download Parquet](https://github.com/open-data-benchmarks/antarctic-iceberg-daily-tracks- |

## Dataset Files & Schema Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `antarctic_iceberg_daily_tracks_dataset.parquet` | 515,393 | 2.39 MB | 冰山, 日期, 纬度, 经度, 长 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/antarctic-iceberg-daily-tracks-dataset/releases/download/v2026.12/antarctic_iceberg_daily_tracks_dataset.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("antarctic_iceberg_daily_tracks_dataset.parquet")
```

## Schema Preview (`antarctic_iceberg_daily_tracks_dataset.parquet`)

| Column | Parquet Type |
| --- | --- |
| `冰山` | `VARCHAR` |
| `日期` | `VARCHAR` |
| `纬度` | `VARCHAR` |
| `经度` | `VARCHAR` |
| `长` | `VARCHAR` |
| `宽` | `VARCHAR` |
| `来源` | `VARCHAR` |
| `插值` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-iceberg-d&utm_source=github&utm_medium=dataset&utm_campaign=antarctic-iceberg-daily-tracks-dataset) for structured `googlemaps` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/antarctic-icebergs and original public open records) and enriched with reproducible refresh tooling._
