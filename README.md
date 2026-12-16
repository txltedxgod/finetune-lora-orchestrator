# finetune-lora-orchestrator

[English](README.md) · [Українська](README.uk.md)

Instruction-tuning dataset validator exposed via **FastAPI** (`lora/api.py`) that checks JSON dataset records for non-empty `instruction` and `output` string fields.

---

## Endpoints

- `GET /health` — Service health check
- `POST /api/v1/validate-dataset` — Validate instruction/output dataset records

## Quick Start

```bash
pip install -r requirements.txt
uvicorn lora.api:app --host 0.0.0.0 --port 8000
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
