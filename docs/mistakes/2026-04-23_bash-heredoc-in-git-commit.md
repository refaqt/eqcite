# 2026-04-23 — Used bash-style heredoc in `git commit` under PowerShell

**What happened:** A `git commit -m "$(cat <<'EOF' ... EOF)"` command failed to parse because the bash heredoc syntax isn’t valid in PowerShell.

**Root cause:** Reused a bash-oriented commit-message pattern in a PowerShell terminal session.

**Fix applied:** Re-ran `git commit` using multiple `-m` flags (PowerShell-safe) to provide subject + body.

**Prevention rule:** In PowerShell terminals, avoid bash heredocs and command substitutions; use PowerShell here-strings or `git commit -m "subject" -m "body"`.

**Affected files:** None (command-line only)
