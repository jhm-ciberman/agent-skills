# agent-skills

A small collection of personal [Claude Code](https://claude.com/claude-code) skills I use
day to day, mostly opinionated documentation helpers. Take what's useful.

## Install (Claude Code)

```
/plugin marketplace add jhm-ciberman/agent-skills
/plugin install devkit@ciberman
```

The skills then live under the `devkit:` prefix, e.g. run `/devkit:php-docblock-writing`
after writing some PHP (or just let Claude reach for it from its description).

## What's inside

Everything is a skill (a `SKILL.md` folder), so it works in Claude and Codex alike.

- **`csharp-docblock-writing`** - aggressively review and fix the quality of C# XMLDoc and `//` comments on changed code. Other languages in scope get the same pass.
- **`php-docblock-writing`** - the same, for PHP / Laravel docblocks.
- **`taylor-would-be-proud-about-your-docs`** - audit the PHP docs in your worktree against the style Laravel itself uses, by reading the framework source instead of guessing at it.
- **`artisan-docs-writer`** - write docs in Laravel's expressive style.
- **`write-like-a-human`** - write and review chat replies, PRs, docs, UI text and store pages so they read like a person wrote them.
- **`codex-docs`** - strip the docs your diff just added and let the Codex CLI rewrite them.
- **`codex-pr`** - let the Codex CLI write the pull request title and body, then open it.
- **`org-prs`** - list all open PRs across a GitHub org or account, with CI status.
- **`pending-releases`** - find repos with unreleased commits and show their pending changelogs.
- **`create-github-release`** - cut a release with an auto-generated calver tag and notes, behind a confirmation step.
- **`merge-all-dependabot-prs`** - review and merge Dependabot PRs across an org's deployable repos, catching the rare bad one.
- **`release-all`** - cut calver releases across an org's deployable repos that have pending commits.

## Using the skills in Codex

The skills are plain `SKILL.md` folders, so they work in Codex too. Point Codex's skills
directory at them:

```bash
ln -s "$(pwd)/devkit/skills" ~/.agents/skills
```

(Or copy the folders in.)

## License

MIT.
