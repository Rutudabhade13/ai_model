# Goodfind — AI-powered e-commerce demo

A beginner-friendly, responsive storefront built with vanilla HTML, CSS, and JavaScript, backed by FastAPI. It serves a local JSON product catalog, validates cart totals on the server, and can answer catalog questions through Google's Gemini API.

> The catalog is sample data. It does not represent real products, inventory, shipping, or availability. The cart is a demo only; it does not place orders or process payments.

## Features

- Responsive home page, category navigation, product search, and category filters.
- Product cards and a browser-persisted shopping bag with quantity controls.
- Server-calculated cart prices and totals; client-provided prices are never trusted.
- Optional Gemini shopping assistant using a limited, relevant slice of the catalog.
- Structured, catalog-validated AI recommendations, bounded conversation history, input/output limits, and in-memory per-IP rate limits.
- FastAPI health, catalog, search, cart, and chat APIs with Pydantic validation.

## Technology

- Python 3.10+
- FastAPI, Pydantic, and Uvicorn
- Google's official `google-genai` Python SDK
- HTML5, CSS3, and vanilla JavaScript modules
- JSON product data; no database

## Project layout

```text
backend/
  config.py
  main.py
  data/products.json
  models/schemas.py
  routes/{ai,cart,products}.py
  services/{gemini_service,product_service,rate_limiter}.py
  tests/test_api.py
frontend/
  index.html
  products.html
  cart.html
  css/style.css
  js/{app,cart,chatbot,home,products}.js
.env.example
requirements.txt
```

## Install and run

From the project directory in PowerShell:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
if (!(Test-Path .env)) { Copy-Item .env.example .env }
```

Set `GEMINI_API_KEY` in `.env` to a key from [Google AI Studio](https://aistudio.google.com/apikey). Keep this key private; `.env` is excluded by `.gitignore`. Without a key, the storefront and catalog endpoints still work, while chat returns a clear configuration error.

Start the app from the project directory:

```powershell
python -m uvicorn backend.main:app --reload
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). The frontend is served by FastAPI, so it uses the same origin as the API; no separate frontend server is required. Interactive API docs are at `/docs`.

## Configuration

| Variable | Default | Notes |
| --- | --- | --- |
| `GEMINI_API_KEY` | unset | Required only for live AI chat. Read server-side only. |
| `GEMINI_MODEL` | `gemini-3.1-flash-lite` | Model ID listed as stable in [Google's model documentation](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite). Availability depends on the API project and its quota. |
| `MAX_OUTPUT_TOKENS` | `300` | Maximum accepted value is 300. |
| `MAX_INPUT_LENGTH` | `500` | Maximum accepted value is 500 characters. |
| `MAX_REQUESTS_PER_MINUTE` | `10` | Maximum accepted value is 10 per client IP. |
| `MAX_REQUESTS_PER_DAY` | `100` | Maximum accepted value is 100 per client IP. |

The app validates numeric configuration at startup. The API key is optional for running the non-AI demo. To use another model, set `GEMINI_MODEL` to a model enabled for your Google AI API project.

## API

- `GET /api/health` — `{"status":"ok"}`
- `GET /api/products` — all products; optional `?category=Electronics`
- `GET /api/products/{product_id}` — one catalog product; `404` when missing
- `GET /api/categories` — distinct category names
- `GET /api/search?q=headphones` — case-insensitive search across name, category, description, and brand
- `POST /api/cart/validate` — validates IDs and quantities and calculates totals from catalog prices
- `POST /api/ai/chat` — catalog-grounded Gemini response and validated recommendations

Example cart request:

```json
{
  "items": [
    {"product_id": "elec-001", "quantity": 2}
  ]
}
```

Example chat request:

```json
{
  "message": "I'm looking for wireless headphones",
  "history": []
}
```

Responses use normal HTTP status codes: `422` for invalid input, `404` for unknown products, `429` when the AI request limit is reached, `503` for missing credentials or provider errors, and `504` for an AI timeout. Search queries must not be empty.

## AI security and limitations

- The Gemini key stays in the backend environment and is never sent to browser code.
- The service retrieves up to 10 keyword-relevant catalog items before calling Gemini; it does not send the entire catalog.
- Only the last five messages are passed as history. Messages are limited to 500 characters and generation is capped at 300 output tokens.
- Model recommendations must reference IDs in the supplied catalog slice. Product recommendation cards and their prices are reconstructed from the backend catalog, not trusted from model output.
- System instructions and validation reduce hallucinations but cannot guarantee that every sentence generated by an LLM is factually correct. Check catalog details directly; do not treat the assistant as inventory, order, or payment data.
- Rate limits use in-memory state, are keyed by the connecting client IP, and reset when the server restarts. This is suitable only for a local demo/single process; use shared persistent rate-limit storage and trusted proxy configuration for production or multiple workers.
- Never commit `.env`, deploy a development server as production, or expose the service without production-grade authentication, monitoring, and abuse controls.

## Tests

```powershell
python -m pytest
```

Tests cover startup/catalog loading, health, search, product details, cart calculations, invalid input, optional-key behavior, and conversation-history bounds. Live Gemini behavior requires a configured key and is intentionally not called by the automated test suite.

## Screenshots

Add screenshots of the home page, product listing, and shopping bag here.
