# 2026-04-22 — Qt (PySide6) desktop GUI + analysis folder format

**Context:** The existing workflows were driven by JSON files and CLI-style entry points, but iterating on configurations and intermediate plots was becoming cumbersome. We need a GUI that can later evolve into the primary way to drive FRF and stability analysis.

**Decision:** Implement a desktop GUI using **Qt via PySide6**, with an **analysis folder** persistence format: `analysis.json` snapshot + `results/figures` + `results/tables`. Keep global sensor sensitivities persisted in `config/sensitivities.json`.

**Alternatives considered:**
- Staying with JSON-only configuration
- Reintroducing Tkinter for a “no extra dependency” GUI
- Web UI (e.g. Streamlit)

**Consequences:**
- Adds a runtime dependency (`PySide6`).
- Enables a scalable UI (tabs, sidebars, embedded Matplotlib figures) and a durable save/load story that can be GUI-driven later.
- Stability pipeline remains legacy-mapping-dependent initially; the GUI will surface this and a later refactor can unify mapping via `load_data`.
