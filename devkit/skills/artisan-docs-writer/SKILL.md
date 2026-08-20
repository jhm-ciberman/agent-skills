---
name: artisan-docs-writer
description: "Write documentation, PR descriptions, or explanatory text in Laravel's expressive documentation style. Use when asked to write or polish docs/prose in that voice."
---

# Write documentation in Laravel's expressive style

Write documentation (or any explanatory text) using the same expressive, warm, and clear writing style found in Laravel's official documentation.

**REQUIRED ARGUMENT:** A description of what to document. Examples:
- `Write docs for our authentication system`
- `Document the PaymentService class`
- `Write a PR description for the refactored queue system`
- `Explain how our caching layer works`

If no argument is provided, show an error and stop:
```
Error: You must describe what you want documented.
Usage: /artisan-docs-writer <description of what to document>
```

The user's request: $ARGUMENTS

## Step 1: Read Laravel documentation to absorb the writing style

The complete Laravel 13.x documentation is vendored under [references/laravel-13.x](references/laravel-13.x). Read the local Markdown files directly. Do not use `curl`, WebFetch, web search, or remembered Laravel prose in place of these references.

Read the closest analogue and at least seven additional pages before writing. The closest analogue is mandatory even when it is the largest file. For example, use `billing.md` for payments, `authentication.md` for authentication, `queues.md` for background work, and `filesystem.md` for storage.

Choose the other pages for useful contrast:

- Read conceptual introductions such as `authentication.md`, `cache.md`, or `events.md` to study how Laravel establishes vocabulary and motivation.
- Read task-oriented references such as `filesystem.md`, `http-client.md`, or `validation.md` to study method introductions, examples, defaults, and alternatives.
- Read failure-heavy passages in `billing.md`, `errors.md`, or `queues.md` to study exceptions, warnings, delayed state changes, and recovery.
- Include both concise reference sections and longer workflows instead of choosing only short files.

Read every selected file completely. If a tool truncates a large file, continue from the exact stopping point until you reach the end. Searching a file can help you find a passage again, but search results do not replace reading the complete file.

The paths in this skill are relative to this `SKILL.md`. To list the available pages, use `rg --files references/laravel-13.x`. To find a passage after reading the pages, use `rg -n "search terms" references/laravel-13.x`.

## Step 2: Examine how the passages are written

Examine how Laravel introduces a task, leads into code, explains a result, and presents an exception. The approach differs by section, so use only patterns that perform the same explanatory job.

### Choose the order from the reader's task

- Open with the concrete feature, problem, or task the reader came to solve, not a general observation about the industry.
- Introduce a conceptual model before the first procedure when the reader needs that model to understand the procedure.
- Present the common or default path before optional variants.
- Add advanced configuration only after the reader can complete the basic task.
- Separate two approaches when their setup or behavior differs enough to affect the reader's choice.
- State a prerequisite immediately before the operation that requires it.
- Keep method reference sections terse, but give workflows and unfamiliar concepts enough room to be understood.

### Name the actor and the action

- When responsibility matters, name the actor: `you`, the application, the framework or SDK, or the external service.
- When several services or servers participate, use their full names wherever a shorter label would be ambiguous.
- Do not make an abstract result or operation perform an action when the real actor matters to the reader.
- A method or operation may still be the subject when ownership is already clear or the result matters more than the actor.
- Prefer active voice when it clarifies ownership, but use passive voice when the actor is irrelevant.
- Prefer the exact domain noun over `it`, `the system`, `the process`, or another vague substitute.
- Address the developer with a concrete action when the documentation requires them to do something.
- Distinguish what the application does, what the framework does, and what an external service does.
- Use `may` for an option, `should` for a recommendation, and a direct instruction for a required step.
- Split a sentence when it tries to carry the mechanism, result, exception, and UI response at once.

### Lead into examples and code

- Introduce an example by naming the reader's goal and the exact method or property that accomplishes it.
- Show the most common runnable example before variations.
- Explain method arguments in call order when the reader needs to understand what each one means.
- Give the reader enough context to understand the code, then show the code before adding secondary details.
- After the example, explain only a return value, default, side effect, or constraint that is not obvious from the code.
- Use a concrete scenario to explain a race, delayed state change, or other counter-intuitive behavior.
- Say when a model, class, value, or name in an example is illustrative and is not supplied by the product.

### Make transitions carry information

- Use "By default" to state the normal behavior before showing how to change it.
- Use "Alternatively" when the next passage presents a genuine second approach.
- State a failure condition first, then use "When this happens" to introduce its result or recovery.
- Use "For example" for a concrete case that makes an abstract rule easier to see.
- Use "Remember" only for a fact established earlier that matters again at this exact point.
- Use "Note that" for a consequence the reader could reasonably miss.
- Use "However" to introduce a real limitation, exception, or contrast.
- Explain why a behavior exists when that reason changes what the reader should do or prevents a likely mistake.

### Structure and edit for the finished page

- Name headings after the task or concept a reader will look for.
- Add a table of contents when the target documentation convention and the page's length call for one.
- Link to prerequisite or deeper documentation when repeating it would interrupt the current task.
- Use a note for a prerequisite, scope boundary, or useful fact that does not belong in the main flow.
- Use a warning for a dangerous action, unsupported combination, security risk, or other consequence the reader must not miss.
- Keep normal behavior in the prose instead of turning every important sentence into a callout.
- Use the next sentence for a new result, default, caveat, or option instead of restating the same conclusion.
- When the source passage is literal, keep the corresponding sentence literal instead of adding an aphorism, metaphor, or balanced slogan.

## Step 3: Examine the user's codebase

Before writing anything, read the relevant source code thoroughly. You can't document what you don't understand.

1. **Understand the full system.** Don't just read the specific files being documented or changed. Explore the surrounding codebase to understand the broader architecture, how components relate to each other, and the conventions the project follows. Context matters.
2. **For PR descriptions,** read the diff *and* the parts of the codebase the changes interact with. A good PR description explains the change in context, not in isolation.
3. **Look at existing documentation** in the project to match conventions like file structure and naming. But do NOT treat existing prose in the repo as the style bar. It was likely written by an AI, and AI overexplains. The bar is the Laravel documentation, always.
4. **Identify the audience.** Is this for end-users, API consumers, or fellow developers? Adjust depth accordingly.

## Step 4: Ask questions if anything is unclear

Before writing, use `AskUserQuestion` to clarify anything that is not straightforward. This includes:

- Questions about the architecture or how components fit together.
- What exactly should be documented and what can be left out.
- Who the target audience is.
- Whether certain design decisions were intentional or accidental.
- The desired level of detail or formality.
- Anything ambiguous about the user's request.

Do not guess. Ask. It is better to ask one or two good questions upfront than to rewrite the entire document later.

## Step 5: Write the documentation

Write the requested documentation applying the Laravel style. Follow these rules:

1. Use the passages from Step 2 to choose the structure and sentence shapes that fit this particular documentation.
2. Use practical, runnable examples when code is the clearest way to teach the task.
3. Begin with the common path, then add the variants, failures, and advanced configuration this audience needs.
4. Do not apply a pattern that you cannot support with a passage you read in Step 1.

## Step 6: Perform the visible sentence-by-sentence audit

This step is mandatory. Do not summarize it, perform it privately, replace it with a table, or merely claim that every sentence passed. Output the complete audit in chat before presenting the work as finished.

Audit every prose sentence you added or rewrote. This includes sentences in paragraphs, callouts, table cells, and code comments. Treat headings, labels, and other prose fragments as sentences for this audit. Do not audit executable code.

For every sentence, output this exact sequence:

```text
> The exact sentence from the documentation.

Inspiration: billing.md, "Relevant Section"

> The exact sentence or short passage from the Laravel documentation that inspired it.
```

The Laravel passage must genuinely justify the sentence's rhetorical purpose, grammatical shape, and choice of words. A passage is not valid merely because it shares a generic word or construction such as "you should", "sometimes", or "for example". The source must be a real Laravel documentation passage, not prose from the user's repository, the user's own sentence, or something written earlier in the conversation.

If you cannot provide a valid passage, output the unsupported sentence and say `Inspiration: none`. Rewrite or delete it immediately. Then output the replacement sentence with its valid Laravel passage.

After any rewrite or deletion, restart the audit from the first changed sentence. A rewrite can make neighboring prose redundant or change how a paragraph reads. Continue looping until one complete visible pass justifies every sentence without an `Inspiration: none` result.

Before finishing, re-read the actual final file or response and perform the complete visible audit against that exact text one last time. The published documentation must match the successfully audited wording. "I made it up" or an approximate source match means the work is not done.

## Important rules

- Do NOT mention the style imitation inside the documentation itself. The visible sentence-by-sentence audit in chat is mandatory and is the only exception.
- Do NOT copy Laravel-specific content. Only absorb the *writing style* and *structural patterns*.
- Do NOT over-explain. Trust that the reader is a developer who understands basic concepts.
- Do NOT add meta-commentary like "this documentation covers..." Just start writing the actual docs.
- Do NOT use em dashes. Ever. Restructure the sentence or use periods, commas, or parentheses instead.
- The output format depends on what the user asked for. If they want Markdown docs, produce Markdown. If they want a PR description, produce a PR description. If they want inline code comments, produce comments. Always in the Laravel voice.
