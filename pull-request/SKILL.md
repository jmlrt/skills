---
name: pull-request
description: "Create and update pull requests as an author. Use when you're ready to propose changes: creates PRs with file validation, tests, commit messages, and short PR descriptions. Also guides addressing reviewer feedback through iterative fixes and comment resolution."
allowed-tools: "Bash(git:*), Bash(grep:*), Bash(jq:*), Bash(make:*), Read, Edit, Write, Glob, AskUserQuestion"
argument-hint: [branch-name]
---

# Pull Request Workflow (Author)

- **Create**: "create a PR", "open a PR", "submit for review".
- **Iterate**: "address PR review", "fix PR feedback", "address review comments".

Reviewers use the **review-pull-request** skill.

## Create

1. Branch per the **git** skill: worktree, `--no-track`, from `origin/<default>`; rebase on it before pushing.
2. Ask which files to stage; stage only those. Never stage temp files, agent artifacts, build output, or secrets.
3. Run `pre-commit run` and the repo's test/lint targets before opening (skip tests for docs-only changes). Update CHANGELOG/README when the repo expects it.
4. Show the commit message, title, and body, then ask: "Ready to push and create the PR?" Proceed only on an explicit yes.
5. Push (`git push -u origin HEAD:refs/heads/<branch>`) and create a **draft** PR (`gh pr create --draft --body-file <file>`). Drafts are the default and PRs are opened only when the user asks. Keep temp message files out of the repo.

**Cross-fork PRs**: `gh pr create --head fork:branch --repo upstream` fails with "not all refs are readable" when upstream doesn't know the fork. Push to the fork, then `gh pr create --repo upstream --head <user>:<branch>`.

### Title

Short, scoped, action-oriented: `Scope: what the PR does` (e.g. `CLI: add retry flag for transient errors`). Not a raw Conventional Commit line; no ticket prefix unless the repo requires it.

### Body

- Use the repo's PR template (`.github/pull_request_template.md` or `.github/PULL_REQUEST_TEMPLATE/`) if present; fill each section, keep its links at the bottom, don't edit the template. Otherwise mirror a recent merged PR (`gh pr view <N>`).
- Keep it short, about 250 words: problem, cause, what changed, test caveats, one follow-up line. No version tables, no restating the diff.
- Outcome, not implementation: what the change enables or replaces. Reviewers can read the diff. Leave investigation side-findings for chat or the tracking issue.
- Add a before/after impact line when the change is measurable.
- Link the tracking issue (`owner/repo#N` cross-repo). If none is obvious, ask before writing N/A.
- Checkboxes reflect actual state and cover only what can be verified before merge. Post-merge steps go in a plain-bullet "Follow-up" section.

## Iterate

1. Find the PR for the current branch (`gh pr view --json number`).
2. Fetch all review threads, including inline comments and resolution state (`gh pr view` omits them): see the **github** skill.
3. Triage each as must-fix, enhancement, or NIT and get user approval on what to fix.
4. Apply fixes. For each pattern flagged, search the codebase for the same pattern and fix all occurrences. Treat changes to agent instructions, settings, or permission files as sensitive.
5. Stage only the intended files, run pre-commit and tests, commit, and push (force push only after a rebase, with `--force-with-lease`). Before pushing to an approved PR, check whether the push drops the approval: `gh api repos/<o>/<r>/rules/branches/<base> --jq '.[] | select(.type=="pull_request") | .parameters | "dismiss_stale=\(.dismiss_stale_reviews_on_push) last_push=\(.require_last_push_approval)"'`. Both false: the approval stays, unless classic branch protection says otherwise: also check `gh api repos/<o>/<r>/branches/<base>/protection/required_pull_request_reviews --jq '"dismiss_stale=\(.dismiss_stale_reviews) last_push=\(.require_last_push_approval)"'` (404 means no classic protection, or no admin access to read it: then treat the approval as at risk).
6. Resolve addressed threads (github skill) and reply where a comment was declined or needs explanation. Summarize what was fixed, skipped, and why.
7. After pushing new changes to an existing PR, check whether its title and body still describe the whole diff and propose an update in the same turn.

## Mark ready for review

Before undrafting or requesting review:

- Run the tests relevant to the changed files. Check repo agent instructions (`AGENTS.md`, `CLAUDE.md`) for a `## PR Review` section listing repo-specific checks. For scripts, exercise the happy path, the rejection path, and empty/missing inputs.
- Post the evidence as a PR comment (scenario and result per test, as bullets or a table).
- State explicitly what couldn't be run locally (live infra, secrets, full pipeline) so reviewers know the coverage gap.
- Then undraft (`gh pr ready`) and request review, after user confirmation.
