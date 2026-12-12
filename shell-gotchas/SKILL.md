---
name: shell-gotchas
description: Portable Bash, zsh and sed pitfalls (GNU vs BSD sed, zsh globbing, word-splitting, read-only variables, echo escapes). Use before writing non-trivial shell commands, especially on macOS or when the shell is zsh.
---

# Shell gotchas

Check `sed --version` and `echo $SHELL` once if a command behaves oddly, then apply the matching rule.

## sed

- GNU and BSD `sed` differ, and which one runs depends on `PATH` order. BSD errors look like `invalid command code` or `extra characters at the end of d command`.
- Use `awk`, or `gsed` when installed, for anything beyond a simple `s///`.
- For in-place edits use `gsed -i` (GNU) explicitly. Never `sed -i ''`: under GNU it edits the file, then fails with `can't read : No such file`, and a retry applies the edit twice.

## zsh

- An unquoted argument containing `?` or `&` (`gh api repos/o/r/contents/f?ref=main`), or a glob that matches nothing, fails with `no matches found`. Quote it, or check the directory first.
- Unquoted `$var` is not word-split: `set -- $pair` or `for x in $list` receives one argument, which surfaces as a misleading downstream error. Pass values explicitly or use a function with positional arguments.
- `echo "$JSON" | jq` breaks because zsh `echo` expands `\n` inside strings (`control characters ... must be escaped`). Use `printf '%s' "$JSON" | jq`.
- `status` is read-only (alias for `$?`) and `path` is tied to `$PATH`: `read -r host path` wipes `PATH`, then every command is `command not found`. Use other variable names.
- `"$var:path"` silently applies a history modifier (`:r`, `:h`, `:t`): `git show "origin/$b:file.yaml"` becomes `origin/mainile.yaml`. Brace the variable: `"origin/${b}:file.yaml"`.

## Verify

Re-run the command with `set -x` (Bash) or `setopt xtrace` (zsh) and confirm the expanded arguments are what you intended.
