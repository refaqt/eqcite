# 2026-05-12 — Multi-measurement FRF + complex-domain averaging

**Context:** Users often record repeated tap tests per direction (X/Y). We need to compare individual measurements under identical analysis settings and also compute a representative average trace. Averaging must be physically meaningful for complex frequency-domain quantities.

**Decision:** Support selecting **multiple measurement CSVs per direction** in the FRF GUI. In each results tab, let users select the displayed measurement via a **filename dropdown**. For frequency-domain results, add an **Average** checkbox that overlays an additional **black** trace.

- **FFT magnitude:** average complex rFFT bins, then `abs()`.
- **Coherence / force PSD:** average Welch spectra on the frequency grid, then compute (\u03b3\u00b2 from \u0304P_ur, \u0304P_uu, \u0304P_rr; force PSD from \u0304P_uu).
- **FRF / Bode / Real(FRF):** average Welch spectra, then apply the configured estimator (H1/H2/Hv) via `frf_estimation.average_frf_from_processing`, then derive compliance from averaged accelerance. Do **not** use `mean(H_i)` across taps.

**Alternatives considered:**
- Average magnitude/phase directly (incorrect for complex data)
- Use pyFRF’s multi-tap averaging path everywhere (larger refactor; GUI currently uses a lighter SciPy-based path)
- Pair X and Y measurements by index (not desired; X/Y should be independent)

**Consequences:**
- Additional UI state (per-tab measurement selection, per-tab average toggle).
- Requires retaining complex FFT bins and Welch/CSD spectra terms in the GUI processing structure.
- Produces averages that respect complex cancellation/phase, aligning with standard FRF practice.
