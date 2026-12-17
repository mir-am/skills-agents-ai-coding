---
name: gh-pr-release
description: Prepare a new version and create or refresh its GitHub release PR with a linked changelog, commit comparison and separate release and PR Net Cost breakdowns
license: MIT
metadata:
  audience: developers
  workflow: release
  category: release-workflow
---

## What I do

- Coordinate `changelog-bump-ver`, `git-commit` and `gh-pr` to prepare a reviewable release on a dedicated branch.
- Link directly to the new changelog section and show everything since the previous release alongside the cost of the preparation PR.
- Refresh the same open PR on reruns. Leave the merge to a separate request. When `gh-pr-merge` merges this PR, it tags the verified merge commit and creates a GitHub prerelease for human review.

## When to use me

Use for requests to prepare, open or refresh a release PR. For a local changelog bump alone use `changelog-bump-ver`. After a manual merge, check for existing automation, tags and releases before using `gh-release` separately. Confirm its target is the intended release commit.

Accept a version, a bump type or neither, e.g. `$gh-pr-release v1.4.0`, `$gh-pr-release patch --draft` or `$gh-pr-release --dry-run`. These are skill inputs.

For a dry run, preview the proposed version, changes and PR without modifying files, refs or GitHub. Skip all fetches and writes. Use `git ls-remote`, read-only GitHub queries and locally available history. Mark future links and unavailable results as pending. Do not invoke `gh pr create` in this mode.

Use the helper workflows below when available. Follow the same steps directly when unavailable. Apply the release-specific overrides here throughout, and perform each mutation only once. Check each command before using its output. Never reuse a stale `FETCH_HEAD` after a failed fetch.

## 1. Identify the release

Read applicable `AGENTS.md`, release instructions, workflows, PR templates and version files. Check the checkout and authenticated GitHub repository.

```bash
git status --short --branch
git remote -v
gh auth status
gh repo view --json nameWithOwner,url,defaultBranchRef
```

Set `repo` and `repo_url` from the target repository. Use its default branch as `base_branch` unless the user or release policy specifies a release line. Identify the corresponding `base_remote`, writable `push_remote` and source repository URL `head_url`. For a same-repository PR both URLs are identical.

```bash
git fetch --no-tags "$base_remote" "refs/heads/$base_branch"
base_oid="$(git rev-parse --verify 'FETCH_HEAD^{commit}')"
git ls-remote --tags --refs "$base_remote"
git tag --list
git ls-tree --name-only "$base_oid" -- CHANGELOG.md
```

- When present, read `git show "$base_oid:CHANGELOG.md"`. Resolve the **previous release** on this line from the latest released heading and its matching remote tag. Respect the project's tag convention, including a possible `v` prefix. Cross-check published releases and tags if the history is incomplete. An untagged prepared entry may be awaiting publication. Resolve discrepancies before bumping again.
- If there is a predecessor, set `previous_tag` to the verified tag and run the following. Preserve `previous_oid` as the peeled commit even for annotated tags. Fetch missing history in shallow checkouts. A missing, ambiguous or unrelated predecessor is a blocker for the comparison, never evidence of a first release.

```bash
git fetch --no-tags "$base_remote" "refs/tags/$previous_tag"
previous_oid="$(git rev-parse --verify 'FETCH_HEAD^{commit}')"
git merge-base --is-ancestor "$previous_oid" "$base_oid"
git log --oneline "$previous_oid..$base_oid"
```

- For a genuine first release, review the history through `base_oid` and skip all previous-tag commands. If the changelog is missing, plan to initialize it with `make-changelog` or the project's format on the release branch. In an established project reconstruct only verified release history and changes since the predecessor.
- Review `[Unreleased]` against merged changes. Honor an explicit target or bump. Otherwise follow project versioning rules, including pre-1.0 policy. For standard SemVer, choose the highest impact present. Use major for incompatible changes, minor for compatible features and patch for compatible fixes. Use `v0.1.0` for a first release without another convention. Explain the decision and resolve conflicting evidence. Avoid an empty release when there is nothing to ship.
- Set `version` to the requested or derived release identifier, e.g. `v1.4.0`. Verify it advances the release line and has no conflicting local or remote tag or existing publication. Use `branch="release/$version"` and `title="chore(release): prepare $version"` unless the project specifies equivalents.

## 2. Create or resume the preparation branch

```bash
gh pr list --repo "$repo" --head "$branch" --state all \
  --json number,url,state,baseRefName,headRefName,headRepository,headRepositoryOwner,headRefOid,body
git ls-remote --heads "$push_remote" "refs/heads/$branch"
```

Check for an existing release PR under other branch names too, especially when Release Please or Changesets manages versions. Follow the project's release workflow and report any bot-owned PR instead of competing with it. Treat query errors as failures. For a dry run, return the preview here and stop.

- Match the target repository, base, source repository, branch and version. Resume a matching open PR at its verified head. Preserve edits and the existing release date. Reconcile any new base changes and bring newly merged notes into the same release without promoting twice. Never reset a colliding branch, overwrite others' work or force-push. Resolve ambiguous, closed or merged attempts before retrying.
- For a new release, preserve unrelated work in place, using a separate worktree when needed. Start from the fetched base on an unused branch. Never commit or push to the base.

```bash
git switch --no-track -c "$branch" "$base_oid"
```

## 3. Prepare and verify

1. Use `changelog-bump-ver` with the resolved bump when it yields the exact target and matches project conventions. Otherwise apply the compatible steps directly.
   - Require one `## [Unreleased]` section. Move its notes under the dated version and restore the full empty template above it, including `Misc` last. Preserve older releases and update comparison references according to project practice.
   - Check the proposed version against the merged changes from Step 1. Add any verified missing changes, including internal maintenance, without duplicating existing entries or PR links. Apply the user-facing filter only when publishing GitHub notes.
   - On creation and refresh, omit empty `###` categories only from the proposed version, including `Misc` and custom categories. Whitespace, HTML comments and link definitions alone do not count as notes. Preserve metadata, introductory text, populated sections, formatting and PR links. Prose and code count as content even without bullets.
   - On reruns, clean up the existing proposed entry in place without repeating the version bump.
2. Update only project-owned versions and required lockfiles using the project's non-publishing workflow. Respect Maven projects that advance direct project versions to the next development `-SNAPSHOT`. Do not assume a snapshot policy or rewrite unrelated dependencies. Never run a version command that implicitly commits, tags, pushes or publishes.
3. Review the diff, validate the target version, unique heading, previous entry and manifests. Check that the proposed version has no empty categories and `[Unreleased]` still has its full template. Use `gh-pr` verification rules. Follow applicable repository instructions first, fill gaps from CI and project tooling, run affected checks, and record observed results. Respect required checks and report unresolved failures.
4. Use `git-commit` with the release title and only reviewed release files. If doing this directly, populate the Bash array `release_paths` with those paths, verify the staged set before committing and follow applicable CI rules. Skip the commit on an unchanged rerun.

```bash
git add -- "${release_paths[@]}"
git diff --cached --name-status
git diff --cached --check
git commit -m "$title"
```

## 4. Push and calculate both comparisons

Use `gh-pr` with the explicit base, head and template below. Skip its generic PR prose and post-creation changelog sync. Never add the release PR itself to `[Unreleased]`. Recheck the target tip and tag availability before pushing. If the base advanced, reconcile the new changes and rerun affected checks. Push only the release branch when needed, then confirm the remote head matches the local commit.

```bash
git push -u "$push_remote" "HEAD:refs/heads/$branch"
head_oid="$(git rev-parse --verify HEAD)"
git ls-remote --heads "$push_remote" "refs/heads/$branch"
git show "$head_oid:CHANGELOG.md"
```

### Release links and Net Cost

Build both links from the final pushed commit. Use full commit IDs in URLs, abbreviated unique IDs in link text and the real GitHub repository URLs without `.git`. Never link to an unpublished tag or a moving branch.

- **Changelog** — link to the new heading in the committed file. Use the actual [GitHub section anchor](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#section-links). For `## [v1.4.0] - 2026-03-19` the fragment is `#v140---2026-03-19`. Account for markup and duplicate slugs. If uncertain, link to the [exact section lines](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-a-permanent-link-to-a-code-snippet#linking-to-markdown) via `/blob/<head_oid>/CHANGELOG.md?plain=1#L<start>-L<end>`.
- **Release Net Cost** — compare the previous release commit directly to the proposed head, including the preparation changes. Verify ancestry so the [GitHub compare link](https://docs.github.com/en/pull-requests/how-tos/commit-changes/comparing-commits#comparing-commits) shows the same diff. For a first release, keep the changelog link, say “First release” and omit the compare link and entire Release Net Cost section. Never substitute the root commit or a zero total for a missing baseline.

```bash
git merge-base --is-ancestor "$previous_oid" "$head_oid"
git diff --find-renames --numstat -z "$previous_oid" "$head_oid" --
git diff --find-renames --shortstat "$previous_oid" "$head_oid" --
```

- **PR Net Cost** — always calculate the merge-base-to-head diff for this PR alone. Use the actual PR's `baseRefOid` and `headRefOid` when available. Before creation use the freshly fetched target branch and verified pushed head.

```bash
git diff --find-renames --numstat -z "$base_oid...$head_oid" --
git diff --find-renames --shortstat "$base_oid...$head_oid" --
```

Apply `gh-pr` Net Cost formatting independently to each range. Read NUL-delimited bytes programmatically, split on the first two tabs, and consume both paths for an empty rename path. Count a rename once, display `old → new` and sort by the new path. Escape paths for Markdown. Sort by signed additions minus deletions descending, then path ascending. Binary files count as files with no line contribution and sort last by path. Show gains with `+`, losses and deletions with `−`, zero as `0` and a final totals row. Verify each sum against its own shortstat. Never sum commits or PRs. If a range cannot be verified, report the gap and withhold its figures.

## 5. Render the release PR

Follow any required PR template. Substitute real values below. Keep the summary short, mention breaking changes or migration steps prominently when relevant, and omit empty optional sections. Link to the versioned changelog once. Do not copy changelog entries, category lists or a commit log into the PR. Keep the markers, distinct table summaries and Verification immediately above Net Cost for `git-push`.

```markdown
## Release {version}

**{bump} release** into `{base_branch}`

{One or two sentences on the release highlights and user impact.}

<!-- gh-pr-release:start -->
[Read the {version} changelog]({head_url}/blob/{head_oid}/CHANGELOG.md#{anchor}) · [View all changes since {previous_tag} (`{short_previous}...{short_head}`)]({repo_url}/compare/{previous_oid}...{head_oid})

## Release Net Cost

**{previous_tag} → {version}** · **{files} files changed** · 🟢 **{added} additions** · 🔴 **{deleted} deletions** · **{net} net lines**

<details>
<summary>View release changes by file</summary>

| File | Additions | Deletions | Net ↓ |
| --- | ---: | ---: | ---: |
{release rows and total}

</details>
<!-- gh-pr-release:end -->

## Version updates

| File | Before | After |
| --- | --- | --- |
{version changes}

## Release checklist

- [ ] Version and changelog verified
- [ ] Required checks passed
- [ ] Release PR approved and merged
- [ ] Annotated tag and GitHub prerelease verified at the merge commit
- [ ] Maintainer reviewed the prerelease and approved stable publication

## Verification

<!-- gh-pr:verification:start -->

| Check | Result | Details |
| --- | --- | --- |
{observed checks, outcomes and counts or reasons}

<!-- gh-pr:verification:end -->

## Net Cost

**Preparation PR only** · **{pr_files} files changed** · 🟢 **{pr_added} additions** · 🔴 **{pr_deleted} deletions** · **{pr_net} net lines**

<details>
<summary>View changes by file</summary>

| File | Additions | Deletions | Net ↓ |
| --- | ---: | ---: | ---: |
{PR rows and total}

</details>
```

Apply **Tracker selection** from `gh-pr` to append at most one section after PR Net Cost. Include only issues or tickets addressed by the release preparation itself. Ignore references from the release history.

Check boxes only for completed work. Use ✅ Passed, ❌ Failed, ⚠️ Blocked or ⏭️ Skipped based on evidence. For an oversized body, keep both totals and links and omit the large release file table first. Keep each generated block unambiguous.

## 6. Open or refresh once

Write the full Markdown to a temporary UTF-8 file outside the repository as `body_file`. Set `head` to the release branch or `owner:branch` for a fork. For a new PR, append `--draft` when requested and use the project's release label when available.

```bash
gh pr create --repo "$repo" --base "$base_branch" --head "$head" \
  --assignee @me --title "$title" --body-file "$body_file"
```

For an existing PR, first re-read the body and confirm the same open PR and pushed head. Refresh the release block, Verification and PR Net Cost once, preserving manual text, checklist progress and the chosen tracker's links. Never duplicate sections. Edit only if changed.

```bash
gh pr edit "$pr_url" --body-file "$body_file"
```

Verify the result using the returned or existing URL.

```bash
gh pr view "$pr_url" --json url,state,baseRefName,headRefName,baseRefOid,headRefOid,body
```

Confirm the base, head, version, link targets and both applicable totals. If the base advanced, recheck release coverage and recompute the PR diff. On a head mismatch stop before editing. Report the PR URL, version, comparison range or first-release status, verification and outstanding steps. If a command fails, preserve progress, report the exact step and check for an existing PR before retrying ambiguous creation. Never merge, tag or publish as part of this skill.
