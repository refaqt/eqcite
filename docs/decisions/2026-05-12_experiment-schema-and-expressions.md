# 2026-05-12 — FRF experiment configuration schema + restricted expressions

**Context:** Channel mapping was tied to global `sensitivities.json` keys and hard-coded `sensor_model` transforms (`F_x`, `x_tool`, …). Users need editable sensors, mapping, optional math on mapped channels, and explicit per-direction FRF I/O without maintaining parallel “tool vs spindle” branches in the filtering UI.

**Decision:** Introduce `sensor_catalog`, `mapping`, `expressions`, `analysis_io` (X/Y each with force-only input and acceleration-only output), and optional `simulation_signal_map`. Implement expressions with a **whitelisted `ast`** evaluator (`src/expression_eval.py`) allowing `+ - * /`, unary `+/-`, and `sin`/`cos` only, referencing **mapping names** (v1). Persist GUI defaults as `AppSettings.default_experiment_config`. Migrate legacy JSON in-memory via `experiment_config.migrate_legacy_experiment_cfg`.

**Alternatives considered:** Adding `numexpr`/`asteval`; allowing expressions to reference other expressions (requires dependency ordering); keeping `sensor_model` in the default file path forever.

**Consequences:** `load_data` gains a second code path keyed on non-empty `sensor_catalog`. CLI `main.py` derives `frf_pairs_x/y` from `analysis_io` when the new schema is active. Stability analysis still uses its legacy path until unified.
