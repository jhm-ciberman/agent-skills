# Code comments and docblocks

For docblocks, use the language skill when there is one: `csharp-docblock-writing` for C# and `php-docblock-writing` for PHP. Their rules also work for other languages. This file covers what they share with the rest of this skill.

## Docblocks

A docblock tells a caller what they can rely on, not how the code works inside. Most need one or two sentences. You tend to write more: which collaborators the method calls, every case it handles, and a sentence that repeats what the method name already says.

## Comments

Most code needs no comment. Write one when a reader would otherwise misread the code or "fix" something on purpose. A comment says why. The code already says what.

A comment has to make sense to a stranger who never saw your conversation, so leave out "now also handles", "added for the refactor" and "as discussed". Leave the author's own comments alone.

The habits from SKILL.md show up in comments a lot: the packed "X, so Y" sentence, verbs that make code act like a person, and the comment that explains something the next line makes obvious. Comments stay in the code for years and many people read them, so it is worth reading each one again before you keep it.
