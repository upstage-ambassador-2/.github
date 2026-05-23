# PR and Issue Conventions

This document defines shared PR and issue conventions for
`upstage-ambassador-2` repositories.

## Principles

- PRs are opened as ready for review by default. Use Draft only when the work is
  not ready for review.
- PR and issue titles use the same format.
- Titles should communicate the change type and scope briefly.
- Bodies should include enough context for reviewers and assignees to act.
- Every PR and issue must have an assignee and at least one label.

## Title Format

Use Conventional Commit style:

```text
type(scope): summary
```

- `type`: change category
- `scope`: affected area. Optional, but recommended.
- `summary`: short English summary starting with lowercase. Do not end with a
  period.

Examples:

```text
feat(auth): add Google login callback handling
fix(api): align history response parsing
docs: add PR and issue conventions
chore(deps): update Next.js patch version
```

## Types

- `feat`: user-facing feature or improvement
- `fix`: bug fix
- `docs`: documentation-only change
- `design`: UI design, layout, or style change
- `refactor`: code structure change without behavior change
- `test`: test addition or update
- `chore`: build, config, dependency, or maintenance work
- `ci`: CI workflow or configuration change
- `question`: issue that asks for clarification, investigation, or a decision

## Assignees And Labels

Set assignees and labels as GitHub metadata, not only in the body.

Assignee rules:

- The PR assignee is usually the PR author.
- The issue assignee is the person responsible for the next action.
- If ownership is unclear, assign the repository maintainer doing triage.
- A PR or issue without an assignee is not considered fully filed.

Label rules:

- Every PR and issue must have at least one type label.
- Add supporting labels when they help triage.
- A PR or issue without labels is not considered fully filed.

Default type label mapping:

- `bug`: `fix(...)` or malfunction reports
- `enhancement`: `feat(...)`, `design(...)`, `refactor(...)`, or feature
  improvements
- `documentation`: `docs(...)` or documentation work
- `question`: issues that need an answer or decision

Supporting labels:

- `help wanted`: needs external help or extra discussion
- `good first issue`: suitable for a new contributor
- `duplicate`, `invalid`, `wontfix`: triage result labels only

## PR Body

Include:

```markdown
## Summary
- Summarize what changed.

## Impact
- Describe user, developer, or operational impact.

## Validation
- List commands or manual checks that were run.
```

For bug fixes, include root cause when possible:

```markdown
## Root Cause
- Explain why the issue happened.
```

If validation was not run, state that explicitly:

```markdown
## Validation
- Not run: reason
```

## Issue Body

Bug reports should prioritize reproducible information. Feature requests should
prioritize goal, scope, and acceptance criteria.

## Draft PRs

Use Draft PR only when:

- CI or build is expected to fail.
- Major implementation work is still missing.
- The PR exists only to share direction and is not merge-ready.

Mark the PR ready for review as soon as it is reviewable.
