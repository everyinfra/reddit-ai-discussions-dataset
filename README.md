# Reddit AI & Generative Content Discussions Dataset

> Large-scale Reddit posts and comments reacting to AI-generated content across subreddits — cleaned into ZSTD Parquet with subreddit distribution leaderboard.

[![Rows](https://img.shields.io/badge/rows-2,299,906-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`2,299,906` total rows, `242.6 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/reddit-ai-discussions-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `reddit_ai_discussions.parquet` | 2,299,906 | 242.62 MB | [Download Parquet](https://github.com/everyinfra/reddit-ai-discussions-dataset/releases/do |

## Top 15 Breakdown by Subreddit

| Subreddit | Records |
| --- | --- |
| DefendingAIArt | 918,359 |
| ChatGPT | 538,195 |
| aiArt | 272,293 |
| ArtistHate | 241,969 |
| LocalLLaMA | 128,503 |
| antiai | 81,908 |
| WritingWithAI | 60,692 |
| ai_trading | 28,361 |
| dalle2 | 27,436 |
| MediaSynthesis | 1,334 |
| math | 223 |
| cursor | 203 |
| algotrading | 127 |
| StableDiffusion | 94 |
| quant | 89 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/reddit-ai-discussions-dataset/releases/download/v2026.12/reddit_ai_discussions.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("reddit_ai_discussions.parquet")
```

## Schema Preview (`reddit_ai_discussions.parquet`)

| Column | Parquet Type |
| --- | --- |
| `source` | `VARCHAR` |
| `id` | `VARCHAR` |
| `record_kind` | `VARCHAR` |
| `disclosure` | `VARCHAR` |
| `subreddit` | `VARCHAR` |
| `score` | `DOUBLE` |
| `reactions` | `VARCHAR[]` |
| `text` | `VARCHAR` |
| `topic` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Fetch live Reddit subreddit posts, comments, and developer pain-point discussions via EveryInfra REST API.

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-reddit-a&utm_source=github&utm_medium=dataset&utm_campaign=reddit-ai-discussions-dataset
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/ai-content-reception (reddit/reddit_other subset) and public platform feeds) and enriched with reproducible refresh tooling._
