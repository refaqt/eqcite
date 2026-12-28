# 2026-04-22 — Persist default FRF sensor configuration in app settings

**Context:** The FRF GUI allows editing channel mapping and sensitivity mapping, and sensitivity values. Users want a one-click way to persist a preferred configuration and have it restored automatically on the next launch without modifying the shared experiment config templates under `config/`.

**Decision:** Add a “Save as default” action under FRF → **Experiment configuration** that stores the full experiment schema blob in `config/app_settings.json` (via `AppSettings.default_experiment_config`) and auto-applies it on startup. Legacy triples (`default_channel_mapping`, `default_sensitivity_mapping`, `default_sensitivities`) remain readable for migration only.

**Alternatives considered:**
- Overwriting `config/config_before_cabinet_assembly.json` to make it the new “default”
- Storing a separate `config/default_sensor_config.json` file

**Consequences:**
- Defaults become per-user/per-workstation (appropriate for wiring and local calibration), while experiment configs remain shareable templates.
- `app_settings.json` now includes more than folder paths, but remains a single place for user preferences.
