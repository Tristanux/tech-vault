---
tags: [charsheets, tooling]
---

# CharSheets — Tooling

> How we build, check, and test. Separate from the architecture because tooling can change independently of the stack.

## Frontend — Svelte 5 + TypeScript

| Concern | Tool | Why |
|---------|------|-----|
| Build & dev server | **Vite** | Default for Svelte. Handles TS compilation, HMR, bundling, static asset serving. Near-instant dev startup. |
| Type checking | **`svelte-check`** + **`tsc --noEmit`** | Vite strips types for speed (doesn't validate them). These run type checking separately — `svelte-check` for `.svelte` files, `tsc` for `.ts` files. |
| Linting | **ESLint** + `typescript-eslint` + `eslint-plugin-svelte` | Catches logic errors, unused variables, accessibility issues in Svelte templates. |
| Formatting | **Prettier** + `prettier-plugin-svelte` | Formats `.svelte`, `.ts`, `.css` consistently. No configuration debates. |
| Testing | **Vitest** | Vite-native test runner. Jest-compatible API. Runs tests in the same transform pipeline as the dev server — no separate config needed. |

### Scripts (`package.json`)

```jsonc
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "check": "svelte-check --tsconfig ./tsconfig.json",
    "typecheck": "tsc --noEmit",
    "lint": "eslint .",
    "format": "prettier --write .",
    "test": "vitest",
    "test:ci": "vitest run"
  }
}
```

## Backend — Python + FastAPI

| Concern | Tool | Why |
|---------|------|------|
| Package management | **Poetry** | Lockfile-based, standard pyproject.toml, separates dev and production dependencies. The safe, well-documented choice. |
| Type checking | **mypy** | Standard Python type checker. `strict = true` in config. Catches null safety, missing returns, type mismatches. |
| Linting | **Ruff** | Replaces Flake8, isort, pyflakes, and dozens of plugins. Written in Rust — runs in milliseconds. The modern standard. |
| Formatting | **Ruff** (formatter) | Same tool formats and lints. Replaces Black. No dual-config headaches. |
| Testing | **pytest** + `pytest-asyncio` + `httpx` | `pytest` is universal. `pytest-asyncio` for async endpoint tests. `httpx` is the async HTTP client for testing FastAPI (can call endpoints directly without a running server via `TestClient` or `AsyncClient`). |
| Environment | **pydantic-settings** | Loads `.env` files, validates config with Pydantic models. Type-safe settings from day one. |

### Scripts (`pyproject.toml` + Justfile)

```toml
# pyproject.toml
[tool.poetry.group.dev.dependencies]
pytest = "^8"
pytest-asyncio = "^0.24"
httpx = "^0.28"
mypy = "^1"
ruff = "^0.7"
pydantic-settings = "^2"
```

```makefile
# Justfile — task runner for backend commands
# Install: cargo install just  (or use Make)

dev:
    poetry run uvicorn app.main:app --reload

test:
    poetry run pytest

test-cov:
    poetry run pytest --cov=app --cov-report=term

typecheck:
    poetry run mypy app

lint:
    poetry run ruff check app tests

format:
    poetry run ruff format app tests

check: typecheck lint
    # Run all static checks
```

## Git Hooks — pre-commit

Run checks before every commit. Catches issues before they reach CI.

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml

  # Frontend
  - repo: https://github.com/pre-commit/mirrors-prettier
    rev: v4.0.0-alpha.8
    hooks:
      - id: prettier
        types_or: [svelte, typescript, javascript, css]

  # Backend
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.7.0
    hooks:
      - id: ruff
      - id: ruff-format
```

## Future — CI

Not needed yet. When manual checking becomes painful, add a script or GitHub Actions to run the same commands: `npm run check && npm run typecheck && npm run lint && npm run test:ci` for the frontend, `ruff check && mypy && pytest` for the backend.

## What Was Skipped

| Skipped | In favor of | Why |
|---------|-------------|-----|
| Flake8 | Ruff | Ruff does everything Flake8 does, plus formatting, plus isort, in a single tool at 10-100x the speed. There's no reason to use Flake8 on a new project in 2026. |
| Black | Ruff format | Same reason — one tool for linting + formatting. |
| uv | Poetry | uv is faster and gaining traction, but Poetry is more stable, better documented, and what you'll find in most tutorials. We can switch later if needed — the `pyproject.toml` format is standardized. |
| pip + requirements.txt | Poetry | Lockfile, dev dependency separation, deterministic builds. pip's `--require-hashes` approach is more manual. |
| Jest | Vitest | Vitest is faster, Vite-native, and has the same API. No reason to use Jest alongside Vite. |
