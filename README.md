# Mir's Agents & Skills for AI Coding Assistants 🤖

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Reusable skills for AI coding assistants like Claude Code, Codex, GitHub Copilot, Cursor, and OpenCode, plus OpenCode-specific agents.

## Install

Install skills globally:

```bash
npx skills add mir-am/skills-agents-ai-coding -g
```

<details>
<summary>Update installed skills</summary>

```bash
npx skills@latest update -g
```

</details>

For more installation options, see the [Skills CLI docs](https://github.com/vercel-labs/skills#readme).

## Available Skills 🧠

Skills are grouped by workflow to make related capabilities easier to discover.

### Git Workflow

| Skill | What it does | Requirements |
| --- | --- | --- |
| [`git-branch`](skills/git-branch/SKILL.md) | Create a descriptive feature branch from the repo default branch using session context and current staged/unstaged changes. | `git` |
| [`git-commit`](skills/git-commit/SKILL.md) | Smart git commit with branch protection, session-aware staging, and conventional commits. | `git` |
| [`git-push`](skills/git-push/SKILL.md) | Push feature branch commits, rerun affected checks and refresh existing Verification and Net Cost sections. Update the PR summary and changelog for significant changes. | `git`, GitHub CLI (`gh`) |

### GitHub Workflow

| Skill | What it does | Requirements |
| --- | --- | --- |
| [`gh-issue`](skills/gh-issue/SKILL.md) | Create a GitHub issue for a bug or feature idea found during an agent session. | `git`, GitHub CLI (`gh`) |
| [`gh-issue-fix`](skills/gh-issue-fix/SKILL.md) | Take a GitHub issue through planning, implementation, testing, commits, and a linked PR without routine approval pauses; the issue closes when the PR is merged. | `git`, GitHub CLI (`gh`) |
| [`gh-pr`](skills/gh-pr/SKILL.md) | Create and self-assign PRs with Conventional Commits titles. Run checks from `AGENTS.md` or infer relevant checks from the project. Show Verification results above Net Cost totals and a collapsible file breakdown. Link related GitHub issues or Jira tickets in a single optional section at the bottom. Sync the changelog when present. | `git`, GitHub CLI (`gh`) |
| [`gh-pr-merge`](skills/gh-pr-merge/SKILL.md) | Squash-merge a GitHub PR only when all required and optional checks pass or are skipped. Report failures to fix before merging. For release PRs, tag the verified merge commit and create a GitHub prerelease for human review. Delete the remote source branch unless retention is requested, preserving local work. | GitHub CLI (`gh`) |
| [`gh-protect-default-branch`](skills/gh-protect-default-branch/SKILL.md) | Protect the default branch from direct pushes so changes land only via pull requests. | GitHub CLI (`gh`), repository admin permissions |

### Code Review

| Skill | What it does | Requirements |
| --- | --- | --- |
| [`gh-pr-review`](skills/gh-pr-review/SKILL.md) | In Codex or Claude Code, a fresh subagent reviews the PR without the parent conversation. Post one comment with counts and findings ordered by bug severity, then suggestions and questions. Rate confidence for the review and each finding as Low, Mid or High. | Authenticated GitHub CLI (`gh`) with permission to comment. In Actions, grant `pull-requests: write` to the job token. |
| [`gh-pr-review-resolve`](skills/gh-pr-review-resolve/SKILL.md) | Fix or dismiss bugs, accept or decline suggestions and answer questions. Commit each change separately and push once. Track outcomes in one comment with verification, line counts and links to commits and changed lines. | `git`, GitHub CLI (`gh`), permission to push to the PR branch and comment |
| [`gh-copilot-review`](skills/gh-copilot-review/SKILL.md) | Request a GitHub Copilot review for a PR via `gh` CLI. | GitHub CLI (`gh`) |
| [`gh-copilot-review-read`](skills/gh-copilot-review-read/SKILL.md) | Read GitHub Copilot PR review comments, pair them with suggestions when present, and write a markdown digest to `.opencode/review/`. | GitHub CLI (`gh`) |
| [`gh-copilot-review-resolve`](skills/gh-copilot-review-resolve/SKILL.md) | Resolve selected GitHub Copilot PR review threads with cautious defaults, posting `addressed` or `ignored` replies via `gh` GraphQL before resolving each thread. | GitHub CLI (`gh`) |

Only bugs receive a severity in [`gh-pr-review`](skills/gh-pr-review/SKILL.md#rate-bug-severity). 🔴 Critical and 🟠 High bugs block the merge recommendation. 🟡 Medium bugs should be fixed and 🔵 Low bugs can wait. Suggestions and questions are non-blocking.

### Release & Changelog

| Skill | What it does | Requirements |
| --- | --- | --- |
| [`changelog-bump-ver`](skills/changelog-bump-ver/SKILL.md) | Infer the SemVer bump when possible, move populated categories into a dated release, restore the full `[Unreleased]` template and update direct Maven project versions to the next development `-SNAPSHOT`. | none |
| [`make-changelog`](skills/make-changelog/SKILL.md) | Document all verified changes, including internal work, in a new `CHANGELOG.md`. Link `Added` and `Misc` entries to identifiable merged PRs and report how many entries have links. | `git`, optional GitHub CLI (`gh`) for PR lookup |
| [`gh-pr-release`](skills/gh-pr-release/SKILL.md) | Prepare a version bump and open or refresh a release PR. Link to the version in the changelog and compare commits since the previous release. Show separate Net Cost breakdowns for the release and the PR. | `git`, GitHub CLI (`gh`) |
| [`gh-release`](skills/gh-release/SKILL.md) | Create an annotated git tag and GitHub prerelease. Highlight changes and upgrade steps that matter to users and library consumers. Link to the complete entry in `CHANGELOG.md` and the GitHub comparison. | `git`, GitHub CLI (`gh`) |

Use `$gh-pr-release minor --draft` to prepare a draft or `$gh-pr-release v1.4.0 --dry-run` to preview a specific version. The [release PR workflow](skills/gh-pr-release/SKILL.md) stops at review.

When you ask [`gh-pr-merge`](skills/gh-pr-merge/SKILL.md) to merge a release PR, it creates an annotated tag on the verified merge commit and publishes a GitHub prerelease. A maintainer reviews the prerelease and decides whether to promote it to stable. A manual merge on GitHub does not run the skill.

### Project Setup

| Skill | What it does | Requirements |
| --- | --- | --- |
| [`mir-skills-install`](skills/mir-skills-install/SKILL.md) | Install all repository skills globally for Codex, Claude Code, GitHub Copilot, and OpenCode without interactive prompts. | Node.js and npm (`npx`) |
| [`mir-skills-update`](skills/mir-skills-update/SKILL.md) | Update globally installed skills using `npx skills@latest update -g` and report the result or command error. | Node.js and npm (`npx`) |
| [`python-venv`](skills/python-venv/SKILL.md) | Create or reuse a project-root `.venv`, preserve invalid existing paths, and ensure the root `.gitignore` excludes the environment without duplicate rules on repeated runs. | Python 3 with `venv`, `git`, Bash/POSIX environment |

### Planning & Notes

| Skill | What it does | Requirements |
| --- | --- | --- |
| [`save-plan`](skills/save-plan/SKILL.md) | Save or update the agent's current plan to `.opencode/plans/` in the working project. | none |
| [`session-note`](skills/session-note/SKILL.md) | Capture the current work session into a markdown note for continuity. | none |
| [`work-report`](skills/work-report/SKILL.md) | Write a self-contained markdown report to `.opencode/notes/` describing the problem, solution, project context, git-visible changed files, concise step log, and per-file patches for review or handoff. | none |

> Note: Use GitHub CLI (gh) v2.88.0+ to get the latest supported gh functionality used by these skills.

## Available Agents

### code-review
Reviews feature branch diffs for quality, bugs, performance, and security. Writes a structured review to `.opencode/review/`.

**Requirements:** git

## Documentation

- [Creating OpenCode Skills](https://opencode.ai/docs/skills/)
- [Creating OpenCode Agents](https://opencode.ai/docs/agents/)
- [Claude Code Skills](https://code.claude.com/docs/en/skills)
- [GitHub Copilot Skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
- [Agent Skills Specification](https://agentskills.io/) - An open format for creating reusable agent skills.
