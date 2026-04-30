# Agents API

Compare AI agents across capability dimensions.

## Overview

The [Agent Leaderboard](https://benchgecko.ai/agents) scores 165+ AI agents on their real-world capabilities: coding, research, automation, and tool use.

## API Endpoint

```
GET /api/agents
```

Returns all indexed agents with capability scores and metadata.

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `category` | string | Filter by category: `coding`, `research`, `automation`, `general` |
| `sort` | string | Sort by: `score`, `name`, `date` |

### Example

```bash
curl "https://benchgecko.ai/api/agents?category=coding&sort=score"
```

Browse agents: [benchgecko.ai/agents](https://benchgecko.ai/agents)
