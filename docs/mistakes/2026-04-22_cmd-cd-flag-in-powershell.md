# 2026-04-22 — Used `cd /d` (cmd syntax) in PowerShell

**What happened:** The GUI launch failed because `cd /d` is `cmd.exe` syntax and PowerShell treated `/d` as an invalid positional parameter.

**Root cause:** Mixed `cmd.exe` directory-change flags into a PowerShell command.

**Fix applied:** Switched to PowerShell-native `Set-Location -Path "..."` (or `cd "..."` without `/d`).

**Prevention rule:** In PowerShell, avoid `cmd.exe`-specific flags like `cd /d`; use `Set-Location` / `cd` with just the path.

**Affected files:** None (command-line only)
