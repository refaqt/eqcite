# 2026-04-22 — Used bash heredoc in PowerShell

**What happened:** I tried to run a multi-line Python snippet using bash-style heredoc (`python - <<'PY' ...`) and it failed to parse in PowerShell.

**Root cause:** Assumed bash heredoc syntax would work in the current PowerShell environment.

**Fix applied:** Re-ran the command using `python -c` with an inline script string.

**Prevention rule:** On Windows/PowerShell, avoid bash heredocs; use `python -c`, a temporary `.py` file, or PowerShell-native piping.

**Affected files:** None (command-line only)
