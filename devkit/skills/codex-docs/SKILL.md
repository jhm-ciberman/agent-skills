---
name: codex-docs
description: "Strip the comments and docblocks that the current uncommitted diff introduced, then have Codex write them from scratch (renames allowed). Use after coding a feature, before review, to get direct and understandable docs instead of verbose AI prose."
---

# Codex docs pass

Claude models tend to write docs that overexplain and use too much jargon. Codex
is better at naming things and writing direct docs. This skill hands the
documentation of freshly written code to Codex.

Requires the [Codex CLI](https://developers.openai.com/codex/cli) on the `PATH`.

## Steps

1. **Find the target diff.** The uncommitted changes: `git diff` plus any
   untracked source files. If there are no uncommitted changes, stop and tell
   the user there is nothing to document.

2. **Strip the new docs.** Remove every comment and docblock that the diff
   itself introduced, in all changed and untracked files. Pre-existing comments
   and docs in those files stay exactly as they are, even if a changed line sits
   right next to them. Edit the files directly, never through a shell script, so
   the user can watch the changes. After stripping, the diff should contain bare
   code only.

3. **Verify it still builds.** Run the project's usual build command. Fix
   nothing else.

4. **Run Codex.** Use this command, with a 10 minute timeout (it is slow):

   ```
   codex exec -s workspace-write "This repo has uncommitted changes: run git diff to see them, plus these new untracked files: <list them, or omit this part if none>. The changed code has no docblocks or comments yet. Write the docblocks and, if applicable, comments for the changed code. You are also allowed to rename variables or methods within the diff."
   ```

   Do NOT add further directions, style hints, or examples to the prompt. Codex
   has its own taste and its own `AGENTS.md` guidelines. That is the whole point.

5. **Review what Codex did.** Read its final summary and `git diff` the result.
   Then:
   - Run the project's build and format commands to confirm everything still
     compiles.
   - Report a short summary: what it documented, what comments it added, what it
     renamed.
   - Flag (do not fix) anything that conflicts with the repo's known rules, for
     example docblocks on test methods, or exception tags that sibling methods
     do not have. The user decides what to keep.

## Notes

- Renames by Codex are welcome. If Codex renamed something, check the new names
  compile everywhere and mention them in the summary.
- Never commit. The result stays uncommitted for the user to review.
- If `codex` is missing or the flag syntax changed, run `codex exec --help` and
  adapt; last known good form is `codex exec -s workspace-write "<prompt>"`.
