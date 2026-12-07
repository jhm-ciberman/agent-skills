# Pull requests, commits, issues, changelogs

The reader is a reviewer or a future maintainer. They see this text in a list, a notification or `git log`, with no chat history around it, and they will read the diff for the details. The tone is plain and a little more formal than chat.

## Commit messages

Usually one short line that says what the commit does, in the project's words. A body only when the reason is not clear from the line and the diff. This is a commit an AI wrote, and the one the user wanted:

```text
Upgrade test projects to xunit v3. Test projects become executables and ITestOutputHelper moves to the Xunit namespace. Keeps the VSTest runner so dotnet test and coverlet are unchanged.
```

```text
Upgrade test projects to xunit v3.
```

If the repo has its own convention (prefixes, issue numbers), follow it.

## PR descriptions

The description says what the diff can't: why the change exists, decisions and trade-offs, what you are not sure about, and where the reviewer should look. It doesn't walk through the diff.

The size follows the change. A big feature can have a long description, as long as it is easy to scan: one line that says what the PR does, then short sections with headings, bullets, and a table or a diagram where they help. These two were written by a person. A small change:

```text
This pull request increases the rate limit for coupon redemption from 5 to 10 per minute.

Additionally, the value is parametrized. It can now be controlled using the `COUPONS_PER_MINUTE` env variable without having to redeploy.
```

And a known problem, said the way a person says it:

```text
## Known Issues:

- Sadly, the default `zoom()` is not properly implemented in the package. I realized after I finished implementing the map after reading the package source code. I will check later if I can change the package for another one that has this correctly implemented.
```

Notice the "I", the "Sadly", and the plain admission of what isn't done yet. You tend to write the opposite: confident sections with headers like "Summary", "Changes", "Testing" and "Backward compatibility", even for a one-line change.

Things you tend to add that reviewers don't want: a testing section that says the tests pass, claims you can't back up ("fully backward compatible", "production-ready"), a list of what you did not change, links to local files the reviewer can't open, and words that assume the reader saw something earlier ("Another fix for...", "As discussed").

Before you write the first PR in a repo, read a few recent ones that people wrote and match their voice.

## Changelog entries

One line per change, about what a user of the library or app notices. The cause and the mechanism usually belong in the PR, not the changelog. Many small fixes of the same kind can be one line.

## Issues

Describe what the user does, what happens, and what should happen. Class names and line numbers change quickly. The behavior stays true longer.

## Review and PR comments

Other people read these under the user's name. Keep them to what changed, why, and anything the reader must act on. A commit link and a sentence or two is often the whole comment.
