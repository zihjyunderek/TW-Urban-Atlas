# AGENTS.md — TW-Urban-Atlas

Taiwan urban, property and access database (PostgreSQL + PostGIS) built only from open government data, with studies and a static web atlas on top.

## Project facts

| Item | Value |
| --- | --- |
| Run | `uv sync --extra dev` · `uv run pytest` · `uv run ruff check src tests` · `uv run python db/00_setup.py` (native PostgreSQL + PostGIS, `docs/database_setup.md`) |
| Data | `data/catalog.yaml` lists every dataset; `data/raw/` is gitignored and rebuilt by `twatlas.catalog.download`; `data/staged/` holds cleaned Parquet |
| Python | 3.14 via uv — `pyproject.toml` + `uv.lock` |
| Licence | Code BSD 3-Clause (`LICENSE.txt`); data under each source's licence in `data/catalog.yaml` |
| Do not touch | `data/catalog.yaml` licence fields; a study's `data/` once its results are published |

## Gotchas

- Real-price CSVs have **two header rows** (Chinese, then English): read the Chinese row and skip the second. Dates are ROC (`1130515` = 2024-05-15).
- Store geometry in **EPSG:3826** (TWD97 / TM2, metres); reproject to EPSG:4326 only for web output.
- Special-relationship sales (親友、員工、特殊關係) are flagged and excluded from price analysis.
- Download URLs marked `url_checked: null` have not been confirmed; confirm and date them on first use.

## House rules not visible from the code

1. Open data and published methods only. Nothing from any client or employer engagement (data, index definitions, weights, survey items, code or decks) enters this repository, and no client or employer is named.
2. No silent fallbacks: a changed file format fails fast (`realprice.read`).
3. Agents commit locally on `main`; the owner pushes; no pull requests unless asked (Derek-skills 03 §5.1).
4. Ask Derek before deleting data, force-pushing, or publishing anything.

## Skills

Derek's skills are installed platform-side and trigger on demand. Master repo: `D:\Github-2026\Derek-skills` (GitHub `zihjyunderek/Derek-skills`); skills 03, 04, 05, 07, 16 and 18 apply most here.

This file wins over Derek's skills inside this repo; the skills fill what it leaves open. Agents commit locally; the owner pushes (Derek-skills 03 §5.1).

## Decisions & state

`docs/maintenance_log.md` logs each maintenance run; `evals/checks.md` lists the yes/no checks every run must pass.
