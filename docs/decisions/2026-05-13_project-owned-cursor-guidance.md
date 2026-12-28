# 2026-05-13 — Project-owned Cursor agent guidance

**Status:** Superseded by [Adopt doqs and the shared agent kit](2026-12-28_adopt-doqs-layout.md).

**Context:** Agent behavior lived in global Cursor User Rules and a legacy `.cursorrules` file, so teammates did not inherit the same instructions and guidance could load twice.

**Decision:** Store shared agent instructions in `.cursor/rules/` and `.cursor/skills/`; keep incident and pattern data in `docs/mistakes.md` and `docs/skills.md`; use one small always-on `core.mdc` plus scoped or intelligent rules elsewhere.

**Alternatives considered:** `AGENTS.md` only; keeping User Rules as the source of truth; many always-on rule files duplicating User Rules verbatim.

**Consequences:** Contributors get consistent Agent behavior from git; User Rules should stay empty or limited to personal preferences outside this repo; other repos can copy the portable kit described in `.cursor/README.md`.
