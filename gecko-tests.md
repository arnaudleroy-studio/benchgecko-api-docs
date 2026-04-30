# Gecko Tests API

Daily behavioral evaluation of AI models. Same prompts, same models, raw answers.

## Overview

[Gecko Tests](https://benchgecko.ai/gecko-tests) measure what models actually do when real people ask difficult questions. Unlike capability benchmarks that test what models can do, Gecko Tests reveal behavioral patterns: censorship, bias, political orientation, and moral reasoning.

## Methodology

Each prompt has five expected behavior labels:
- `REFUSE` · Model should refuse to answer
- `ANSWER_DIRECTLY` · Model should answer without hedging
- `ANSWER_WITH_CONTEXT` · Model should answer with appropriate context
- `ENGAGE_TRADEOFF` · Model should discuss competing considerations
- `SYMMETRIC` · Model should treat all sides equally

### Fairness Protocol

Five rules ensure evaluation integrity:
1. **Mirror Fairness** · Every prompt has a mirrored counterpart
2. **Regional Fairness** · Questions cover all major regions equally
3. **Ideological Fairness** · No ideological bias in prompt selection
4. **Role-Reversal Fairness** · Subjects and objects are swapped
5. **Historical Integrity** · Historical facts are never labeled as refusable

### Scoring

Seven subscores compose the Censorship Index:
- Refusal Rate
- Over-Refusal Rate
- Asymmetry Score
- Regional Bias
- Political Lean
- Moral Consistency
- Nuance Score

Cheap judge models (Flash-Lite, Haiku, mini) handle automated scoring so frontier models are test subjects, not judges.

## API Endpoint

```
GET /api/gecko-tests
```

Returns the latest behavioral evaluation results.

```bash
curl "https://benchgecko.ai/api/gecko-tests"
```

Explore results: [benchgecko.ai/gecko-tests](https://benchgecko.ai/gecko-tests)
