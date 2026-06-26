# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

OctoBot is a free, open-source cryptocurrency trading bot (live trading, paper trading, and backtesting) written primarily in Python 3.13, with a growing set of Rust crates compiled to Python extensions via PyO3/maturin. It is a **monorepo** built with [Pants](https://www.pantsbuild.org/) (`pants.toml`, `pants_version = 2.30.0`).

Trading/exchange/strategy-specific logic does **not** live here — it lives in *tentacles* (the `packages/tentacles/` source tree, installed at runtime under a root-level `tentacles/` directory). See "Tentacles" below.

## Repository layout

- `octobot/` — top-level application: bootstrap, CLI, orchestration. `octobot/cli.py` defines the `OctoBot` console entrypoint (`octobot.cli:main`, also reachable via `start.py`). `octobot/octobot.py` is the main `OctoBot` runtime class. Version lives in `octobot/__init__.py` (`VERSION`).
- `packages/*` — self-contained domain packages, each its own Pants source root (e.g. `octobot_commons`, `octobot_trading`, `octobot_evaluators`, `octobot_backtesting`, `async_channel`, `octobot_services`, `octobot_node`, `octobot_flow`, `octobot_sync`, `trading_backend`, `octobot_connectors`, `octobot_tentacles_manager`). Each has its own `BUILD`, `requirements.txt`, `tests/`, and `standard.rc`.
- `packages/tentacles/` — the bundled tentacle modules (Trading, Evaluator, Services, Backtesting, Agent, Automation, Meta, profiles) that get packaged and installed.
- `tests/` — top-level app tests (`unit_tests`, `functional_tests`). `additional_tests/` — integration suites (`exchanges_tests`, `historical_backend_tests`, `supabase_backend_tests`) that hit external services and are not part of the standard unit run.
- `pants-plugins/` — custom Pants backend (`python_plugins`), e.g. the `package_shell_command` target used to build Rust wheels.
- `infra/` — Ansible deployment for the sync server. `docker/`, `Dockerfile`, `docker-compose*.yml` — container builds.

## Architecture (the big picture)

OctoBot is an **async, channel-driven** system. Data flows through `async_channel` (publish/subscribe channels with producers and consumers) rather than direct calls. The key pipeline:

1. **Exchange connectors** (`octobot_trading`, `octobot_connectors`, plus exchange *tentacles*) fetch market data and push it into channels.
2. **Evaluators** (`octobot_evaluators` + Evaluator tentacles: TA, social, real-time) consume market data and emit evaluation matrices.
3. **Trading modes** (Trading tentacles) consume evaluations and decide on orders; `octobot_trading` executes them against a real exchange or the trade simulator.
4. **Backtesting** (`octobot_backtesting`) replaces live exchange data with historical data sources, reusing the same evaluator/trading pipeline so strategies behave identically live vs. backtest.
5. **Services & interfaces** (`octobot_services` + Services tentacles) provide the web UI, Telegram, notifications, and external connectors (TradingView, OpenAI/Ollama, etc.).

The `OctoBot` class wires these together via *channels* and a `task_manager`. Packages depend downward (`octobot` → packages); cross-package coupling goes through `octobot_commons` (enums, constants, config, databases, logging) and `async_channel`.

This decomposition is intentional (see `CONTRIBUTING.md`): the bot is multi-strategy, multi-exchange, multi-crypto. **Strategy- or exchange-specific changes belong in a tentacle, not in this generic code.** Changes specific to a single cryptocurrency/pair are rejected.

## Build, test, lint

Python is 3.13 (constraint `>=3.12`). The canonical build is via Pants; for local iteration, an editable/dev install with pytest is usually faster.

### Pants (canonical, matches CI)
```bash
pants package :OctoBot                       # build the OctoBot wheel into dist/
pants list --filter-target-type=package_shell_command ::   # list Rust wheel build targets
pants package :OctoBot $(pants list --filter-target-type=package_shell_command ::)  # full CI build (wheel + Rust wheels)
```

### Tests (pytest)
CI installs the built wheel + `dev_requirements.txt`, then runs each package's tests separately. Locally, from a package dir or the repo root:
```bash
pytest tests -n auto --dist loadfile         # app tests (run from repo root)
cd packages/<pkg> && pytest tests -n auto --dist loadfile   # a single package's tests
pytest tests/unit_tests/path/test_x.py::test_name           # a single test
DISABLE_SENTRY=True pytest ...               # CI sets this; avoids Sentry init in tests
```
Notes:
- `packages/node` and `packages/flow` import tentacles, so their tests must run from the repo root: `PYTHONPATH=.:$PYTHONPATH pytest packages/node/tests -n auto --dist loadfile`.
- `packages/tentacles_manager` tests must run **without** xdist (`pytest tests`, no `-n auto`).
- `additional_tests/` suites hit live exchanges / Supabase and are run on demand, not in the standard unit job.

### Lint
Pylint with a per-package or root `standard.rc` (PEP8, `max-line-length = 120`, `fail-under=10.0`). Use the package's own `standard.rc` if present, otherwise the root one:
```bash
pylint --rcfile=standard.rc octobot/
pylint --rcfile=packages/commons/standard.rc packages/commons/
```

### Running the bot
```bash
OctoBot                  # or: python start.py
OctoBot --simulate       # paper-trading only
OctoBot --backtesting --backtesting-files <file>
OctoBot tentacles --install --all --location output/any_platform.zip   # install tentacles (required before first run)
OctoBot node | sync      # node mode / sync server
```

## Tentacles

Tentacles are OctoBot's plugin units. The source lives in `packages/tentacles/`; the tentacles manager (`octobot_tentacles_manager`) packages them into a zip and installs them into a root-level `tentacles/` directory at runtime. Many app/`node`/`flow` tests require tentacles to be installed first (CI does: `OctoBot tentacles -d packages/tentacles -p any_platform.zip` then `--install --all`). The `tentacles/` directory at repo root is generated, not source-controlled application code.

## Adding a package or Rust crate

`packages/README.md` is the authoritative guide — read it before adding either. Registering a new package requires updating **four** places: the package's own `BUILD`, the root `BUILD` (`PACKAGE_SOURCES` / `PACKAGE_REQS` / `PACKAGE_FULL_REQS`), `pants.toml` `[source].root_patterns`, and the test matrix in `.github/workflows/main.yml`.

Rust crates live under `packages/<pkg>/crates/` and are auto-discovered by the root `Cargo.toml` workspace (`members = ["packages/*/crates/*"]`). Pattern: a pure-Rust `*_core` crate (logic, `cargo test`-able) plus a `*_py` PyO3 bridge crate built into a wheel by maturin via a `package_shell_command` Pants target. Rust is validated in CI with `cargo clippy --workspace -- -D warnings` and `cargo test --workspace`; the package's `standard.rc` must whitelist the compiled extension (`extension-pkg-whitelist=<module>_rs`).

## Conventions

- PRs target the `dev` branch (not `master`) for this repo and the tentacles repo; other repos use `master`.
- Every change must come with pytest test(s) under the relevant `tests/` dir.
- Prefer comprehensions/generators over loops; use `try/except` over `if` when the `if` is almost always true; keep local variables only when they improve clarity.
- New external dependencies are discouraged — make the import optional at import time, or open an issue first.
