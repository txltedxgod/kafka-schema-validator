# kafka-schema-validator

[English](README.md) · [Українська](README.uk.md)

Сервіс валідації payload-повідомлень замовлень на **FastAPI** (`kvalidator/api.py`), що перевіряє наявність `order_id`, `user_id` і коректної суми `amount`, повертаючи цільовий топік або суфікс `.DLQ`.

---

## Ендпоїнти

- `GET /health` — Перевірка стану сервісу
- `POST /api/v1/validate` — Перевірка повідомлення та визначення маршруту (`topic` / `topic.DLQ`)

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn kvalidator.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
