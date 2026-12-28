# 2026-03-20 — PowerShell pip command used invalid `&&`

**WARNING (repeated):** This mistake has now happened multiple times. Treat `&&` as invalid in this repository’s PowerShell workflow.

**What happened:** The `venv` dependency install command failed because `&&` is not a valid statement separator in PowerShell in this environment.

**Root cause:** I used shell-style `&&` chaining instead of PowerShell-safe command chaining.

**Fix applied:** Re-ran the installation using PowerShell `;` separators and then verified the venv import smoke test.

**Prevention rule:** In PowerShell, prefer `;` or separate commands; avoid `&&`.

**Affected files:** `requirements.txt`
