---
name: make-changelog
description: Create an initial CHANGELOG.md in Keep a Changelog format with clickable links to identifiable merged pull requests
license: MIT
metadata:
  audience: developers
  workflow: git
  category: release-workflow
---

## What I do

- Create initial CHANGELOG.md file using Keep a Changelog format
- Document all verified changes from the project history, including internal maintenance
- Place all extracted entries under [Unreleased] section (no version number yet)
- Classify initial entries into Added for new capabilities and Misc for other changes
- Link each entry to its contributing merged GitHub PRs when the association is clear
- Keep headings for empty sections and place Misc last
- Note adherence to Semantic Versioning for future releases
- Provide guidance on moving to versioned releases later

## When to use me

Use this skill when:
- Starting changelog documentation for an existing project
- Project has no CHANGELOG.md file yet
- You want to document current state before making first release
- You need a Keep a Changelog compliant starting point

## Prerequisites

**Required:**
- Must be a git repository
- Must have main or master branch

**Optional:**
- README.md file (used for feature extraction if present)
- Authenticated GitHub CLI (`gh`) for looking up PRs by commit. Changelog creation also works offline.

**Validation checks:**
```bash
# Check if git repo
git rev-parse --git-dir

# Check if CHANGELOG.md already exists
[ -f CHANGELOG.md ]
```

**Error messages:**
- Not a git repo → `"Error: This skill requires a git repository for context gathering."`
- CHANGELOG.md exists → `"Error: CHANGELOG.md already exists. This skill is for first-time changelog creation only."`
- No main/master branch → `"Error: No main or master branch found. Please create a default branch first."`

## References

This skill follows:
- **Keep a Changelog**: https://keepachangelog.com/en/1.1.0/
- **Semantic Versioning**: https://semver.org/spec/v2.0.0.html

If you need to fetch detailed information about changelog format or versioning rules during execution, use the WebFetch tool with these URLs.

## Workflow

### Step 1: Validate Prerequisites

```bash
# Check if git repository
git rev-parse --git-dir 2>/dev/null
```
If fails → error: "Error: This skill requires a git repository for context gathering."

```bash
# Check if CHANGELOG.md already exists
[ -f CHANGELOG.md ] && echo "exists" || echo "not found"
```
If exists → error: "Error: CHANGELOG.md already exists. This skill is for first-time changelog creation only."

### Step 2: Identify Default Branch

```bash
# Detect default branch name
git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@'
```

If that fails, try:
```bash
# Check which branch exists: main or master
git show-ref --verify refs/heads/main 2>/dev/null && echo "main" || \
git show-ref --verify refs/heads/master 2>/dev/null && echo "master"
```

If neither exists → error: "Error: No main or master branch found. Please create a default branch first."

### Step 3: Gather Context

**3a. Check for README.md:**
```bash
[ -f README.md ] && echo "found" || echo "not found"
```

If found, read README.md using Read tool and parse for:
- "Features" section
- "What it does" section
- "Capabilities" section
- Bullet lists describing functionality
- High-level feature descriptions

**3b. Analyze first-parent history**

Set `history_ref` to the default branch from Step 2, preferring its remote-tracking ref when available (e.g. `origin/main`, otherwise local `main`). Keep the full commit SHA with each candidate.

```bash
git log --first-parent --format='%H%x09%s' "$history_ref" --
```

Capture PR clues before grouping changes or rewriting subjects. Look for squash suffixes like `(#42)` and merge subjects like `Merge pull request #42 from …`. For generic merge subjects, inspect `git show -s --format=%B "$sha"` for the descriptive PR title. Keep the association even when you discard the generic wording.

Account for every distinct change, regardless of commit prefix or audience. Include fixes, small refactors, project setup, CI/CD, tests, documentation, formatting and dependency updates. Inspect the diff when a subject is unclear. The user-facing filter in `gh-release` applies only to GitHub notes.

**3c. Scan project structure:**
```bash
ls -la
```

Look for directories indicating major features:
- `src/` → Core application source code
- `api/`, `backend/` → REST API or backend service
- `cli/`, `cmd/` → CLI tool
- `web/`, `frontend/`, `ui/` → Web interface
- `docker/`, `k8s/` → Container deployment
- `db/`, `migrations/` → Database integration
- `auth/` → Authentication system
- `docs/` → Documentation

### Step 4: Group and Classify Entries

**Deduplication logic:**
- Merge similar features from different sources
  - Example: "Add REST API" (commit) + "API endpoints" (README) → "RESTful API with endpoints"
- Group related commits
  - Example: "Add JWT auth", "Add login endpoint", "Add user sessions" → "Authentication system with JWT"
- Carry forward all supporting commit SHAs and PR clues when grouping entries, including matches to README features. Keep changes even when they have no PR.

**Section classification rules:**
- `### Added` → new features, new subsystems, first-time integrations, or newly introduced user-facing capabilities
- `### Misc` → all other changes in this initial changelog, including internal work

**Entry formatting:**
- Convert to past tense if needed
- Start with capital letter
- Keep the description concise (50–80 characters, excluding PR links)
- Describe what changed without assuming a benefit to users
- Examples:
  - `Initial project scaffolding and CLI interface`
  - `RESTful API with JWT authentication`
  - `PostgreSQL database integration with migrations`
  - `Docker deployment configuration`
  - `Web-based admin dashboard`
  - `Real-time WebSocket notifications`
  - `Comprehensive test suite with 80% coverage`
  - `CI/CD pipeline with GitHub Actions`
  - `API documentation with OpenAPI/Swagger`
  - `Role-based access control (RBAC)`

Check the grouped entries against the history. Include every distinct verified change without an entry limit. Report any gaps in the available history.

### Link contributing pull requests

For each selected `Added` or `Misc` entry, trace the change to the commits that introduced it. Resolve `host` and `repo` (`OWNER/REPO`) from the GitHub remote for `history_ref`, accounting for SSH, HTTPS and forks. If you cannot identify the repository, leave entries unlinked. Never include credentials in a link.

When available, use `gh` to confirm the repository and [find PRs associated with a commit](https://docs.github.com/en/rest/commits/commits#list-pull-requests-associated-with-a-commit), including commits without a PR number. Query each distinct supporting `sha` at most once.

```bash
gh repo view "https://$host/$repo" --json nameWithOwner,url
gh api --hostname "$host" --paginate "repos/$repo/commits/$sha/pulls" \
  --jq '.[] | select(.merged_at != null) | {number, url: .html_url, repo: .base.repo.full_name, title}'
```

- Use the returned PR number and web URL only when the base repository matches and the merged PR contributed to this entry. Ignore unrelated matches, open PRs and issue references such as `Fixes #42`. A number or similar title alone is insufficient.
- If GitHub access is unavailable, use only unambiguous local evidence, such as a GitHub merge commit identifying the PR in the known repository. Build its URL as `https://HOST/OWNER/REPO/pull/NUMBER`. If evidence is missing, ambiguous or contradictory, keep the bullet unlinked. Never guess or block changelog creation on a lookup.
- Append `([#42](PR_URL))` for a verified PR, replacing any existing plain `(#42)` suffix. For grouped entries, list distinct contributing PRs once each inside a single pair of parentheses. Omit the suffix entirely when there is no reliable match.

### Step 5: Generate CHANGELOG.md

**Template structure with illustrative entries** — substitute the selected entries and their actual PR URLs.
```markdown
# Changelog

This file documents all changes to the project.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Added CSV export ([#12](https://github.com/owner/repo/pull/12))
- Initial project scaffolding

### Changed

### Deprecated

### Removed

### Fixed

### Security

### Misc
- Consolidated permission checks ([#18](https://github.com/owner/repo/pull/18), [#21](https://github.com/owner/repo/pull/21))
```

**Rules:**
- All changes go under `## [Unreleased]` section
- No version number or date yet
- Keep all section headings even when empty
- Place each extracted entry in either `### Added` or `### Misc` with `- ` bullet format

### Step 6: Write CHANGELOG.md

Use the Write tool to create the file at project root:
```bash
# File path: ./CHANGELOG.md
```

### Step 7: Report the result

For every outcome, report how many written entries have at least one PR link and how many remain unlinked. Count each bullet once even if it cites several PRs. Verify the counts sum to the number written. Mention any lookup limitation briefly.

**Standard success message:**
```
✓ Created CHANGELOG.md with [N] entries under [Unreleased]
  - [L] entries linked to merged PRs, [U] unlinked
  - File location: CHANGELOG.md
  - Future versions will follow Semantic Versioning

Next steps:
  - Review and edit CHANGELOG.md if needed
  - Commit: git add CHANGELOG.md && git commit -m "docs: add initial changelog"
  - When ready to release, move [Unreleased] items to a versioned section (e.g., [0.1.0])
```

**Few entries (0–2 changes)**
```
✓ Created CHANGELOG.md with [N] entr(y/ies) under [Unreleased]
  - [L] entries linked to merged PRs, [U] unlinked
  - Note: Limited entries detected from project analysis. You may want to manually edit CHANGELOG.md to add more details.

Next steps:
  - Review CHANGELOG.md and add missing features
  - Commit: git add CHANGELOG.md && git commit -m "docs: add initial changelog"
  - When ready to release, move [Unreleased] items to a versioned section (e.g., [0.1.0])
```

## Feature Extraction Strategy

### README.md Parsing

Look for these section headers (case-insensitive):
- `## Features`
- `## What it does`
- `## Capabilities`
- `## About`
- `## Overview`

Extract bullet points or numbered lists from these sections. Each item becomes a feature candidate.

### Commit Message Patterns

**High-priority patterns (strong feature indicators):**
- `feat: ` or `feature: ` prefix
- `add: ` or `added: ` prefix
- `implement: ` or `create: ` prefix
- Contains: "initial", "scaffold", "setup", "introduce"

**Medium-priority patterns (contextual features):**
- Contains architectural keywords: "api", "database", "auth", "authentication", "authorization"
- Contains component keywords: "cli", "ui", "dashboard", "admin", "backend", "frontend"
- Contains integration keywords: "docker", "kubernetes", "postgres", "redis", "websocket"
- Contains workflow keywords: "ci/cd", "pipeline", "deployment", "migration"

**Refinement rules:**
- Group commits by topic (e.g., all auth-related commits → single "Authentication system" feature)
- Group small follow-up commits with the change they support. Keep distinct maintenance changes visible.

### Directory Structure Inference

Map directories to feature descriptions:
- `src/` → "Core application source code"
- `api/`, `backend/`, `server/` → "Backend API server"
- `cli/`, `cmd/` → "Command-line interface"
- `web/`, `frontend/`, `client/`, `ui/` → "Web user interface"
- `docker/`, `Dockerfile` → "Docker containerization"
- `k8s/`, `kubernetes/` → "Kubernetes deployment"
- `db/`, `database/`, `migrations/` → "Database layer with migrations"
- `auth/`, `authentication/` → "Authentication system"
- `docs/`, `documentation/` → "Project documentation"
- `tests/`, `__tests__/` → "Test suite"

## Edge Cases

| Scenario | Behavior |
|----------|----------|
| CHANGELOG.md exists | Error: "CHANGELOG.md already exists. This skill is for first-time changelog creation only." |
| Not a git repository | Error: "This skill requires a git repository for context gathering." |
| No main or master branch | Error: "No main or master branch found. Please create a default branch first." |
| README.md not found | Proceed with commits + directory structure analysis only |
| No commits on main/master | Use directory structure + notify: "No commit history found. Created minimal CHANGELOG.md based on project structure. Please edit manually to add entries." |
| Empty repository (no files) | Notify: "Empty repository detected. Created template CHANGELOG.md with no features. Please edit manually." |
| 0 entries extracted | Create the template and report that no changes could be verified. |
| 1-2 entries extracted | Include all + notify: "Limited entries detected. You may want to manually edit CHANGELOG.md to add more details." |
| More than 10 entries | Include all distinct changes and preserve each verified PR link. |

## Complete Workflow Example

**Scenario:** Project with README, 150 commits, and typical web app structure

1. **Validation:**
   ```bash
   git rev-parse --git-dir
   # ✓ Valid git repo

   [ -f CHANGELOG.md ]
   # ✓ Does not exist, can proceed
   ```

2. **Branch detection:**
   ```bash
   git symbolic-ref refs/remotes/origin/HEAD
   # refs/remotes/origin/main
   # ✓ Using 'main' branch
   ```

3. **README analysis:**
   - Found `## Features` section with 6 items:
     - User authentication and authorization
     - RESTful API with OpenAPI docs
     - PostgreSQL database
     - React frontend
     - Docker deployment
     - CI/CD with GitHub Actions

4. **Group the 150 first-parent commits by topic.** These groups illustrate how related commits fit together.

     - Authentication (8 commits) → "Authentication system with JWT and OAuth"
     - API (15 commits) → "RESTful API with OpenAPI documentation"
     - Database (6 commits) → "PostgreSQL database with Prisma ORM"
     - Frontend (10 commits) → "React-based web interface with Material-UI"
     - Testing (3 commits) → "Comprehensive test suite with Jest and Cypress"
     - Deployment (5 commits) → "Docker containerization and Kubernetes deployment"
     - CI/CD (4 commits) → "CI/CD pipeline with GitHub Actions"
     - WebSocket (3 commits) → "Real-time notifications via WebSocket"
     - Monitoring (2 commits) → "Application monitoring with Prometheus"

5. **Directory structure:**
   ```
   api/      → Backend API
   web/      → Frontend
   docker/   → Container support
   k8s/      → Kubernetes configs
   db/       → Database migrations
   ```

6. **Combine sources and verify coverage.** The project has 12 distinct changes.

      1. Authentication system with JWT and OAuth
      2. RESTful API with OpenAPI documentation
      3. PostgreSQL database with Prisma ORM
      4. React-based web interface with Material-UI
      5. Real-time notifications via WebSocket
      6. Docker containerization and Kubernetes deployment
      7. CI/CD pipeline with GitHub Actions
      8. Comprehensive test suite with Jest and Cypress
      9. Application monitoring with Prometheus
      10. Major internal permissions refactor (Misc)
      11. Email notification system
      12. API rate limiting

7. **Resolve PR links and write CHANGELOG.md** with all entries split between `### Added` and `### Misc`. In this example nine entries have a verified PR and three have no reliable match.

8. **User notification:**
   ```
   ✓ Created CHANGELOG.md with 12 entries under [Unreleased]
     - 9 entries linked to merged PRs, 3 unlinked

   Next steps:
     - Review CHANGELOG.md and add any missing important features
     - Commit: git add CHANGELOG.md && git commit -m "docs: add initial changelog"
     - When ready to release, move [Unreleased] items to a versioned section (e.g., [0.1.0])
   ```
