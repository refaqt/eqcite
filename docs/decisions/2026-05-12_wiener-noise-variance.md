# 2026-05-12 — Wiener noise variance + independent bias vs local window

**Context:** The legacy Wiener path used `mean(x²)` on the raw trace while filtering bias-corrected data, which inflated `noise` vs SciPy’s local variance and could zero the output. Users also need separate control of the sliding “quiet segment” length and SciPy’s `mysize`.

**Decision:** Use **`np.var(..., ddof=0)`** for noise power (same scale as `scipy.signal.wiener` `lVar`). Estimate noise on the **bias-corrected** signal. Implement sliding **min-variance** bias removal in `signal_processing.remove_bias_window`. Expose **`bias_window_size`** in the FRF GUI analysis block (and duplicate to top-level `experiment_cfg` for snapshots); require **`filtering.params.wiener.mysize`** when the Wiener step runs. Coerce Wiener **`mysize`** to **odd** ≥ 3. Batch params gain explicit **`wiener_mysize`** independent of **`bias_window_size`**.

**Alternatives considered:** Keeping backward-compatible fallbacks when `mysize` or `bias_window_size` are missing in saved JSON; rejected until explicitly requested.

**Consequences:** Older saved analyses without the new fields may fail at run time until re-saved from the GUI. CLI configs should include `bias_window_size` / `wiener_mysize` (and optional `filtering` mirroring the GUI) for parity.
