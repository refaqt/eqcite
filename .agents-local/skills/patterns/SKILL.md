---
name: patterns
description: >-
  Use when you change the eqcite program: running the GUI, the analysis folder format, saved defaults, simulation runs, FRF averaging, filtering or plots. Holds the coding patterns that work in this repository.
---

# Project patterns

Patterns that are true only for this codebase. Change or remove an entry in the same change as the
code. The format is in the `maintain-patterns` skill.

---

## Run the GUI
**When to use:** You want to configure and run FRF/stability interactively (instead of editing JSONs by hand).
**Pattern:**
```bash
python -m eqcite.gui.app
```
**Gotchas:** Run from the repo root so `config/` paths resolve. If PySide6 isn’t installed yet, install via `pip install -e .`.
**Last used:** 2026-04-22

---

## Save/load analysis folder format
**When to use:** You want a portable snapshot of an analysis (inputs + GUI state) plus exported outputs (figures/tables).
**Pattern:**
```text
<analysis-name>/
  analysis.json          # format_version: 2; experiment_cfg sanitized for new schema
  results/
    tables/
      time/<direction>/<measurement_key>.csv
      time/<direction>/average.csv
      raw/<direction>/<measurement_key>.csv
      fft/<direction>/<measurement_key>.csv
      fft/<direction>/average.csv
      frequency/<direction>/<measurement_key>.csv
      frequency/<direction>/average.csv
      stability/...
    figures/
      time/<direction>/<measurement_key>/...
      raw/<direction>/<measurement_key>/mosaic.png
      fft/<direction>/<measurement_key>/fft_magnitude.png
      frequency/<direction>/<measurement_key>/...  # coherence, Bode, force_psd
      stability/...
    logs/export_log.json
```
**Gotchas:**
- `analysis.json` must include `format_version: 2`; older snapshots are not loaded.
- Save prompts for a **parent folder** and **analysis name**; the nested tab title updates to that name.
- Load overwrites the **active nested tab** in the current FRF or Stability workspace (switching top-level mode when the snapshot type differs).
- FRF time CSV columns: `time_s`, raw force/response, then processing-step columns; frequency CSV adds `force_psd` / `response_psd` plus coherence and Bode columns; FFT CSV stores per-step magnitude and complex coefficients for average overlays after reload.
- Saved `experiment_cfg` omits legacy `channel_mapping`, `sensitivity_mapping`, and `frf_pairs*` when `sensor_catalog` is non-empty (`experiment_config.experiment_cfg_for_snapshot`).
**Last used:** 2026-05-19

---

## Default FRF experiment configuration (GUI)
**When to use:** You add fields to the FRF experiment schema (catalog, mapping, expressions, `analysis_io`) and need them to survive restarts without editing shared templates under `config/`.
**Pattern:**
```python
# persistence.py — AppSettings.default_experiment_config: dict

# frf_experiment_config.py — page emits default_save_requested with full blob
# main_window.py — _on_save_default_experiment_config merges into AppSettings and save_app_settings()
```
**Gotchas:** Legacy installs may still have `default_channel_mapping`; `MainWindow` prefers `default_experiment_config` when non-empty. **Save as default** clears legacy triples once the new blob is written. When rebuilding Input/Output combos, do not sync IO from stale widgets before applying saved `analysis_io` (capture model IO first, or sync catalog/mapping/expressions only).
**Last used:** 2026-05-13

## Simulation config smoke-run
**When to use:** Quickly verify the FRF pipeline works end-to-end without needing access to measurement CSV paths.
**Pattern:**
```python
import json
from pathlib import Path

cfg = json.loads(Path("config/config_before_cabinet_assembly.json").read_text(encoding="utf-8"))
cfg["analysis_type"] = "frf"
cfg["data_source"] = "simulation"
cfg["simulation"] = {
    "fs": 8000,
    "T": 0.2,
    "model": {"mass": 8.0, "stiffness": 1e6},
    "hammer": {"force": 50.0, "bandwidth_hz": 1000.0},
}

tmp = Path("config/_tmp_sim_config.json")
tmp.write_text(json.dumps(cfg, indent=2), encoding="utf-8")

from eqcite.main import run_frf_pipeline
run_frf_pipeline(tmp, Path("config/sensitivities.json"))
```
**Gotchas:** With **`sensor_catalog`** in the experiment JSON, the second argument is ignored (pass any existing path, e.g. `Path("config/sensitivities.json")`). Welch settings must be valid for short signals; `compute_frf_from_signals()` clamps `nperseg/noverlap` for robustness.
**Last used:** 2026-04-22

---

## Matplotlib trace toggles in FRF GUI
**When to use:** You have multiple overlaid traces in a `MatplotlibFigureWidget` (Qt GUI) and want users to select/deselect lines without building extra Qt controls.
**Pattern:**
```python
# After plotting lines and creating legends:
for ax in fig.axes:
    leg = ax.get_legend()
    if leg is None:
        continue
    for leg_line, orig_line in zip(leg.get_lines(), ax.get_lines()):
        leg_line.set_picker(True)
        leg_line.set_pickradius(5)
        pick_map[leg_line] = orig_line

def on_pick(event):
    line = pick_map.get(event.artist)
    if line is None:
        return
    visible = not line.get_visible()
    line.set_visible(visible)
    event.artist.set_alpha(1.0 if visible else 0.2)
    fig.canvas.draw_idle()

fig.canvas.mpl_connect("pick_event", on_pick)
```
**Gotchas:**
- Build the legend after plotting lines; otherwise there’s nothing to pick.
- If you clear/redraw the figure, rebuild the pick-map (the old artists are gone).
- Keep labels unique enough (prefix with `X:` / `Y:`) so the legend remains readable.
**Last used:** 2026-04-22 (FRF GUI intermediate plots)

---

## Persist last-selected GUI file paths
**When to use:** You want the GUI to remember user-selected input file paths across restarts (without tying them to a specific saved analysis folder).
**Pattern:**
```python
# 1) Add fields to AppSettings (src/eqcite/gui/persistence.py) and persist in config/app_settings.json
# 2) Make the page emit a signal only when the value changes
# 3) In MainWindow, restore under a guard flag so restore doesn't trigger saves

# MainWindow:
self._restoring_settings = True
try:
    self._frf_root.set_file_paths(app_settings.last_frf_x_file, app_settings.last_frf_y_file)
    self._stab_root.set_file_path(app_settings.last_stability_file)
finally:
    self._restoring_settings = False

def _on_frf_file_paths_changed(self, x: str, y: str) -> None:
    if self._restoring_settings:
        return
    app_settings.last_frf_x_file = x
    app_settings.last_frf_y_file = y
    save_app_settings(repo_root, app_settings)
```
**Gotchas:**
- Guard restores to avoid writing settings while populating UI on startup.
- Emit only on changes to avoid frequent writes (e.g. on `editingFinished`).
**Last used:** 2026-04-23

---

## Multi-measurement selectors + complex averaging overlays (FRF GUI)
**When to use:** You’re extending the FRF GUI to handle repeated measurements per direction and want both per-measurement selection and a physically correct “average” in frequency space.
**Pattern:**
```python
# 1) Represent per-direction measurements as a list, keep per-measurement filepath
self._x_measurements: list[_DirectionalMeasurement] = []
self._y_measurements: list[_DirectionalMeasurement] = []

# 2) In each results tab, provide X/Y dropdowns (filename labels)
#    and store per-tab selected indices.
self._tab_selectors: dict[str, tuple[QComboBox, QComboBox]] = {}
self._tab_sel_idx: dict[str, tuple[int, int]] = {}

# 3) For FFT magnitude: average complex rFFT bins first, then abs().
X_avg = np.mean(np.stack(X_list, axis=0), axis=0)
mag = np.abs(X_avg)

# 4) For coherence and FRF: average Welch spectra, then compute.
Pur_avg = np.mean(np.stack(Pur_list, axis=0), axis=0)  # complex
Puu_avg = np.mean(np.stack(Puu_list, axis=0), axis=0)  # real
Prr_avg = np.mean(np.stack(Prr_list, axis=0), axis=0)  # real
coh = (np.abs(Pur_avg) ** 2) / ((Puu_avg * Prr_avg) + 1e-30)
f_hz, H_accel, H_disp = frf_estimation.average_frf_from_processing(procs, estimator_type="H1")

# 5) Do not use mean(per_tap H) for multi-tap FRF average overlays or export.
```
**Gotchas:**
- Don’t average magnitudes/phases directly; that can be wrong when phases differ.
- Don’t use `mean(H_i)` across taps for Welch FRF/Bode averages; use `average_frf_from_processing` (same spectra as coherence).
- Ensure all measurements use the same frequency grid (same sampling + Welch settings). If grids can differ, you must align/interpolate real/imag parts before averaging.
- For FFT magnitude averaging, store/average the **complex rFFT bins** and only then take `abs()`.
**Last used:** 2026-05-12

---

## Wiener + quiet-region detrend (FRF GUI and shared `signal_processing`)
**When to use:** You touch Wiener filtering, detrending, or FRF filtering config (GUI chains are Wiener-only; legacy Savitzky–Golay keys in saved JSON are ignored).
**Pattern:**
- Detrend: `detrend_quiet_regions(time, x, impact_start_s, ringdown_end_s)` where quiet samples are `t < impact_start_s` and `t > ringdown_end_s`.
- Quiet mask for Wiener noise: `quiet_regions_mask(...)` and `calculate_noise_power_from_mask(...)` on the same detrended signal being filtered.
- SciPy window: `apply_wiener_filter_legacy(..., mysize)` with `mysize` independent of trend-estimation timing (coerced odd internally).
**Gotchas:** Missing `filtering.params.wiener.mysize` or missing/invalid `filtering.trend_estimation.{force,response}` bounds raises at compute time by design.
**Last used:** 2026-05-20 (linear detrend replaced bias-window correction)

---

## Scale window overlay in time-signal plots
**When to use:** You plot a window function alongside time-domain processing steps and want it visible at the same amplitude scale as the signal being windowed.
**Pattern:**
```python
# In the processing-step builder (before applying the window):
scale = float(np.max(np.abs(pre_window_signal))) if len(pre_window_signal) else 1.0
if not np.isfinite(scale) or scale <= 0:
    scale = 1.0
steps.append(_SignalStep("window", window * scale))  # display only
windowed = pre_window_signal * window               # computation unchanged
```
**Gotchas:**
- Use `max(abs(.))` so the overlay is visible even for negative-dominant signals.
- Keep the actual windowing math (`signal * window`) unchanged; only scale the displayed `window` trace.
**Last used:** 2026-04-23
