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
- Keep the licence as it was: GPL-3.0 for the whole repository.

## Consequences

- Commands change: `python -m eqcite.gui.app` replaces `python -m src.gui.app`. Every clone needs
  `pip install -e .` once.
- Older decisions and mistakes still name old paths. `src/x.py` is now `src/eqcite/x.py`.
- `doqs check` fails on its two licence checks. They expect an `okh.toml` with a hardware
  licence, and doqs has no type for a repository with only software. `doqs generate` would replace
  the GPL-3.0 `LICENSE` with a split over hardware, software and documents, so do not run it here.
- The kit replaces the old `.cursor/` rules and skills. The rules that were true only here moved to
  `.agents-local/rules/repo.md`.
