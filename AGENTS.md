# Repository Guidelines

## Project Structure & Module Organization

Primary code lives in `cosmos_policy/`. Use `config/` for experiment configs, `datasets/` for dataset loaders and embedding utilities, `models/` and `modules/` for policy/model code, `experiments/robot/{aloha,libero,robocasa}/` for benchmark entrypoints, and `scripts/train.py` for training. Low-level imported upstream code sits under `cosmos_policy/_src/`; change it only when the fix belongs there. Repo docs are in `README.md`, `SETUP.md`, `ALOHA.md`, `LIBERO.md`, and `ROBOCASA.md`. Docker assets live in `docker/`, helper scripts in `bin/`.

## Build, Test, and Development Commands

- `docker build -t cosmos-policy docker` builds the recommended dev container.
- `uv sync --extra cu128 --group dev --group libero` installs a common local setup; swap `libero` for `aloha` or `robocasa` as needed.
- `just install cu128 --group dev --group libero` does the same through the checked-in `justfile` when `just` is installed.
- `just lint` runs pre-commit hooks, Ruff fix, formatting, lockfile checks, and license/link hooks.
- `just pyrefly cosmos_policy` runs static analysis.
- `uv run --group dev pytest cosmos_policy/_src/predict2/tests -q` runs a focused test slice; replace the path with the area you changed.

## Coding Style & Naming Conventions

Target Python 3.10, use 4-space indentation, and stay within the Ruff config (`line-length = 120`). Prefer absolute imports; relative imports are linted against. Follow existing naming: `snake_case` for modules/functions, `PascalCase` for classes, `UPPER_SNAKE_CASE` for constants. Keep benchmark-specific code under its own benchmark folder instead of adding mode flags everywhere.

## Testing Guidelines

Pytest is the test runner. Existing tests use both `*_test.py` and `test_*.py`; follow the local pattern near the code you touch. Add focused tests beside the affected subsystem, especially in `cosmos_policy/_src/...`. Cover changed logic, not just happy paths, and note GPU-only assumptions in the PR.

## Commit & Pull Request Guidelines

Recent history uses short, imperative subjects such as `Update README.md: Add arxiv link and BibTeX` and `Revise README with new links and remove old content`. Keep that style: one topic per commit, direct subject line, no noise. PRs should explain what changed, why, which benchmark or environment it affects, and the exact validation command you ran. Link the issue when one exists, and include logs or screenshots only when they add evidence.

## Security & Configuration Tips

Do not commit model weights, datasets, secrets, or machine-specific files such as `.cuda-name`. Keep large artifacts in external storage or the documented model hubs, and let pre-commit regenerate lock/license outputs instead of editing them by hand.
