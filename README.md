# Agent skills

Opinionated, public workflows for Vibe, Claude Code, Codex, and Cursor. They cover repeatable tool use and review processes; project, company, account, and machine-specific rules belong in local guidance.

## Compatibility

Every skill uses the portable `name` and `description` metadata required by Codex. Some skills also include Claude Code `allowed-tools` metadata; other agents can ignore it.

- **Vibe**: place selected skill folders under `~/.vibe/skills/`, or a repository's `.vibe/skills/`.
- **Codex**: install or symlink selected skill folders under `~/.agents/skills/`, or a repository's `.agents/skills/`.
- **Claude Code**: install with your preferred skill manager, or place selected folders under its skills directory.
- **Cursor**: supports `SKILL.md` Agent Skills in its editor and CLI. Use its skill installation flow for placement; vendor-specific metadata can be ignored.

Keep only the skills you use installed. Their descriptions are always loaded for discovery, so a smaller, focused set produces better matching.

## Skills

Skill folders live under `skills/` in this repository.

| Skill | Purpose | Optional dependency |
| --- | --- | --- |
| `englog` | Read or update an [Englog](http://github.com/jmlrt/englog) daily time log. | `englog` |
| `git` | Worktree, commit, rebase, and push conventions. | `git` |
| `git-repos-cleanup` | Remove stale worktrees and local branches whose work is already on GitHub, across many clones. | `git`, `gh` |
| `github` | `gh` CLI reads, writes, reviews, workflows, and troubleshooting. | `gh` |
| `golang-development` | Apply concise Go implementation and review defaults. | — |
| `herdr-delegate` | Delegate a task to an agent in its own Herdr worktree workspace, then clean up. | `herdr` |
| `pull-request` | Author a focused pull request and address review feedback. | `git`, `gh` |
| `python-development` | Apply concise Python implementation and review defaults. | — |
| `review-claude-config` | Audit and optimize Claude or `AGENTS.md` guidance and memory files. | — |
| `review-claude-settings` | Audit Claude Code permission settings. | — |
| `review-pull-request` | Independently review one or more pull requests. | `git`, `gh` |
| `session-learnings` | Persist recurring session corrections in the narrowest useful guidance. | — |
| `shell-gotchas` | Avoid portable Bash, zsh and sed pitfalls. | — |
| `triage-dependency-prs` | Classify dependency and backport PRs as close, rebase, order, stale, or ready for review. | `gh` |
| `untracked-secrets-scan` | Find untracked files that may hold secrets across local clones. | `git` |

## Principles

- Default to read-only access for external systems; require an explicit request before writes.
- Verify unstable CLI behavior against the installed version rather than treating a local workaround as universal.
- Keep public skills free of organization names, personal paths, credentials, internal URLs, and account-specific policy.
- Prefer repository-local guidance for repository conventions and private global guidance for personal workflow.

## Contributing

Read [SKILLS_STANDARD.md](SKILLS_STANDARD.md) before changing or adding a skill. Validate the frontmatter and re-read the changed workflow; do not add generic coding advice that a capable agent already knows. Agents working in this repo read the root [AGENTS.md](AGENTS.md), which enforces this standard as a checklist.
