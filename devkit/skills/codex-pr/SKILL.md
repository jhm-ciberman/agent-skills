---
name: codex-pr
description: "Create a pull request out of whatever is in the repo right now, with the title and body written by the Codex CLI."
---

# Codex PR

Turn whatever is in the repo right now into a PR. Don't ask anything, don't show
the body for review, don't merge.

1. On the default branch? Create a branch. `short-descriptive-name`, no
   `feature/` or `fix/` prefix.

2. Anything uncommitted or untracked? `git add -A` and commit it. One short
   line, no body.

3. `git push -u origin HEAD`

4. Run Codex with a 10 minute timeout (it is slow). `<out>` is an absolute path
   to `codex-pr.local.md` in a temp folder outside the repo:

   ```
   codex exec -s workspace-write "Write the pull request title and body for this branch. Run git log and git diff <base>...HEAD to see what changed. Change no file except the one below. Write the result to <out>: first line the title, then a blank line, then the body in markdown."
   ```

   Add nothing to that prompt. Codex has its own taste and its own `AGENTS.md`.

5. `gh pr create --title "<first line>" --body-file <rest of the file>`

## Output

One line.

```
PR url
```

