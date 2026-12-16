# kafka-schema-validator

[English](README.md) · [Українська](README.uk.md)

Order payload validation service over **FastAPI** (`kvalidator/api.py`) that checks required fields (`order_id`, `user_id`, positive finite `amount`) and routes payloads to the target topic or a `.DLQ` suffix.

---

## Endpoints

- `GET /health` — Service health check
- `POST /api/v1/validate` — Validate an order message and return target routing topic

## Quick Start

```bash
pip install -r requirements.txt
uvicorn kvalidator.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
