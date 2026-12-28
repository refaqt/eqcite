# Onboarding

How to set up, run, and find your way around this repository.

## Prerequisites

- **Python 3.12+** (3.10+ likely works; match your team standard)
- **Git**
- Optional: **Arduino IDE / toolchain** if you work with embedded firmware referenced by your workflow (firmware may live outside this repo)

## Setup

1. Clone the repository with its submodules: `git clone --recurse-submodules https://github.com/refaqt/eqcite.git`.
   To fill or update `doqs/` and `.agents/` later, run `bash setup-tooling.sh` (on Windows: double-click `setup-tooling.bat`).
2. Create and activate a virtual environment (example):

   ```bash
   python -m venv venv
   # Windows PowerShell:
   .\venv\Scripts\Activate.ps1
   ```

3. Install the package and its dependencies. Keep the `-e`: the program finds `config/` through its source folder.

   ```bash
   pip install -e .
   ```

## Running the GUI

Run from the repository root:

```bash
python -m eqcite.gui.app
```

- The GUI supports FRF and stability tabs, plus saving/loading analyses.
- App-level settings (default save folder, **default FRF experiment configuration**, last-selected file paths) are stored in `config/app_settings.json`.

## Running the main pipeline

The package expects to be run **from the repository root** so imports and default paths resolve (`config/`, etc.).

```bash
python -m eqcite.main
```

Defaults are set in `src/eqcite/main.py` (`DEFAULT_CONFIG`, `DEFAULT_SENS`). Edit `config/example_experiment_frf.json` or `config/example_experiment_stability.json` and point `DEFAULT_CONFIG` if you need a different experiment file.

- **`analysis_type`: `"frf"`** — FRF estimation over configured CSV paths and FRF pairs.
- **`analysis_type`: `"stability_measurement"`** — Stability measurement flow over configured files.

## Unit tests

From the repository root (after `pip install -e .`):

```powershell
python -m unittest discover -s tests -p "test*.py" -v
```

## Tools under `src/eqcite/tools/`

Run individual scripts as modules or scripts depending on how each file defines `main` (check the file header). Examples include data acquisition (`data-acquisition.py`), G-code helpers, and utilities.

## Where to read next

| Doc | Use |
|-----|-----|
| `docs/architecture.md` | Module map and data flow |
| `.agents-local/skills/patterns/SKILL.md` | Project-specific reusable patterns |
| `docs/decisions/` | Past technical decisions (ADRs) |
| `docs/mistakes/` | What went wrong and how to avoid it |
| `docs/log/` | Work by date |

## IDE notes

There is a nested `.idea` under `src/`; team preference may be to open the **repo root** in the IDE for consistent paths and `python -m eqcite.main`.

## Agents

`AGENTS.md` is the start file for every agent tool. It is generated, so do not edit it. Rules for this
repository are in `.agents-local/rules/repo.md`. Shared rules are in `.agents/`.
