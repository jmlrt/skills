---
name: git
description: "Git workflow conventions: worktrees, commits, rebase, pre-commit hooks, and pushing branches. Use before starting code changes in a repo, and whenever committing, rebasing, or pushing."
---

# Git workflow

Use `git -C <abs path>` (or absolute paths) in Bash calls; never `cd <repo> &&`.

## Worktrees (all code changes)

Code changes happen in a worktree created before any edit. Not required for doc-only or local-only (no remote) repos.

- Run `git worktree list` at session start, after a summary, and before creating one; reuse what exists. A `.worktrees/<name>/.git` pointing nowhere is a dead leftover, safe to `rm -rf`.
- Create at `.worktrees/<name>` (name = branch with `/` → `-`; add `.worktrees/` to the repo's `.git/info/exclude` so it is never staged): `git -C <repo> worktree add --no-track .worktrees/fix-foo -b fix/foo origin/main`.
  - `--no-track` is required: otherwise the branch tracks `origin/main` and `push.default=upstream` pushes to main.
  - Start from `origin/main` (`git -C <repo> fetch origin main` first). Use local `main` only when it holds unpushed commits you need.
  - Existing remote branch: `git -C <repo> worktree add .worktrees/bootstrap-foo -b bootstrap/foo origin/bootstrap/foo`.
- If edits already landed in the main checkout: `git stash`, create the worktree, `git stash pop` inside it.
- Always Read/Edit/Write through the worktree's absolute path; main-checkout paths edit main silently.
- After merge: `git -C <repo> worktree remove .worktrees/<name> && git -C <repo> branch -d <branch>`. If the cleanup command fails in your environment (permissions, sandbox, repo outside the primary CWD), hand the user the exact command to run instead of a cleanup script.

## Commits

- Subject ≤72 chars, imperative; body explains WHY if non-obvious.
- Amending prior work: `fixup!` / `squash!` commits (`autosquash = true`).
- pre-commit must pass; run `pre-commit run` if hooks aren't installed. Formatter hooks (shfmt, black, end-of-file-fixer) fix files in place when they fail the commit: `git add` the reformatted files and retry. For a failing `check-jsonschema` hook, inspect its entry and arguments to identify the schema source. If it uses `--builtin-schema vendor.*`, compare against the schema bundled at the pinned rev, which may lag upstream; if it uses `--schemafile`, inspect that file or URL instead.
- Committing one hunk of a file that also holds someone else's edits: [references/commit-one-hunk.md](references/commit-one-hunk.md).

## Rebase

- Rebase, never merge commits on feature branches (`pull.rebase = true`).
- Non-interactive only: `GIT_EDITOR=true git rebase ...` (`-i` hangs, `--no-edit` is invalid for rebase).
- After resolving conflicts, audit for orphaned files, stale TODOs about merged PRs, and dead imports.

## Pushing

- New branches: explicit refspec `git push -u origin HEAD:refs/heads/<name>`. `push.default=upstream` otherwise targets the start-point branch (main). Verify with `gh api repos/<o>/<r>/branches/<name>`, not the push output.
- "Bypassed rule violations for refs/heads/<branch>" in push output means the push landed on a protected branch without review: stop and verify immediately.
- Force push only after a rebase, with `--force-with-lease`.
