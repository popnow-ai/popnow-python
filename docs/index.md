# PopNow Python SDK

Typed Python client for **[PopNow AI](https://popnow.ai)** (`https://api.popnow.ai/api/v1`) — turn text, images, and audio into AI videos, images, music, and speech using Kling, Seedance, Wan, Vidu, MiniMax, Nano Banana, GPT Image, Flux, Suno, and more, billed pay-as-you-go in USD.

!!! info "Canonical documentation"
    This site mirrors the Python SDK reference for [popnow-ai/popnow-python](https://github.com/popnow-ai/popnow-python). For the complete platform reference, OpenAPI schema, live model catalog, and console guides, see **[popnow.ai/docs](https://popnow.ai/docs)**.

## Key features

- **Sync and async clients**: `PopNow` and `AsyncPopNow` built on `httpx` (the single runtime dependency), supporting Python 3.9–3.13.
- **One-line generators**: `client.images.generate()`, `client.images.edit()`, `client.videos.generate()`, `client.audio.music()`, `client.audio.speech()`, and `client.audio.transcribe()`.
- **USD quotes and automatic refunds**: quote any request in USD before creating a task (`client.jobs.quote()`), lock the maximum charge with `expected_cost_usd`, and failed or expired runs release their hold automatically.
- **Exact decimal accounting**: USD amounts (`cost_usd`, `max_charge_usd`, `available_usd`) stay decimal strings so precision is never lost to floating point.
- **Idempotent retries**: automatic `Idempotency-Key` generation and backoff on `429` / `500` / `503` honoring `Retry-After`.
- **Uploads, library, and webhooks**: local file uploads (`popnow://f/...`), LoRA imports, persistent Asset Library (`popnow://a/...`), and webhook signature verification.

## Installation

```bash
pip install popnow
```

Create an API key in the [PopNow API Console](https://popnow.ai/api/console/keys), add USD funds in [API Billing](https://popnow.ai/api/console/billing), and export the key:

```bash
export POPNOW_API_KEY="sk-popnow-..."
```

Keep API keys strictly on your server; never ship them in browser or mobile apps.

## Ecosystem links

| Resource | URL |
| --- | --- |
| PopNow Website | [popnow.ai](https://popnow.ai) |
| Official Documentation | [popnow.ai/docs](https://popnow.ai/docs) |
| OpenAPI Specification | [popnow.ai/docs/openapi.yaml](https://popnow.ai/docs/openapi.yaml) |
| Model Catalog | [popnow.ai/api/models](https://popnow.ai/api/models) |
| API Pricing | [popnow.ai/api/pricing](https://popnow.ai/api/pricing) |
| Developer MCP Server | [popnow.ai/api/mcp](https://popnow.ai/api/mcp) |
| Source Repository | [github.com/popnow-ai/popnow-python](https://github.com/popnow-ai/popnow-python) |
