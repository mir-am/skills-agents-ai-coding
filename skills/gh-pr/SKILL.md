---
name: gh-pr
description: Create GitHub pull requests with Conventional Commits titles, project-specific verification results, a collapsible Net Cost breakdown and links to related GitHub issues or Jira tickets
license: MIT
metadata:
  audience: developers
  workflow: github
  category: github-workflow
---

## What I do

- Validate feature branch has commits ahead of master/main
- Push branch to remote if needed
- Summarize the branch changes in a PR title that follows Conventional Commits
- Run the project's relevant checks and report their results in a visible Verification table
- Summarize 3-5 key changes and show line totals with a collapsible table sorted by net change
- Link related GitHub issues or Jira tickets from one tracker at the bottom of the PR description
- Create GitHub PR using `gh` CLI and self-assign it to the authenticated GitHub user
- Update root `CHANGELOG.md` when present with one PR-linked unreleased bullet using the PR URL, then commit and push that changelog update back to the same branch

## When to use me

Use this skill when the user asks to create a GitHub pull request from the current feature branch.

Route a request to prepare a release PR to `gh-pr-release` when available. If already working under that skill, follow its base, head, release template and create-or-update decision. Apply the verification, PR Net Cost and tracker selection rules below. Skip the generic Summary and Changes template and the entire changelog sync for release PRs. Never add the release PR itself to the fresh `[Unreleased]` section.

## Prerequisites

- Must be on a feature branch (not master/main)
- Branch must have commits ahead of base branch
- GitHub CLI (`gh`) must be installed and authenticated
- If `gh` not installed → error: "GitHub CLI not found. Install: https://cli.github.com/"

## Validation Workflow

1. Check current branch: `git branch --show-current`
2. If on `master` or `main` → error message and exit
3. Check for commits ahead of base:
   - Try: `git log master..HEAD --oneline`
   - Fallback: `git log main..HEAD --oneline`
4. If no commits ahead → warn user and exit

## Verify the PR changes

1. Read the root `AGENTS.md` first. Review the full diff from the merge base to the PR head and read any nested `AGENTS.md` files that apply to changed paths. Follow their verification requirements, including working directories, environment setup and any required full suite. More specific instructions apply within their scope.
2. Where guidance is missing or incomplete, inspect the project's README, contributor guide, CI workflows, task scripts, build configuration and nearby tests. Choose checks that exercise the changes using the project's existing tools. For example, run a regression test for a bug fix, exercise changed CLI options or validate links and examples for documentation. Avoid unrelated checks.
3. Before opening the PR, run the selected checks against the changes being submitted. Reuse earlier local or CI results only when you can verify they cover the same revision. If the code changes, rerun affected checks. Respect project requirements about failures and report any remaining gaps.
4. Record one row per check. Name the command or manual check, give the observed outcome and include test counts when available. Explain every non-passing result briefly. Escape Markdown table delimiters and leave out secrets and raw logs.

| Result | When to use it |
| --- | --- |
| ✅ Passed | The check ran successfully and you verified the result. |
| ❌ Failed | The check ran and reported a failure. |
| ⚠️ Blocked | A dependency, permission or environment issue prevented completion. |
| ⏭️ Skipped | A relevant check was deliberately omitted. State why. |

If no applicable check can be identified, include a Skipped row explaining what you inspected. Never infer a pass from a configured command, a pending CI run or a previous PR description.

## Push Workflow

1. Check if branch exists on remote: `git ls-remote --heads origin <branch-name>`
2. If not on remote: `git push -u origin <branch-name>`
3. If exists on remote: `git push`
4. If a follow-up changelog sync creates a new `CHANGELOG.md` commit after PR creation, push that commit to the same branch as well

## PR Title Generation

Review all branch commits, the diff, and the session context. Summarize the PR's main change in one line using the same Conventional Commits 1.0.0 subject format as `git-commit`.

```text
<type>[optional scope][!]: <description>
```

- Choose one lowercase type for the overall change, even when commits use different types or lack prefixes. Use `feat` for a new feature, `fix` for a bug fix, or another appropriate type such as `docs`, `refactor`, or `test`.
- Include a scope in parentheses when it clarifies the affected area. For breaking changes, put `!` immediately before the colon.
- Follow the colon with a space and a concise imperative description. Start with a lowercase verb, preserve names and acronyms, and omit the trailing period.

### Example titles

- `feat(mcp): expose live Sim state through a read-only observer`
- `docs: update the installation guide`
- `feat(api)!: require authentication for exports`

## PR Description Generation

- Analyze commits, diffs, and session context
- Summarize many commits into 3-5 key points (avoid listing every commit)
- Fill in the verification rows from the checks above and replace the sample numbers and paths with the PR's actual diff. Keep Verification visible directly above Net Cost. Retain the HTML comments around the table for later updates.
- After the template, append at most one section using **Tracker selection** below.
  ```markdown
  ## Summary
  <2-3 sentence overview of what was accomplished>

  ## Changes
  - <key change 1>
  - <key change 2>
  - <key change 3>
  - <key change 4 (if needed)>
  - <key change 5 (if needed)>

  ## Verification

  <!-- gh-pr:verification:start -->

  | Check | Result | Details |
  | --- | --- | --- |
  | <command or manual check> | <status> | <observed result, count or reason> |

  <!-- gh-pr:verification:end -->

  ## Net Cost

  **4 files changed** · 🟢 **+16** additions · 🔴 **−11** deletions · **+5 net lines**

  <details>
  <summary>View changes by file</summary>

  | File | Additions | Deletions | Net ↓ |
  | --- | ---: | ---: | ---: |
  | `src/parser.ts` | +12 | −2 | **+10** |
  | `old.md` → `guide.md` | +4 | −4 | **0** |
  | `tests/legacy.ts` | 0 | −5 | **−5** |
  | `logo.png` (binary) | — | — | — |
  | **Total** | **+16** | **−11** | **+5** |

  </details>
  ```

### Calculate Net Cost

After pushing, use the actual PR base repository and branch, including any explicit base. Set `base_remote` to its remote or URL and `base_branch` to its branch name. Use the pushed commit for `head_oid`. Stop the calculation if a command fails.

```bash
git fetch "$base_remote" "refs/heads/$base_branch"
base_oid="$(git rev-parse --verify FETCH_HEAD)"
head_oid="$(git rev-parse --verify HEAD)"
git diff --find-renames --numstat -z "$base_oid...$head_oid" --
git diff --find-renames --shortstat "$base_oid...$head_oid" --
```

- Compare the merge base to the pushed head across the entire PR. Exclude working tree edits and avoid summing individual commits.
- Process `--numstat -z` programmatically as a byte stream. Shell variables discard NULs. Split each record at the first two tabs for additions and deletions. An empty path means the next two NUL fields are the old and new paths of one rename. Display both with an arrow and sort by the new path. Format paths as inline code, escaping table pipes, backticks and control characters safely.
- Compute **net = additions − deletions** for each text file. Sort by signed numeric net descending, then by full path ascending. Put binary files (`-` for both counts) last in path order. They count toward files changed and contribute no lines.
- Sum the numeric columns and check the totals against `--shortstat`. Show positive additions and net gains with `+`, deletions and net losses with `−`, and zero as `0`. Use singular labels for one. Keep the totals row last and preserve the blank lines inside the collapsed `<details>`.
- If the diff is incomplete or totals disagree, resolve the discrepancy before publishing the figures. If unavailable, warn the user and omit the section.

## Base Branch Detection

- Use the explicitly requested base for both the diff and PR when supplied.
- Otherwise prefer `master` and fall back to `main`.
- Check: `git rev-parse --verify master 2>/dev/null && echo "master" || echo "main"`

## Assignee Resolution

- Always self-assign the PR to the authenticated GitHub CLI account
- Use `--assignee @me` with `gh pr create`
- Do not derive the assignee from local git config such as `git config user.name` or email

## Tracker selection

Identify the issues or tickets this PR addresses from the user's request and active task. Confirm references from branch names and commit messages against the PR diff. Exclude PR numbers, examples, changelog history and unrelated mentions. If a requested link cannot be resolved or shared with the PR audience, omit it, tell the user and continue.

Use one tracker per PR. Follow the user's explicit choice, then the tracker of the task that prompted the PR (`gh-issue-fix` uses GitHub). If both trackers apply and neither is primary, follow the repository's convention, defaulting to GitHub if it has none.

Append only the selected tracker's section at the very bottom, separated by a blank line from Net Cost's closing `</details>` or the last available section. Never include both headings or mix trackers under one heading. Use the exact heading shown even for multiple items, with one bullet per distinct item. Omit the section if there are no confirmed links.

### GitHub

```markdown
## Related GitHub Issue

- Closes #123
- [#456](https://github.com/owner/repo/issues/456)
```

Resolve bare issue numbers against the PR's base repository. If the issue has not already been verified, set `host`, `repo` (`owner/repo`) and `number` from the target issue and check its type and URL.

```bash
gh api --hostname "$host" "repos/$repo/issues/$number" --jq '{url: .html_url, is_pr: has("pull_request")}'
```

- Exclude results with `is_pr: true`. Link the number to the issue URL as shown above. For another repository, use `owner/repo#456` as the link label.
- For each issue the PR should close on merge into the default branch, use a single plain `Closes #123` or `Closes owner/repo#123` bullet. GitHub [links the number and recognizes the closing keyword](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue). Keep this syntax outside code and Markdown links. Use the ordinary link for partial work.

### Jira

```markdown
## Related Jira Ticket

- [APP-123](https://example.atlassian.net/browse/APP-123)
```

Link the ticket key to its supplied URL or build `<jira-base-url>/browse/<ticket-key>` using a base URL confirmed by project instructions, tracker configuration or existing project Jira links. Preserve any context path. Never guess a Jira site from the key or GitHub organization.

## Create PR

Write the complete Markdown to a temporary UTF-8 file outside the repository. Pass its path as `body_file` so shell expansion cannot change paths or backticks.
```bash
gh pr create --base "$base_branch" --assignee @me --title "$title" --body-file "$body_file"
```

- Always include `--assignee @me` so the PR is assigned to the signed-in `gh` user
- Capture the created PR number and URL for any follow-up changelog sync, commit, and push
- If links were included, check the published body with `gh pr view "$pr_url" --json body,closingIssuesReferences`. Confirm only the selected tracker's section appears, once at the bottom, and GitHub recognizes any intended closing references. Report unresolved discrepancies.
- Return the PR URL to the user

## CHANGELOG.md Sync

After the PR is created, optionally sync the repository root `CHANGELOG.md`.

### When to sync

- Only if `CHANGELOG.md` exists at the repository root
- Only if `## [Unreleased]` exists exactly once
- Only if the unreleased section already contains the target subsection heading
- If any of the above checks fail, skip changelog editing without failing PR creation

### Changelog Commit and Push Workflow

After the PR exists and its number is known:

1. Update or insert the single PR-linked unreleased bullet using the PR number and PR URL
2. If `CHANGELOG.md` is unchanged after the sync logic, stop here
3. If `CHANGELOG.md` changed, stage only that file:
   ```bash
   git add CHANGELOG.md
   ```
4. Verify the staged set contains only `CHANGELOG.md` before committing:
   ```bash
   git diff --cached --name-only
   ```
   If any staged path other than `CHANGELOG.md` appears, warn and skip the changelog commit rather than risking unrelated files in the commit.
5. Create a dedicated changelog commit:
   ```bash
   git commit -m "docs: add changelog entry for PR #<pr-number>"
   ```
   If the skill updated an existing bullet rather than adding a new one, use:
   ```bash
   git commit -m "docs: update changelog entry for PR #<pr-number>"
   ```
6. Push that new changelog commit to the same branch that backs the PR:
   ```bash
   git push
   ```

Rules:

- Only create the follow-up changelog commit when `CHANGELOG.md` actually changed
- Stage only `CHANGELOG.md`; never use broad staging like `git add .`
- Verify the staged set contains only `CHANGELOG.md` before `git commit`; otherwise warn and skip the changelog commit
- Keep the changelog commit dedicated to the changelog sync so the PR history is easy to understand
- If `CHANGELOG.md` already has unrelated local edits that make the sync unsafe or ambiguous, skip changelog editing and warn the user instead of guessing
- Do not fail PR creation just because changelog commit or push steps are skipped

### Changelog Entry Format

- Write exactly one bullet for the PR in this format:
  ```markdown
  - <high-level PR summary> ([#<pr-number>](<pr-url>))
  ```
- Keep it to one line
- Use changelog-style wording, not PR-body wording
- Focus on the high-level thing the PR does, not an implementation checklist

### Section Selection

Choose the best matching subsection under `## [Unreleased]` based on the PR's high-level purpose:

- `### Added` for new user-facing capabilities or first-time integrations
- `### Changed` for meaningful behavior changes or enhancements to existing functionality
- `### Deprecated` when marking functionality as discouraged but still available
- `### Removed` when functionality is no longer available to users
- `### Fixed` for user-visible bug fixes
- `### Security` for security-relevant fixes or improvements
- `### Misc` only when the PR is notable but does not fit the standard Keep a Changelog sections

### Update Rules

- Treat changelog state as one PR = one bullet
- Within the `## [Unreleased]` section, if a bullet already references that PR number using either `(#<pr-number>)` or `([#<pr-number>](<pr-url>))`, update that line instead of appending a second one
- Only move bullets within the `## [Unreleased]` section (between its subsections) when the PR's high-level purpose is better represented elsewhere
- Never create duplicate bullets for the same PR number within `## [Unreleased]`
- If multiple matching bullets for the same PR number exist within `## [Unreleased]`, or if matching bullets are found only outside `## [Unreleased]`, treat the changelog as ambiguous and skip editing
- If an existing plain `(#<pr-number>)` suffix is found, rewrite it to the linked `([#<pr-number>](<pr-url>))` form during the update
- If changelog sync succeeds and produces a file change, commit and push that `CHANGELOG.md` change to the same PR branch

### Refresh Verification and Net Cost after a changelog push

After a successful follow-up push, reassess verification for the changelog change. Run any newly applicable or affected checks, including checks that cover the entire diff. Read the current PR and confirm it is open and the head matches the pushed commit.

```bash
gh pr view "$pr_url" --json state,body,baseRefOid,headRefOid
```

- Update only the table between the verification comments. Keep still-valid results for unaffected checks. Replace outdated results even when a rerun was blocked or skipped.
- Repeat both diff commands in **Calculate Net Cost** using the PR's `baseRefOid` and `headRefOid`, fetching missing commits first. Replace the generated Net Cost section through its closing `</details>`.
- Preserve everything after Net Cost, including the selected tracker's links, and all manual edits. Skip any missing or ambiguous block and warn the user. On a head mismatch, skip the edit. Otherwise write the complete result to `body_file` and submit one edit only if the body changed. Report any stale results if the update fails.

```bash
gh pr edit "$pr_url" --body-file "$body_file"
```

## Error Handling

- Not on feature branch → "Error: Cannot create PR from master/main branch"
- No commits ahead → "Warning: No commits to create PR for"
- `gh` not installed → "Error: GitHub CLI not found. Install: https://cli.github.com/"
- `gh` not authenticated / `gh auth status` fails → "Error: GitHub CLI not authenticated. Run: gh auth login"
- Self-assignment fails (for example, assignees unsupported or user not assignable) → surface the `gh` error clearly and do not claim the PR was self-assigned
- `CHANGELOG.md` missing, malformed, ambiguous, or missing the needed unreleased subsection → skip changelog sync and continue
- Staged set contains files other than `CHANGELOG.md` after sync → warn and skip the changelog commit to avoid committing unrelated staged changes
- `git commit` for `CHANGELOG.md` fails → warn user but keep the PR: "Warning: PR created but changelog commit failed."
- `git push` for the follow-up changelog commit fails → warn user but keep the PR: "Warning: PR created but changelog commit was not pushed."
