# Committing one hunk of a file that also holds someone else's edits

Use when the index is shared, `git add -p` is unavailable, and `git commit -- <path>` would take the whole file.

- Stop if `git diff --cached --quiet -- <paths>` reports staged changes in those paths (the final reset would drop them).
- Copy the index to a temp file (`GIT_INDEX_FILE`), `read-tree HEAD`, `update-index --cacheinfo` with a blob of HEAD plus only your hunk, `write-tree`, `commit-tree -p <old>` (without `-p` it makes a root commit), then `update-ref HEAD <new> <old>` and `git reset -q -- <paths>` on the real index.
- `commit-tree` runs no hooks: before it, run `pre-commit run --files <paths>` on a copy of the file holding only your hunk, and rebuild the blob if a formatter changes it, never staging the other edits.
- Pass `-c commit.gpgsign=false` where commits are unsigned.
