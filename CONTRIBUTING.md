# Contributing

Setup, once: install [uv](https://docs.astral.sh/uv/), then run `uv sync` in the repo root. This also installs the dev dependencies (pytest).

## Lint

The repo has no separate linter. Lint means checking the lesson notebooks with marimo, as CI does:

```bash
uv run marimo check "lessons/[0-9][0-9]_*.py"
```

## Unit tests

```bash
uv run pytest -q
```

This runs every lesson in replay mode. It needs no API key and no network, but it takes a few minutes.
