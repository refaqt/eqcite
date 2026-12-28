# 2026-04-22 — Simulation config `model.damping` means damping ratio ζ

**Context:** The simulation config key `simulation.model.damping` was being interpreted as a damping coefficient \(c\) (N·s/m) in `src/simulate_system.py`, but users expect to specify a damping ratio ζ (dimensionless) when configuring a mass-spring-damper model.

**Decision:** Treat `simulation.model.damping` as **damping ratio ζ** and derive the damping coefficient internally as \(c = 2\,\zeta\,\sqrt{k m}\) (equivalently \(2 m \omega_n \zeta\)). Default to ζ=0.02 when the key is omitted.

**Alternatives considered:**
- Add a new key `model.damping_ratio` while keeping `model.damping` as coefficient \(c\) for backward compatibility.
- Keep accepting \(c\) and rename the key to `model.damping_coeff`.

**Consequences:**
- This is a **semantic breaking change** for anyone who previously supplied \(c\) under `model.damping`.
- The simulation configuration matches typical vibration/controls practice (ζ is easier to specify and compare across systems).
