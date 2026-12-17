# finetune-lora-orchestrator

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/finetune-lora-orchestrator/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/finetune-lora-orchestrator/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Instruction-tuning dataset validator exposed via **FastAPI** (`lora/api.py`) that checks JSON dataset records for non-empty `instruction` and `output` string fields.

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
lora/ (__init__.py, api.py, pipeline.py)
pyproject.toml
requirements.txt
tests/ (test_lora.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn lora.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `POST /api/v1/validate-dataset`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
