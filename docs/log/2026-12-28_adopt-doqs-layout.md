# 2026-12-28 — eqcite uses doqs and the shared agent kit

**Role(s):** software

## What happened

The repository now has the same layout and agent rules as the other Refaqt repositories. The code is
an installable package called `eqcite`. No calculation changed: only file locations, import names and
the text of some messages.

The reasons are in [the decision](../decisions/2026-12-28_adopt-doqs-layout.md).

## Open Questions

- Should doqs get a type for repositories with only software? Until then, `doqs check` fails here on
  the two licence checks.
