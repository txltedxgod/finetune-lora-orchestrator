# finetune-lora-orchestrator

[English](README.md) · [Українська](README.uk.md)

Валідатор датасетів для instruction-tuning на **FastAPI** (`lora/api.py`), який перевіряє записи на наявність непорожніх рядків у полях `instruction` та `output`.

---

## Ендпоїнти

- `GET /health` — Перевірка стану сервісу
- `POST /api/v1/validate-dataset` — Валідація записів датасету `instruction` / `output`

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn lora.api:app --host 0.0.0.0 --port 8000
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
