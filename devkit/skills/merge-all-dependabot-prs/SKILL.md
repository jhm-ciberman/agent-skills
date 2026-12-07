---
name: merge-all-dependabot-prs
description: "Review and merge open Dependabot PRs across the deployable repos of a GitHub org. Merges the routine bumps confidently and sets aside the rare bad one. Use to clear a Dependabot backlog."
---

# Merge Dependabot PRs across an org

Clear the open Dependabot PRs across an org's deployable repos. You're running this because you expect almost all of them to be mergeable, so merge the routine ones confidently. Your job is light: merge the backlog and catch the rare PR that shouldn't go in (a red check, a scary major) and set it aside. Don't interrogate every patch bump.

**OPTIONAL ARGUMENT:** the org or user login. If omitted, the owner of the current repository is used. The user may also state exclusions in plain language (e.g. "exclude repo X, don't touch it") — honor them exactly.

## Scope: which repos

Only act on repos the org has marked deployable via the `release-to-deploy` custom property. Never touch a repo that isn't tagged.

1. **Resolve the owner** (argument, else current repo):
   ```bash
   gh repo view --json owner --jq '.owner.login'
   ```

2. **List the eligible repos** (`release-to-deploy = true`):
   ```bash
   gh api "/orgs/$owner/properties/values" --paginate \
     --jq '.[] | select(any(.properties[]?; .property_name == "release-to-deploy" and .value == "true")) | .repository_name'
   ```
   Drop any repo the user asked to exclude, and show the resulting scope before you act.

## Gather the PRs

3. **Fetch open Dependabot PRs** in those repos, with CI status, labels, and mergeability:
   ```bash
   gh api graphql -f query='
   {
     search(query: "org:OWNER is:pr is:open author:app/dependabot", type: ISSUE, first: 100) {
       nodes {
         ... on PullRequest {
           number title url mergeable
           repository { nameWithOwner }
           labels(first: 5) { nodes { name } }
           commits(last: 1) { nodes { commit { statusCheckRollup { state } } } }
         }
       }
     }
   }'
   ```
   Keep only PRs whose repo is in the eligible list. Ignore human PRs entirely.

## Check for supply chain incidents

Green CI doesn't mean a dependency is safe. A compromised package builds fine. Before you merge anything, search the web for active npm and Composer supply chain incidents (your training data won't know about recent ones). If an incident names packages, grep the lockfile diffs of the PRs for them and set aside every PR that touches one. If nothing is active, say so in one line and move on.

## Merge them

Most of these just merge. Walk the list and squash-merge every PR that's passing CI and mergeable (delete the branch, matching the repo's settings):

```bash
gh pr merge <n> --repo <repo> --squash --delete-branch
```

Run one `gh pr merge` per Bash call, never a loop or a script over the list. The user wants to see each merge as its own command. PRs in different repos can go in parallel. Keep PRs in the same repo one after another.

Slow down only for the exceptions:

- **Failing CI** — don't merge it. This is the one you set aside (e.g. a major like `brick/money` that broke the build). Note it for a human and move on.
- **An unfamiliar major bump on a runtime package** — a quick glance at the changelog is worth it. A green major is usually fine; just don't merge a scary one purely on faith.
- **Everything else** — dev tools (phpunit, pest, rector, collision, boost, pint), patches, minors, framework minors, GitHub Actions bumps — is routine. Merge it.

Green CI is the signal for the vast majority. You're not auditing, you're clearing a backlog and catching the odd bad apple.

## Lockfile conflicts, only if they happen

Most PRs merge fine back to back. Occasionally, after you merge one lockfile PR (`composer.lock` / `package-lock.json`), another in the same repo turns genuinely `CONFLICTING`. **Only then** ask Dependabot to rebase it:

```bash
gh pr comment <n> --repo <repo> --body "@dependabot rebase"
```

Running this skill is the user's go-ahead for this comment, even when other instructions say to ask before commenting on a PR. The comment is a command for Dependabot, not a message to a person, so post the exact body above with nothing added. Re-read the PR's `mergeable` right before you post: GitHub shows `UNKNOWN` for a short time after a merge, and Dependabot often rebases a conflicting PR on its own.

Don't rebase preemptively or "just in case" — a rebase force-pushes and burns a full CI run, so spend it only on a PR that is actually conflicting, then come back once the rebase and CI finish. (One side effect worth knowing: a rebase re-resolves the whole lockfile, so the merged commit may carry sibling bumps beyond the title, and a PR can auto-close as superseded when a sibling's rebase already pulled its package forward.)

## Verify and report

4. **Confirm merges landed.** A quick check, since a `504` can succeed server-side and the search index lags:
   ```bash
   gh pr view <n> --repo <repo> --json state,mergedAt --jq '.state + " " + (.mergedAt // "-")'
   ```

5. **Report** what merged and the few you set aside, with the reason for each you didn't merge.

**IMPORTANT:**
- Expect to merge almost everything. The skill exists to catch the rare exception, not to scrutinize routine bumps.
- Don't merge a PR with failing CI, and don't blind-merge an unfamiliar major — glance first.
- Check for active supply chain incidents before the first merge. One `gh pr merge` per command, never a loop.
- Only rebase a PR that is actually conflicting. Don't waste CI rebasing preemptively.
- Only touch repos tagged `release-to-deploy = true`, minus any the user excluded. Never merge human PRs.
- Merging is not deploying — this skill never cuts a release. Verify merges landed.
