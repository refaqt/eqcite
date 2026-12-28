# 2026-04-22 — Toggle FRF GUI traces via Matplotlib legend picking

**Context:** We want to show raw signals and multiple processing steps (bias/window/filter variants) in the FRF GUI without adding extra plotting dependencies, and still allow users to interactively select/deselect traces.

**Decision:** Use **Matplotlib legend click toggling** (pick events) in the embedded Qt figures (see `src/gui/pages/frf.py`) so clicking a legend entry hides/shows the corresponding trace (with alpha change on the legend item).

**Alternatives considered:**
- Adding a dedicated Qt trace checklist UI next to each plot (more widgets + more state to keep in sync)
- Switching to a different plotting library with built-in trace toggles (larger dependency/architecture change)

**Consequences:**
- Keeps the GUI lightweight and consistent with existing Matplotlib embedding.
- Requires re-wiring pick handlers after re-plotting, but avoids building a parallel UI for visibility state.
