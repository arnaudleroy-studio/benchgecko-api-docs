# Compute API

Monitor the AI compute supply chain across five infrastructure layers.

## Overview

The [Compute Hub](https://benchgecko.ai/compute) tracks the physical infrastructure powering AI: from silicon foundries to energy sources.

## Five Layers

| Layer | What We Track |
|-------|--------------|
| **Foundries** | TSMC, Samsung, Intel process nodes and capacity |
| **Chips** | NVIDIA, AMD, Intel, custom silicon (TPU, Trainium) |
| **Memory** | HBM supply, pricing, allocation |
| **Systems** | Server configurations, rack density |
| **Energy** | Power consumption, nuclear deals, renewable capacity |

## Key Indicators

- **AI Compute Demand Index (AICDI)** · Composite score (0-100) measuring compute demand pressure
- **Hyperscaler Capex Tracker** · Capital expenditure across major cloud providers
- **Datacenter Rankings** · 10 regions ranked by AI compute capacity

## API Endpoint

```
GET /api/compute
```

```bash
curl "https://benchgecko.ai/api/compute"
```

Explore the supply chain: [benchgecko.ai/compute](https://benchgecko.ai/compute)
