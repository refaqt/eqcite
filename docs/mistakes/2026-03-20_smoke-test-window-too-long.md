# 2026-03-20 — Stability smoke test window_duration too large

**What happened:** I ran the stability smoke test with `window_duration=1.0` on a file that only contained ~0.25s of data (5000 samples at 20kHz), causing `negative dimensions are not allowed` inside the rolling-window computation.

**Root cause:** Rolling-window code computed an invalid number of windows because the requested window length exceeded the available signal duration.

**Fix applied:** Re-ran the stability smoke test with `window_duration=0.2` (and `show_plot=False`), which completed successfully.

**Prevention rule:** When running stability/rolling-window code, ensure `window_duration` is small enough relative to the data duration (`len(time)/fs`) to keep the computed window count non-negative.

**Affected files:** `src/stability_measurement.py`
