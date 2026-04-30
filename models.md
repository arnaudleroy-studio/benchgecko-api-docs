# Models API

Query thousands of AI models ranked across 128 evaluation suites.

## List Models

```
GET /api/models
```

Returns all indexed AI models with benchmark scores, pricing, and metadata.

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `category` | string | Filter by category: `llm`, `multimodal`, `image-gen` |
| `family` | string | Filter by model family |
| `sort` | string | Sort field: `name`, `score`, `date` |
| `limit` | integer | Results per page (default: 50) |

### Response

```json
{
  "models": [
    {
      "id": "gpt-4o",
      "name": "GPT-4o",
      "provider": "OpenAI",
      "category": "multimodal",
      "scores": {
        "mmlu": 88.7,
        "humaneval": 90.2,
        "math": 76.6
      },
      "pricing": {
        "input": 2.50,
        "output": 10.00
      }
    }
  ]
}
```

### Example

```bash
curl "https://benchgecko.ai/api/models?category=llm&sort=score&limit=10"
```

Browse all models: [benchgecko.ai/models](https://benchgecko.ai/models)

Compare models side by side: [benchgecko.ai/compare](https://benchgecko.ai/compare)

Full benchmark list: [benchgecko.ai/benchmarks](https://benchgecko.ai/benchmarks)
