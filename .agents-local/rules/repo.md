# eqcite: rules for this repository

## What this repository is

Python software that runs beside a machine: it estimates the frequency response (FRF: how strongly
a structure vibrates at each frequency) and measures milling stability from recorded signals. It has
a desktop program (PySide6) and a script entry point. There is no hardware design in this repository.

It follows the doqs layout for a software project in its own repository: the folder shape in
`doqs/docs/architecture/firmware-and-software.md`, section "Software". It has no `cad/`, `bom/`,
`architecture/` or `modules/`; do not add them. `okh.toml` exists because the doqs checks need it.

## Where things go

| You are adding | It goes in |
| --- | --- |
| Program code | `src/eqcite/` (the importable package) |
| A stand-alone helper script | `src/eqcite/tools/` |
| Tests | `tests/` |
| Shared settings and example experiments | `config/` |
| A new dependency | `requirements.txt` (`pyproject.toml` reads it) |
| A reusable coding pattern | `.agents-local/skills/patterns/SKILL.md` |
| Data sheets, papers and code made by others | `docs/datasheets/`, `docs/papers/`, `docs/reference-code/` |

## Hard rules

- Install once with `pip install -e .`. The `-e` matters: the program finds `config/` through the
  location of its source files.
- Run commands from the repository root. Run the tests before you finish:
  `python -m unittest discover -s tests -p "test*.py" -v`
- Tests that open windows need `QT_QPA_PLATFORM=offscreen` when there is no screen.
- Never commit measurement data or `config/app_settings.json`.
- People use PowerShell on Windows here. In commands for them, do not use `&&`, `cd /d` or bash
  heredocs. Use `;` or separate commands.
- Run `python doqs/doqs.py check` before a pull request. It must pass.
- Do not run `doqs generate` or `doqs pre-pr`: they make an empty `bom/` and `graph/`, and then the
  licence check fails. To refresh the licence files, run `python doqs/scripts/apply_licenses.py`.
- Code is GPL-3.0 and `docs/` is CC BY-SA 4.0. Files made by others keep their own terms: see
  `docs/LICENSE`.
