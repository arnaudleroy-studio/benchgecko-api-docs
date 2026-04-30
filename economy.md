# Economy API

Track the financial landscape of the AI industry.

## Overview

The [AI Economy Dashboard](https://benchgecko.ai/economy) aggregates company valuations, funding rounds, revenue estimates, and market concentration metrics into a single view.

## Key Metrics

| Metric | Description |
|--------|-------------|
| AI Bubble Index | Market exuberance indicator based on P/S ratios and funding velocity |
| HHI Concentration | Herfindahl-Hirschman Index for AI market concentration |
| Funding Velocity | Monthly funding volume and round counts |
| Revenue Leaders | Top AI companies by estimated annual revenue |

## API Endpoint

```
GET /api/economy
```

Returns market-wide metrics and company financial data.

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `metric` | string | Specific metric: `bubble-index`, `hhi`, `funding`, `revenue` |
| `company` | string | Filter by company slug |

### Example

```bash
curl "https://benchgecko.ai/api/economy?metric=bubble-index"
```

Browse the dashboard: [benchgecko.ai/economy](https://benchgecko.ai/economy)

Company profiles: [benchgecko.ai/companies](https://benchgecko.ai/companies)
