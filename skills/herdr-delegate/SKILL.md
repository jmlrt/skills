---
name: herdr-delegate
description: Delegate a task to a coding agent in its own Herdr worktree workspace, brief it, hand back its blocked prompts, and clean up. Use when the user asks to run a task in a dedicated, separate, or new Herdr agent session.
---

# Herdr delegate

Run a self-contained task (a fix PR, an investigation) in a new Git worktree with its own agent, while this session stays on its goal.
Requires running inside a Herdr pane (`HERDR_ENV=1`, set by both the TUI and the desktop app). Below, `H` is the Herdr CLI for your surface: `herdr` in the TUI, `hc` in the desktop app (they are separate runtimes; panes and workspaces do not cross over). For anything beyond this recipe, run `$H --skill` for the full CLI guide; `--help` on each command group is the authority for flags.

## Start the session

1. Determine the base: the branch the user asked for (e.g. a backport target), or the remote default (`git -C <repo-root> symbolic-ref --short refs/remotes/origin/HEAD`, e.g. `origin/main`). Fetch it first, so the worktree starts from the current remote state.
2. Create the worktree workspace without stealing focus:

   ```bash
   $H worktree create --cwd <repo-root> --branch <topic-branch> --base <base-ref> --label <short-name> --no-focus
   ```

   Read `.result.root_pane.pane_id` and `.result.workspace.workspace_id` from the JSON.
3. Start the agent in that pane with a unique name (lowercase, `[a-z][a-z0-9_-]{0,31}`):

   ```bash
   $H agent start <name> --kind <agent-kind> --pane <pane-id>   # whatever your Herdr setup provides, e.g. claude, codex
   ```

   Right after `tab create` it often fails with `agent_pane_busy` while the shell initializes: retry every ~5s (6-8 tries).

## Write the brief

The child agent inherits none of this session's context or user rules. The brief is complete when it carries:

- **Goal and evidence**: the failure, links, and the root cause found so far, with file paths and line numbers.
- **The fix shape** and a prior change to copy, when one exists.
- **Verification**: the exact test or check commands to run.
- **The user's delegation rules**: every rule from their global or repo guidance that applies to subagents (skills to load, commit attribution trailer, signing, review passes before opening a PR, labels or backports).
- **Boundaries**: stage only the files it changed, no force-push, no hook bypass, no merge. Delegating a task is not authorization to publish: the child must get explicit user confirmation before pushing anything or opening a PR, and again before editing the PR after creating it.
- **The report**: what to reply with when done (PR URL, diff summary, test results).

Send it and wait for a settled state:

```bash
$H agent prompt <name> "<brief>" --wait --timeout 900000
```

## Handle the result

- `blocked`: read the pane (`$H agent read <name> --source recent-unwrapped --lines 60`). A permission or approval dialog belongs to the user: report what it asks for and leave it for them to answer in the pane.
- `idle` or `done`: read the pane and relay the agent's report, including anything it flagged as skipped or failing.
- A timeout does not prove the prompt was lost: read the pane before sending anything again.

## Clean up

Remove the workspace once the work is pushed; waiting for the PR to merge is not required. First confirm the worktree is clean and in sync with its remote branch (`git -C <worktree-path> status -sb`), then:

```bash
$H worktree remove --workspace <workspace-id>
```

This closes the workspace and its agent. The local branch remains; delete it after the PR merges.
