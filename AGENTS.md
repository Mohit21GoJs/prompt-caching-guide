# AGENTS.md

Guidance for coding agents. See README.md for the full picture.

## What this is

marimo lessons on prompt caching for Anthropic and OpenAI. Lessons run in replay mode by default (recorded provider responses, no key, no network). Live mode uses the user's own API key.

## Commands

```bash
uv sync                                               # set up
uv run pytest -q                                      # runs every lesson in replay mode
uv run marimo check lessons/                          # lint the notebooks
uv run python tools/molab_links.py --check README.md  # molab table matches lessons/
uv run marimo edit lessons/<file>.py                  # edit a lesson
```

## Layout

- `lessons/`: one notebook per lesson and provider, plus shared helpers (`guide.py`, `economics.py`)
- `recordings/`: trimmed real provider responses, one JSON file each
- `diagrams/`: SVG diagrams
- `tests/`: replay smoke tests and checks
- `tools/`: `molab_links.py`, which generates the molab table

## Rules

- Do not hand-edit the molab table in `README.md`. Regenerate it with `uv run python tools/molab_links.py --write README.md`.
- Do not hand-edit `recordings/*.json`.
- Never commit API keys or `.env`.
- Keep every lesson runnable in replay mode with no key and no network.
- When changing the dated prices in `lessons/economics.py`, recheck them against the sources and update the date.
- Keep GitHub Actions in `.github/workflows/` pinned to commit hashes.
