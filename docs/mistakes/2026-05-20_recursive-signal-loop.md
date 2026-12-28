# 2026-05-20 — Recursive filtering signal emission loop

**What happened:** Targeted tests crashed with an access violation after repeatedly recursing through `FrfFilteringPage._emit_filtering_changed()` and `build_filtering_cfg()`.

**Root cause:** `build_filtering_cfg()` called `_refresh_preview()`, which emits `filtering_changed`, which called `build_filtering_cfg()` again.

**Fix applied:** Removed side effects from `build_filtering_cfg()` so it only returns config data and no longer triggers preview/signal updates.

**Prevention rule:** Keep `build_*` data-construction methods side-effect free; never emit Qt signals from inside a function that is also used by signal emitters.

**Affected files:** `src/gui/pages/frf.py`
