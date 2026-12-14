# AGENTS.md

## Public interface
- The public interface is the HTTP API exposed by `eradication_data_requirements.api:api` (FastAPI), served via uvicorn (see `docker-compose.yml` service `external_erd_api`). `DOCS.md` lists its elements; `CHANGELOG.md` records only changes to those elements.

## Project facts (verifiable)
- Python package/module: `eradication_data_requirements` (`pyproject.toml`, `eradication_data_requirements/__init__.py`).
- Package version is `__version__` in `eradication_data_requirements/__init__.py`.
- Runtime deps and Python >=3.9: `pyproject.toml`. Dev/test tools installed in `Dockerfile`.

## Developer commands
- `make install` — install editable package (`pip install --editable .`).
- `make check` — black --check (line-length 100), flake8 (max-line-length 100), mypy for `eradication_data_requirements/` and `tests/`.
- `make tests` — `pytest --verbose`.
- `make coverage` — pytest with `--cov=eradication_data_requirements --cov-report=xml` (runs `make setup` first).
- `make mutants` — mutmut run (expects zero results).
- `make format` — black line-length 100 for module and tests.
- CI (`.github/workflows/actions.yml`) runs `make check`, `make coverage`, `make mutants` inside the built Docker image.

## Structure / entrypoints
- API routes: `eradication_data_requirements/api.py` (`api = FastAPI()`; POST endpoints).
- CLI (Typer): `eradication_data_requirements/cli.py` (`app`); not packaged as a console script in `pyproject.toml`.
- Core logic modules live under `eradication_data_requirements/` (plotting, CPUE/resampling/bootstrap/population status).

## Conventions / quirks
- Formatting/lint config is enforced by Makefile commands (black/flake8 line-length 100; mypy on module and tests).
- API tests use `fastapi.testclient.TestClient` against `eradication_data_requirements.api.api` (`tests/test_api.py`).
- Some endpoints return JSON/streamed JSON; plot endpoints return image bytes (`image/png` or `image/{format}`) via `StreamingResponse`.
- `docker-compose.yml` maps `external_erd_api` container port 10000 to host 1001.
