# Repository Guidelines

## Project Structure & Module Organization

This repository contains a Python 3.12+ FastAPI board API. Application code lives in `app/`: `main.py` creates the app, `core/` holds shared database, settings, and middleware code, and `projects/`, `tasks/`, and `users/` each group routes, schemas, services, repositories, and models. Database migration configuration is in `alembic.ini`; migration environment and revision files are under `alembic/`. Runtime logging configs are `log_conf.yaml` and `log_conf.prod.yaml`.

## Build, Test, and Development Commands

Dependencies are managed with `uv` and the task shortcuts are in `justfile`:

- `uv sync --dev` installs runtime and development dependencies.
- `just dev` runs the API with reload at `app.main:app`.
- `just prod` runs the API with production logging (for local production-like use).
- `just lint` runs Ruff checks with automatic fixes; review the diff afterward.
- `just format` formats Python files with Ruff.
- `docker compose up -d postgres` starts the PostgreSQL 17 development database.
- `uv run alembic upgrade head` applies database migrations.

## Coding Style & Naming Conventions

Use Python conventions: four-space indentation, `snake_case` for modules/functions/variables, `PascalCase` for classes, and descriptive names. Keep feature-specific logic in its corresponding `app/<feature>/` module, and follow the existing route/schema/service/repository/model separation. Use Ruff (`just format`, `just lint`) before submitting changes.

## Testing Guidelines

No test directory or test runner is currently configured in the repository. For changes, run `just lint` and exercise affected API/database behavior locally; add focused tests when introducing test infrastructure or changing complex behavior. Name future tests `test_*.py` for pytest discovery.

## Commit & Pull Request Guidelines

Git history is unavailable in this checkout, so no repository-specific commit convention can be confirmed. Use a short imperative commit subject (for example, `Add task filtering`). Pull requests should describe the behavior change, note migration or configuration impacts, link any related issue, and include relevant API examples or screenshots when they clarify the change.

## Configuration & Database

Keep credentials and environment-specific settings out of committed source. The Compose file contains development database defaults; configure a safe local database before running the API. Schema changes should be represented by Alembic revisions under `alembic/versions/`.
