# AGENTS.md

Guidance for coding agents. See README.md for the full picture.

## What this is

marimo lessons on prompt caching for Anthropic and OpenAI. Lessons run in replay mode by default (recorded provider responses, no key, no network). Live mode uses the user's own API key.

## Commands

```bash
uv sync --locked --python 3.12                        # set up exactly as CI does (uv.lock is the source of truth)
uv sync                                               # set up for local work
uv run pytest -q                                      # runs every lesson in replay mode, and checks recordings and prices
uv run marimo check lessons/[0-9][0-9]_*.py           # the exact lint command CI runs
uv run python tools/molab_links.py --check README.md  # molab table matches lessons/
uv run python tools/molab_links.py --write README.md  # regenerate the molab table
uv run marimo edit lessons/<file>.py                  # edit a lesson
```

Run the three check commands before pushing. `uv run marimo check lessons/` also lints the helper modules, so it can report things CI does not.

## Layout

- `lessons/`: one notebook per lesson and provider, plus shared helpers (`guide.py`, `economics.py`)
- `recordings/`: trimmed real provider responses, one JSON file each
- `diagrams/`: SVG diagrams
- `tests/`: replay smoke tests and checks
- `tools/`: `molab_links.py`, which generates the molab table

## CI and release

- `.github/workflows/ci.yml` runs on pushes to `main` and on pull requests: `uv sync --locked --python 3.12`, pytest, `marimo check` on the numbered lessons, and the molab `--check`.
- `.github/workflows/release.yml` runs when a `v*` tag is pushed. It runs pytest and publishes a GitHub release whose molab links are pinned to that commit.

## Adding a lesson

- Name it `NN_<anthropic|openai>_<slug>.py` in `lessons/`. Tests and the molab table find lessons with the glob `[0-9][0-9]_*.py`, so other names are skipped.
- It must run in replay mode with no key and no network, and show `REPLAY` plus a `cache_read` or `cached_tokens` field (`tests/test_lessons.py` checks this).
- Then regenerate the molab table with `--write README.md`, and update the Lessons table and the lesson count and description in `README.md` by hand.

## Recordings

- Do not hand-edit `recordings/*.json`.
- `tests/test_lessons.py` requires the keys `provider`, `model`, `sdk_version` and `captured_at`, a `provider_usage` field (top level or on every turn), a size cap (4000 bytes, or 9000 for multi-turn files), and none of the strings `api_key`, `bearer` or `sk-`.

## Rules

- Do not hand-edit the molab table in `README.md`. Regenerate it with `uv run python tools/molab_links.py --write README.md`.
- Never commit API keys or `.env`. Do not read or print `.env`. Its variables are listed in `.env.example`.
- Do not run lessons in live mode or make network calls. Keep every lesson runnable in replay mode with no key and no network.
- When changing the dated prices in `lessons/economics.py`, recheck them against the sources, then update `PRICES_CHECKED` there and the matching date in the Prices section of `README.md`. Lesson 4 warns when prices are over 60 days old (`STALE_AFTER_DAYS`).
- Keep GitHub Actions in `.github/workflows/` pinned to commit hashes, with the version in a trailing comment.
