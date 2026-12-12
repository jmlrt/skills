---
name: review-claude-config
description: Audit and optimize agent config files (a single CLAUDE.md or AGENTS.md, or the whole ecosystem of global and per-repo CLAUDE.md, AGENTS.md, CLAUDE.local.md, memory, commands and skills) for redundancy, inconsistency, outdated facts and misplaced content. Use when asked to review CLAUDE.md, audit claude config, clean up claude files, or check what should be global vs local.
allowed-tools: Read, Glob, Bash(find:*), Bash(grep:*), Edit, Write
---

# Review Claude Config

Audits agent config files and produces a findings report. Changes require explicit confirmation before applying. The rubric for what belongs where and what to retain or reject is owned by the **session-learnings** skill: apply it, don't restate it.

Two modes:

- **Single file** (user names one `CLAUDE.md` / `AGENTS.md`): run Phase 2 on that file only, then Report and Apply.
- **Ecosystem audit** (default): run all phases.

## Scope

- Global: `~/.claude/CLAUDE.md`
- Per-repo: `CLAUDE.md`, `CLAUDE.local.md` and `AGENTS.md` (Claude Code loads it) under the workspace root, all depths
- Memory: `~/.claude/projects/<project>/memory/` (index + files)
- Skills: `~/.claude/skills/*/SKILL.md` and project `.claude/skills/`
- Commands: `~/.claude/commands/` and project `.claude/commands/`

## Phase 1: Discovery

In parallel:

```bash
find <workspace-root> -maxdepth 4 \( -name "CLAUDE.md" -o -name "CLAUDE.local.md" -o -name "AGENTS.md" \) 2>/dev/null | sort
find <workspace-root> -maxdepth 5 \( -path "*/.claude/commands/*" -o -path "*/.claude/skills/*" \) 2>/dev/null | sort
ls ~/.claude/skills/ ~/.claude/commands/
```

Then read the global config, the memory index, and each discovered file.

**Before calling a skill or command unused**, check transcripts (`~/.claude/projects/*/*.jsonl`): commands appear as `<command-name>/x</command-name>`, skills as `"name":"Skill","input":{"skill":"x"`. Report the counts as evidence.

Zero calls isn't proof of disuse: a skill read through a "read X first" pointer never shows as a Skill call. A skill that never loads while its kind of work happens is under-triggered: fix the trigger (a "load X first" line in the command or instruction file the work starts from, or group the commands sharing its context into one model-invocable skill) before proposing to drop it.

## Phase 2: Audit the global file

- **Redundancy**: same fact stated twice. Keep the more specific instance.
- **Inconsistency**: conflicting facts, the same concept under different names, two workflows for the same process. Resolve to the most specific, recent or referenced version; if the authoritative one is unclear, ask.
- **Outdated**: tools, workflows or systems that no longer apply; dates that have passed.
- **Bloat**: content generic enough for a skill or specific enough for a per-repo file (per the session-learnings rubric).
- **Missing**: a memory file or skill holds a rule the user would expect the global file to enforce: flag for promotion.

## Phase 3: Audit per-repo files

- **Should be global**: a rule that applies to every repo.
- **Duplicates global**: already covered by the global file; flag for removal.
- **Outdated**: references to tools, branches or processes that no longer exist.
- **Cross-repo inconsistency**: conflicting guidance for the same concept. Flag, never resolve silently.

## Phase 4: Memory, skills and commands cross-check

- **Memory to global**: a memory records a standing rule, not ephemeral state (would it apply in every future session?). Flag for promotion.
- **Skills to global**: a skill holds a global policy (e.g. "confirm before posting to GitHub"). Conversely, a global entry that a skill already covers fully is redundant: replace it with a pointer.
- **Commands**: duplicates of a skill, or unused per the transcript check.

## Phase 5: Report

Present findings as bullets before any changes, numbered within each group, no tables:

- Global CLAUDE.md
  - 1. Redundancy, Git section: GPG signing stated twice. Fix: remove the second.
- Per-repo files
  - 1. `repo/CLAUDE.md`, should be global: commit format rule. Fix: move to global.
- Memory, skills, commands
  - 1. `memory/feedback_x.md`: preference not reflected globally. Fix: add the rule.

A group with no findings says "No findings."

## Phase 6: Apply (with confirmation)

Ask: "Apply all? Or specify which numbers to apply." Then:

- Apply only the confirmed items, with targeted `Edit` calls (one per finding); never rewrite a whole file unless asked.
- Promotions add the rule to the target file; delete the source only if truly redundant.
- Re-read each edited section to confirm the change landed.
- **Verify preservation**: diff the file before/after and check every removed actionable rule (commands, flags, paths, constraints, checklists) still exists elsewhere, moved to a referenced location, or was an approved removal. Report anything else as lost and restore it.

## Constraints

- Never silently resolve cross-repo inconsistencies: present both versions and ask which wins.
- Don't promote repo-specific content to global just because it appears in several repos; check it is genuinely universal.
