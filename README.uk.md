# finetune-lora-orchestrator

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/finetune-lora-orchestrator/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/finetune-lora-orchestrator/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Валідатор датасетів для instruction-tuning на **FastAPI** (`lora/api.py`), який перевіряє записи на наявність непорожніх рядків у полях `instruction` та `output`.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `2` маршрутів, зокрема `GET /health`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
lora/ (__init__.py, api.py, pipeline.py)
pyproject.toml
requirements.txt
tests/ (test_lora.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn lora.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `POST /api/v1/validate-dataset`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
