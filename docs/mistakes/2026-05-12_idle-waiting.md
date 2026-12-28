# 2026-05-12 — Waited via sleep instead of progressing

**What happened:** I paused work in multiple 30s wait blocks rather than continuing exploration/implementation while background scans were running.

**Root cause:** Reached for a “wait” loop out of habit instead of switching to parallel exploration or direct reads.

**Fix applied:** Continued by directly exploring the codebase and executing tasks in parallel where possible.

**Prevention rule:** Never use idle waiting while unblocked; if background work is running, proceed with independent exploration/implementation steps.

**Affected files:** None (process only)
