# 2026-04-22 — Auto-export FRF artifacts on GUI save

**Context:** The GUI created analysis folders with `results/figures`, `results/tables`, and `results/logs`, but those folders were often empty because the GUI only saved `analysis.json` and kept plots/results in-memory.

**Decision:** On **Save analysis** in the GUI, export the current FRF figures (PNG), FRF tables (CSV), and an export log (`export_log.json`) into the analysis folder’s `results/` subtree.

**Alternatives considered:**
- Track placeholder files (e.g. `.gitkeep`) to keep directories visible in git
- Only export via explicit “Export…” buttons (separate from save)

**Consequences:**
- Saved analysis folders become self-contained artifacts that can be archived/shared.
- Export depends on having run “Generate results” at least once; when absent, we still write a log with warnings.
