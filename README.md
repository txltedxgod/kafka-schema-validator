# kafka-schema-validator

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/kafka-schema-validator/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/kafka-schema-validator/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Order payload validation service over **FastAPI** (`kvalidator/api.py`) that checks required fields (`order_id`, `user_id`, positive finite `amount`) and routes payloads to the target topic or a `.DLQ` suffix.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `2` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
kvalidator/ (__init__.py, api.py, validator.py)
pyproject.toml
requirements.txt
tests/ (test_kvalidator.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn kvalidator.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `POST /api/v1/validate`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
