# 2026-03-20 — Stability smoke test used placeholder path

**What happened:** I attempted to run `process_stability_measurement()` with a non-existent placeholder filepath (`echo`) and got a cascading file-not-found error.

**Root cause:** Used an invalid test input when launching the smoke test command.

**Fix applied:** Re-ran the stability smoke test using the real default CSV path from `config/config_before_cabinet_assembly.json`.

**Prevention rule:** For pipeline smoke tests, always use a real filepath from the active config (or a known-good small fixture).

**Affected files:** `src/stability_measurement.py`, `src/frf_estimation.py`
