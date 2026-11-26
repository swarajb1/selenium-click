# selenium-click

A lightweight Python automation utility for performing periodic mouse clicks at randomized intervals, built with [PyAutoGUI](https://pyautogui.readthedocs.io/), [Pydantic Settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/), and [Poetry](https://python-poetry.org/).

---

## Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Development](#development)
- [License](#license)

---

## Overview

`selenium-click` reads its runtime configuration from a `.env` file and dispatches a clicking workflow based on the configured `PURPOSE`:

- **`Single Click 2` (`PurposeEnum.SINGLE_CLICK_2`)** — Implemented in `selenium_click/work/click_auto.py`. Runs up to `10,000` iterations, waiting a randomized duration between `1x` and `2x` `SINGLE_CLICK_TIME_SECONDS` before clicking at the current mouse cursor position (`pyautogui.position()`) and logging each click with a timestamp.
- **`Single Click` (`PurposeEnum.SINGLE_CLICK`)** — Defined in `selenium_click/work/one_click.py`. Currently a placeholder that raises `NotImplementedError`.

> **Note:** `selenium` is included as a project dependency in `pyproject.toml`, while the active clicking implementation uses `pyautogui`.

---

## Project Structure

```text
selenium-click/
├── LICENSE                       # GNU General Public License v3.0
├── Makefile                      # Setup, run, clean, and .env generation targets
├── README.md                     # Project documentation
├── poetry.lock                   # Locked Poetry dependencies
├── pyproject.toml                # Project metadata and dependencies
├── run.bat                       # Windows launcher script
├── .env.template                 # Environment variable template
├── .pre-commit-config.yaml       # Pre-commit hook configuration
└── selenium_click/
    ├── main.py                   # Application entry point
    ├── enums.py                  # PurposeEnum definitions
    ├── core/
    │   └── config.py             # Environment-aware Pydantic settings
    ├── utils/
    │   └── logger.py             # Logging setup and click/start helpers
    └── work/
        ├── click_auto.py         # Automated cursor-position clicking loop
        └── one_click.py          # Unimplemented single-click stub
```

---

## Requirements

- **Python** `^3.11`
- **Poetry** (or `pip` + `.venv` via the `Makefile`)
- On macOS/Linux/Windows, appropriate OS permissions for `pyautogui` to read the cursor position and control mouse clicks (for example, macOS Accessibility permissions for your terminal/IDE).

---

## Installation

### Option 1: Using the `Makefile` (macOS / Linux)

The `Makefile` expects a virtual environment at `./.venv`:

```bash
# 1. Create a virtual environment
python3 -m venv .venv

# 2. Generate .env, install Poetry, install dependencies, and set up pre-commit
make install
```

### Option 2: Using Poetry Directly

```bash
# 1. Copy the environment template
cp .env.template .env

# 2. Install dependencies
poetry install

# 3. (Optional) Install pre-commit hooks
poetry run pre-commit install
```

---

## Configuration

Settings are loaded from `.env` via `python-dotenv`, `starlette.config.Config`, and `pydantic-settings` in `selenium_click/core/config.py`.

### Environment Variables

| Variable | Type | Default | Description |
| --- | --- | --- | --- |
| `PURPOSE` | `PurposeEnum` | `"Single Click"` | Workflow to run. Use `"Single Click 2"` for the automated PyAutoGUI clicker (`"Single Click"` raises `NotImplementedError`). |
| `SINGLE_CLICK_TIME_SECONDS` | `int` | `20` | Base interval in seconds between clicks. Actual sleep per iteration is `SINGLE_CLICK_TIME_SECONDS * (1 + random())`. |
| `FLAVOUR` | `EnvFlavour` | `dev` | Environment profile: `dev` (sets `DEBUG=True`), `stg`, or `prod`. |
| `PROJECT_NAME` | `str` | `"selenium-click"` | Project identifier logged at startup. |
| `DEBUG` | `bool` | `False` (`True` in `dev`) | Enables debug flag in settings. |

### Example `.env`

```env
SINGLE_CLICK_TIME_SECONDS=20
PURPOSE="Single Click 2"
FLAVOUR=dev
```

---

## Usage

### macOS / Linux

Using `Makefile`:

```bash
make run
```

Or using Poetry directly:

```bash
PYTHONPATH=selenium_click poetry run python selenium_click/main.py
```

### Windows

Ensure your `.venv` is set up and `.env` is configured, then run:

```bat
run.bat
```

### Runtime Behavior

1. On startup, `main.py` logs all active configuration fields to `INFO`.
2. When `PURPOSE="Single Click 2"`, `click_auto()` sleeps for a randomized interval (`SINGLE_CLICK_TIME_SECONDS` to `2 * SINGLE_CLICK_TIME_SECONDS` seconds), reads the current cursor coordinates, performs a mouse click at `(x, y)`, and logs:

   ```text
   INFO:root:clicked number 1 : clicked at 2026-11-25 15:30:00.123456
   ```

3. Press `Ctrl+C` in the terminal to stop the loop early (or move the mouse to a screen corner if PyAutoGUI's fail-safe is triggered).

---

## Development

### Code Quality & Formatting

Development dependencies defined in `pyproject.toml`:

- `black` (line length `119` in pre-commit)
- `isort` (`--profile black`)
- `autoflake`
- `flake8`
- `mypy`
- `pytest`

Pre-commit hooks (`.pre-commit-config.yaml`) also run `pyupgrade`, `upgrade-type-hints`, `add-trailing-comma`, standard `pre-commit-hooks`, and `markdownlint`.

Run pre-commit across all files:

```bash
poetry run pre-commit run --all-files
```

Remove `__pycache__` directories:

```bash
make clean
```

---

## License

This project is licensed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) for full details.
