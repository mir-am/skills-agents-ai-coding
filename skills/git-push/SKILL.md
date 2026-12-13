---
name: git-push
description: Push feature branch commits, refresh PR verification results and Net Cost figures, and summarize significant changes
license: MIT
metadata:
  audience: developers
  workflow: git
  category: git-workflow
---

## What I do

- Push new local commits on a feature branch to the remote
- Detect if an open PR exists for the current branch
- Update the PR's "Changes" section only when the push adds significant new functionality
- Update the existing PR-linked `CHANGELOG.md` entry only when the PR's high-level scope materially changes, using the PR URL in the changelog bullet, then commit that changelog change to the same branch before pushing
- Rerun affected checks and refresh existing Verification and Net Cost sections, including for fixes and review edits
- Preserve the existing PR Summary while appending new change entries

## When to use me

Use this skill when the user asks to push commits and/or update the PR with the latest changes.

## Prerequisites

- Must be on a feature branch (not master/main)
- Branch must have unpushed commits ahead of remote
- GitHub CLI (`gh`) must be installed and authenticated
- If `gh` not installed → error: "GitHub CLI not found. Install: https://cli.github.com/"

## Validation Workflow

1. Check current branch: `git branch --show-current`
2. If on `master` or `main` → error: "Error: Cannot push directly to master/main. Switch to a feature branch."
3. If the branch already exists on the remote, check for unpushed commits:
   ```bash
   git log origin/<branch>..HEAD --oneline
   ```
4. If no unpushed commits → inform user: "Nothing to push — branch is up-to-date with remote."

## Push Workflow

1. Check if branch exists on remote:
   ```bash
   git ls-remote --heads origin <branch-name>
   ```
2. If the branch already exists on remote, treat the next push as the final push for this batch of local commits
3. If the branch does not exist on remote yet, push it first:
   ```bash
   git push -u origin <branch-name>
   ```
4. Detect the open PR, analyze the outgoing commits and prepare any changelog sync before the final push. For a new remote branch do this after the initial push.
5. If the branch was just published and a later changelog sync creates a dedicated `CHANGELOG.md` commit, push a second time so that new changelog commit reaches the same branch
6. If the branch already existed on remote, finish with the normal push:
   ```bash
   git push
   ```
7. After the last successful push, reassess verification and update the open PR once using the final pushed diff. If the push failed, leave the PR body alone.

## PR Update Workflow

Decide whether the prose needs an update separately from refreshing verification results and line counts. Keep the existing Summary and Changes for fixes to earlier work in the same branch.

### Detect Open PR

```bash
pr_json="$(gh pr view --json state,number,url,body 2>&1)"
status=$?
```

- If `status` is `0`, proceed only for an `OPEN` PR and retain its URL as `pr_url`
- If `pr_json` clearly indicates no open PR for this branch → skip PR update and just report the push
- If `status` is non-zero for any other reason → surface the `gh` error instead of treating it like no PR exists
- For a `gh-pr-release` body identified by its `<!-- gh-pr-release:start -->` or `<!-- gh-pr-release:end -->` marker, skip generic Changes bullets and changelog sync. Preserve the release summary and checklist. Recheck affected work and refresh the release links and costs below after the final push.

### Analyze New Commits

1. If the branch already exists on remote, get the commits that are about to be pushed using the existing remote range:
   ```bash
   git log origin/<branch>..HEAD --oneline
   ```
   Note: Capture this **before** the final push to know which commits are new.
2. If the branch was not yet on remote, use the local commit batch that existed before the initial `git push -u` as the basis for PR update analysis instead of relying on `origin/<branch>`.
3. Get the diffs for those commits to understand what changed:
   ```bash
   git diff <pre-push-sha>..HEAD --stat
   ```

### Decide Whether to Update the PR

Look at the new commits and decide: **do they add something new to the branch, or do they fix/correct earlier work in the same branch?**

**Update the PR Changes section** when the new commits:
- Add a new feature, capability, or behavior
- Add new files, components, or modules
- Introduce a new integration or API
- Make a meaningful enhancement that changes what the PR delivers

**Skip the PR Changes update** when the new commits:
- Fix a bug introduced by an earlier commit in this same branch
- Fix typos, linting errors, or test failures from earlier branch work
- Refactor or clean up code that was added in this branch
- Address code review feedback on existing branch changes

Even when skipping prose edits, check for existing Verification and Net Cost sections after pushing.

### Update CHANGELOG.md and commit it before the final push

Only reach this step if an open PR exists for the current branch and the outgoing commits materially change what the PR delivers.

1. Check whether root `CHANGELOG.md` exists and contains exactly one `## [Unreleased]` section
2. Within the `## [Unreleased]` section, find the existing changelog bullet for that PR number, whether it uses `(#<pr-number>)` or `([#<pr-number>](<pr-url>))`
3. Re-evaluate the PR's high-level purpose using the outgoing commits
4. Update that one-line bullet only if the old wording no longer reflects the PR's overall scope
5. If the best matching changelog subsection changed, move the bullet to the better subsection
6. If `CHANGELOG.md` changed, stage only that file:
   ```bash
   git add CHANGELOG.md
   ```
7. Verify the staged set contains only `CHANGELOG.md` before committing:
   ```bash
   git diff --cached --name-only
   ```
   If any staged path other than `CHANGELOG.md` appears, warn and skip the changelog commit rather than risking unrelated files in the commit.
8. Create a dedicated changelog commit before the branch push:
   ```bash
   git commit -m "docs: update changelog entry for PR #<pr-number>"
   ```

Rules:

- Do not touch `CHANGELOG.md` if there is no open PR in the current agent context or no open PR for the branch
- Do not create a new changelog bullet from `git-push`; this skill only updates an existing PR-linked bullet
- Reuse the same high-level classification rules as `gh-pr`: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`, then `Misc` if none fit well
- Only move the bullet if the newly selected subsection already exists under `## [Unreleased]`; otherwise skip changelog editing
- Keep the changelog entry in this format:
  ```markdown
  - <high-level PR summary> ([#<pr-number>](<pr-url>))
  ```
- When rewriting text, preserve the PR number and use the current PR URL in linked form
- If the push only fixes, polishes, refactors, or addresses review feedback on existing branch work, leave the changelog unchanged
- If no matching bullet for the PR number exists, skip changelog editing
- If multiple matching bullets for the PR number exist, treat the changelog as ambiguous and skip editing
- If an existing plain `(#<pr-number>)` suffix is found, rewrite it to the linked `([#<pr-number>](<pr-url>))` form during the update
- Only create the dedicated changelog commit when `CHANGELOG.md` actually changed
- Stage only `CHANGELOG.md`; never use broad staging like `git add .`
- Verify the staged set contains only `CHANGELOG.md` before `git commit`; otherwise warn and skip the changelog commit
- Keep the changelog commit dedicated to the changelog sync so it can be pushed with the same branch work cleanly
- If `CHANGELOG.md` already has unrelated local edits that make the sync unsafe or ambiguous, skip changelog editing and warn the user instead of guessing
- If the branch already exists on remote, include any changelog commit in that same final push
- If the branch was just published with `git push -u`, do a second push only when a changelog commit was created afterward

### Recheck the affected changes

For an open PR with a generated `## Verification` table, reassess checks against the full PR and the final pushed commit, including changelog updates and fixes.

1. Read the root `AGENTS.md` first and any nested `AGENTS.md` files governing the changed paths. Follow their applicable verification instructions, including any required full suite. Where guidance is absent or incomplete, use project documentation, CI workflows, scripts, build configuration and nearby tests to select checks relevant to the diff.
2. Run newly applicable checks and rerun checks affected by the push. Reuse earlier results only when you can verify they still cover unchanged inputs. A previous PR row alone is insufficient evidence.
3. Prepare one `Check | Result | Details` row per relevant check. Include the command or manual check, observed test counts when available and a reason for any non-passing result. Escape table delimiters and leave out secrets and raw logs.
4. Use ✅ Passed for confirmed success, ❌ Failed for observed failures, ⚠️ Blocked when unable to complete a check or ⏭️ Skipped for an intentional omission. Replace stale passes and remove obsolete checks. If none apply, explain why in a Skipped row.

### Update PR Description after the final push

After any changelog sync and the final push, read the latest body and commit IDs. Confirm the PR is still open and its head matches the commit just pushed. On a mismatch, skip the edit and warn the user.

```bash
gh pr view "$pr_url" --json state,body,baseRefOid,headRefOid
git rev-parse --verify HEAD
```

For significant changes to ordinary PRs, append new bullets inside `## Changes`, before issue references or the next heading. Update `## Summary` only if it no longer describes the PR accurately.

Under `## Verification`, replace only the table between a single pair of `<!-- gh-pr:verification:start -->` and `<!-- gh-pr:verification:end -->` comments. Preserve the comments, manual notes and issue links. Skip the table update if the markers are absent and warn if they are incomplete or ambiguous. Never append a second section.

Refresh Net Cost independently when the body contains `## Net Cost` with `<summary>View changes by file</summary>`, even for a fix-only push. Use the PR's `baseRefOid` and `headRefOid` as `base_oid` and `head_oid`. Fetch missing commits from their corresponding remotes first.

```bash
git diff --find-renames --numstat -z "$base_oid...$head_oid" --
git diff --find-renames --shortstat "$base_oid...$head_oid" --
```

- Rebuild the totals line and collapsed table from the whole PR, including any changelog commit. Sort by signed numeric net (additions minus deletions) descending, then full path ascending. Show zero as `0`, gains with `+` and losses and deletions with `−`. Use singular labels for one.
- Parse NUL-delimited records as bytes, splitting only the first two tabs. For an empty path, read the next two paths as one rename, show `old → new` and sort by the new path. Escape paths for Markdown tables. List binary files (`-` counts) last alphabetically, counting them as files with no line contribution. Keep the Total row last and verify against `--shortstat`.
- Replace only the generated block through its closing `</details>`. Preserve everything below it, including the existing `## Related GitHub Issue` or `## Related Jira Ticket` section. Never add a second tracker. Keep manual edits and closing references intact. If the block is ambiguous or the diff cannot be verified, skip the figures and warn the user.

For release PRs, keep the **Preparation PR only** label on that block. Independently refresh the content between the single pair of `gh-pr-release` markers on every push, including fixes. Apply only the **Release links and Net Cost** rules of `gh-pr-release`, without running its branch or publication steps.

- Read `git show "$head_oid:CHANGELOG.md"` and update the version link to the new head and exact GitHub heading anchor or line range. Keep a first release free of comparison links and release totals.
- Otherwise verify the previous release commit from the existing compare URL against the preceding version's tag. Use that same `previous_oid` and the new `head_oid` for `/compare/<previous_oid>...<head_oid>`, its abbreviated link label and Release Net Cost. Confirm ancestry and run the two diff commands above with `"$previous_oid" "$head_oid"` in place of `"$base_oid...$head_oid"`. Apply the same formatting with `View release changes by file` as the summary.
- Preserve surrounding text and the markers. If the pair, version or baseline is ambiguous, skip the affected block and report stale links or figures. Never substitute the PR diff for the release.

Only if the body changed, write the complete Markdown to a temporary UTF-8 file outside the repository. Pass its path as `body_file` and submit all changes in one edit.

```bash
gh pr edit "$pr_url" --body-file "$body_file"
```

## Error Handling

- On master/main → "Error: Cannot push directly to master/main. Switch to a feature branch."
- No unpushed commits → "Nothing to push — branch is up-to-date with remote."
- `gh` not installed → "Error: GitHub CLI not found. Install: https://cli.github.com/"
- No open PR → push succeeds, inform user: "Pushed to <branch>. No open PR found to update."
- `gh pr view` fails for any reason other than no open PR for the branch → surface the `gh` error and do not silently skip PR/changelog updates
- `gh pr edit` fails → warn user but do not fail the push: "Warning: Push succeeded but PR description update failed."
- `CHANGELOG.md` missing, malformed, ambiguous, or missing the needed unreleased subsection → skip changelog sync and continue
- Staged set contains files other than `CHANGELOG.md` after sync → warn and skip the changelog commit to avoid committing unrelated staged changes
- `git commit` for `CHANGELOG.md` fails → warn user and continue with the branch push without the changelog update: "Warning: Changelog update was prepared but could not be committed."
