---
name: release-all
description: "Cut calver GitHub releases across the deployable repos of an org that have unreleased commits, one at a time. Use to ship a batch of pending releases. Each release triggers a deploy."
---

# Release the deployable repos of an org

Cut releases across an org's deployable repos that have unreleased commits. This is the bulk sibling of `create-github-release`. Releases here are routine — almost always version bumps or small fixes — so cut them confidently. Each one does trigger a deploy, so you show the list and space them out, but you're not auditing every commit.

**OPTIONAL ARGUMENT:** the org or user login. If omitted, the owner of the current repository is used. The user may state exclusions in plain language (e.g. "exclude repo X, don't release it") — honor them exactly. This matters here: a repo can be `release-to-deploy` yet still be one the user releases by hand (e.g. it goes to staging first).

## Scope: which repos

1. **Resolve the owner** (argument, else current repo):
   ```bash
   gh repo view --json owner --jq '.owner.login'
   ```

2. **List the eligible repos** (`release-to-deploy = true`):
   ```bash
   gh api "/orgs/$owner/properties/values" --paginate \
     --jq '.[] | select(any(.properties[]?; .property_name == "release-to-deploy" and .value == "true")) | .repository_name'
   ```
   Drop any repo the user asked to exclude, and show what you excluded.

## Per repo: is there anything to release

For each eligible repo:

3. **Default branch, latest tag, pending commits:**
   ```bash
   default=$(gh repo view $owner/$repo --json defaultBranchRef --jq '.defaultBranchRef.name')
   prev=$(gh release view --repo $owner/$repo --json tagName --jq '.tagName')
   gh api repos/$owner/$repo/compare/$prev...$default --jq '.ahead_by'
   ```
   If `0` commits are pending, skip the repo.

4. **Glance at what's shipping:**
   ```bash
   gh api repos/$owner/$repo/compare/$prev...$default --jq '.commits[] | "[\(.author.login)] " + (.commit.message | split("\n")[0])'
   ```
   It's almost always Dependabot bumps or a one-liner — fine to ship, move on. Only pause if something jumps out: a human commit you can't place, a migration, a major you'd want eyes on.

5. **Compute the next calver tag** (`vYYYY.MM.DDx`; today's date, `x` from `a`, incrementing if a tag for today exists) and generate notes for the preview:
   ```bash
   gh api repos/$owner/$repo/releases/generate-notes \
     -f tag_name="$new_tag" -f target_commitish="$default" -f previous_tag_name="$prev" --jq '.body'
   ```

## Confirm, then release one at a time

6. **Show the target list** before cutting: each repo, `prev -> new_tag`, and commit count. This is the checkpoint that catches a repo that shouldn't ship.

7. **Get a go before releasing**, unless the user explicitly waived approval in this invocation.

8. **Release one repo at a time, spaced ~15s** (each release is a deploy; a burst hammers the infrastructure):
   ```bash
   gh release create $new_tag --repo $owner/$repo --title "$new_tag" \
     --notes-file <notes> --target $default
   ```
   If `$new_tag` already exists on a repo, skip it rather than error.

## Verify and report

9. **Confirm each release published** (a `504` can succeed server-side; the index lags):
   ```bash
   gh release view $new_tag --repo $owner/$repo --json tagName,isDraft,publishedAt
   ```

10. **Report** each release with its link, and what you skipped (no pending commits, or excluded).

**IMPORTANT:**
- Releases are routine — cut them confidently. You're not auditing every commit.
- Each release deploys: show the list, get a go (unless waived), space them ~15s, verify each published.
- Only repos tagged `release-to-deploy = true`, minus any the user excluded. A tagged repo can still be one the user releases by hand — honor the exclusion.
