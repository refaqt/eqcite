# 2026-05-12 — Force-only FRF input and acceleration-only output

**Context:** Displacement FRF is derived from accelerance via \(1 / -\omega^2\); mixing arbitrary physical types breaks compliance/accelerance interpretation.

**Decision:** Classify variables from catalog units (`N` vs `m/s²`) and expression AST homogeneity; expose only matching names in the Input/Output tab; validate `analysis_io` on save and at FRF run for the new schema.

**Alternatives considered:** Letting users pick any variable and soft-warning only; inferring units from expressions with mixed references.

**Consequences:** Users cannot select an arbitrary voltage trace as “output” without labeling the catalog row as `m/s²` (physical meaning remains user responsibility).
