---
name: taylor-would-be-proud-about-your-docs
description: "Invoke after writing or changing PHP docblocks or // comments, especially in a Laravel or Filament repository, to catch overexplaining, false claims, contract drift, weak precedent checks, and other AI-written documentation before review or shipping."
---

# Audit PHP documentation

Audit documentation added or changed in the current worktree. Edit only docblocks and `//` comments. Never change behavior, production code, or tests. Report a behavior or testing concern separately.

## Establish the record

1. Read the repository instructions.
2. Inspect staged, unstaged, and untracked PHP files:

   ```bash
   git status --short
   git diff HEAD -- '*.php'
   git ls-files --others --exclude-standard -- '*.php'
   ```

3. Separate new files from tracked files. Compare tracked documentation with `HEAD`. Preserve every existing guarantee when documentation is moved or nearby code is refactored. Trimming bloat is allowed. Say that plainly. Do not delete or invent a promise.
4. Read the nearest equivalent in `vendor/laravel/framework/src`. Do not imitate Laravel from memory. Match its register and restraint: complex behavior may need one contract sentence, and most classes need no class description.
5. Establish project precedent with a grep whose full command and matches can be shown. Do not use exclusions that can hide counterexamples. Exact wording from a merged sibling wins. Improving that wording is a separate N-file change.

## ⚠️ THE HARD RULE

1. N = min(40, max(10, {number of dirty files in the diff})
2. Read from `vendor/laravel/` at least N files. Failing to do so it's a failure of this task. Read them full. not just a bit.
3. Write in chat:
3.1. Docblocks: an explanation of what things do you notice, which patterns. Interesting facts about the style.
3.2. Comments: an explanation of what things do you notice, which patterns. Interesting facts about the style.
4. For each docblock: 
4.1. Analyze if it needs to exists (Follow /php-docblock-writter skill, which I asume you have already called by yourself at this point)
4.2. If it needs to exist, then, copy the same prose style you observed in point 2.
5. For each comment:
5.1. Check if it needs to exists. Pay attention at the style of comments in the laravel codebase. 
5.2. If it needs to exists, then copy the same prose style. Check that you are not overexplaining and that it adheres to the /php-docblock-writter guidelines. 

### ⚠️ N is a floor, and grep is not reading

- A one-file diff is still N = 10.
- DO NOT ignore this step, even if you think it's "not worth it".
- DO NOT just grep `vendor/laravel`. READ the files in full. Grepping only tells you the word exists, but now how it's used or the prose style.
- DO NOT avoid the step of writting in chat. By writting in chat you acknowledge the style and how to apply it to your use case. Not doing so prevents you (an AI model with weights) to weight correctly on the prose style. 
- Multiple AI agents already failed this skill and caused several human hours lost due to not respecting this N lower limit. This set of rules was meticulously made to prevent this kind of failure.

## Enforce repository rules

In case of doubt, call /php-docblock-writter again.
Do not write any documentation until /php-docblock-writter is called at least one time in your context window.
Read the CLAUDE.md/AGENTS.md file and repository rules.

