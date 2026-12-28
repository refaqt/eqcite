# 2026-12-28 — Adopt doqs and the shared agent kit

- **Status:** Accepted

## Context

The repository had its own copy of the agent rules in `.cursor/`, and long single files for decisions,
mistakes and patterns. Other Refaqt repositories share these rules through the submodule `.agents/`
(refaqt-agents) and share the project layout through the submodule `doqs/`. The Python code sat
loose in `src/`, so its package was called `src`, a name that any other project can also use.

## Decision

- Mount `doqs/` and `.agents/` as submodules that follow `main`.
- Use the doqs shape for a software project in its own repository: `README.md`, `pyproject.toml`,
  `src/<package>/`, `tests/`, `config/`, `docs/`. The package is called `eqcite`.
- Do not wrap the code in `software/eqcite/`. doqs uses that path inside a machine repository. When
  the project moves to its own repository, the content of that folder becomes the root.
- Keep one file per decision, mistake and log entry. Patterns move to `.agents-local/`.
- Use the doqs licence set. Code stays GPL-3.0. Our own documents change from GPL-3.0 to CC BY-SA 4.0.

## Consequences

- Commands change: `python -m eqcite.gui.app` replaces `python -m src.gui.app`. Every clone needs
  `pip install -e .` once.
- Older decisions and mistakes still name old paths. `src/x.py` is now `src/eqcite/x.py`.
- `doqs check` passes. It needs an `okh.toml` with the hardware licence CERN-OHL-S, although this
  repository holds no hardware design. The licence files say so.
- Data sheets, papers and code made by others are named as not covered by our licences.
- The kit replaces the old `.cursor/` rules and skills. The rules that were true only here moved to
  `.agents-local/rules/repo.md`.
