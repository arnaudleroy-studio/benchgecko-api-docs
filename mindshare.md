# Mindshare API

Measure developer conversation ownership across the internet.

## Overview

[Gecko Mindshare](https://benchgecko.ai/mindshare) tracks which AI companies and models dominate developer conversations across five platforms.

## Data Sources

| Platform | What We Measure |
|----------|----------------|
| **Reddit** | Mentions, sentiment, subreddit distribution |
| **Hacker News** | Story frequency, comment volume, upvotes |
| **GitHub** | Stars, forks, issues, contributor activity |
| **arXiv** | Paper citations, co-authorship networks |
| **X (Twitter)** | Developer discourse, announcement reach |

## API Endpoint

```
GET /api/mindshare
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `platform` | string | Filter by platform |
| `company` | string | Filter by company |
| `period` | string | Time range: `7d`, `30d`, `90d` |

```bash
curl "https://benchgecko.ai/api/mindshare?period=30d"
```

Explore: [benchgecko.ai/mindshare](https://benchgecko.ai/mindshare)
