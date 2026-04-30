# BenchGecko API Documentation

**The AI Economy, Tracked.**

[BenchGecko](https://benchgecko.ai) tracks the entire AI economy in one place. Thousands of AI models ranked across 128 evaluation suites, cross-provider pricing with daily history, company valuations and the AI Bubble Index, compute supply chain monitoring, developer mindshare metrics, and daily behavioral testing through [Gecko Tests](https://benchgecko.ai/gecko-tests).

## Endpoints

All data is accessible through a free REST API. No authentication required for public endpoints.

| Endpoint | Description |
|----------|-------------|
| `/api/models` | All AI models with scores and metadata |
| `/api/benchmarks` | 128 evaluation suites with methodology |
| `/api/pricing` | Cross-provider inference pricing |
| `/api/economy` | Company valuations and funding data |
| `/api/agents` | Agent capability scores |
| `/api/gecko-tests` | Behavioral evaluation results |

Full interactive documentation: [benchgecko.ai/api-docs](https://benchgecko.ai/api-docs)

## Quick Start

```bash
# Get all models
curl https://benchgecko.ai/api/models

# Get a specific model
curl https://benchgecko.ai/api/models/gpt-4o

# Get pricing comparison
curl https://benchgecko.ai/api/pricing
```

## Platform Links

- [Homepage](https://benchgecko.ai)
- [Models](https://benchgecko.ai/models)
- [Gecko Tests](https://benchgecko.ai/gecko-tests)
- [Economy Dashboard](https://benchgecko.ai/economy)
- [Compute Hub](https://benchgecko.ai/compute)
- [Mindshare](https://benchgecko.ai/mindshare)
- [API Documentation](https://benchgecko.ai/api-docs)
- [GitHub](https://github.com/BenchGecko)
