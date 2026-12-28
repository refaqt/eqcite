# 2026-12-28 — eqcite uses doqs and the shared agent kit

**Role(s):** software

## What happened

The repository now has the same layout and agent rules as the other Refaqt repositories. The code is
an installable package called `eqcite`. No calculation changed: only file locations, import names and
the text of some messages.

The reasons are in [the decision](../decisions/2026-12-28_adopt-doqs-layout.md).

The licences follow doqs too: code stays GPL-3.0, and our own documents are now CC BY-SA 4.0.

GitHub now runs the tests on Linux and Windows, and the doqs checks, on every pull request.

## Open Questions

- May the paper in `docs/papers/` stay in this public repository? The owner must check this.
