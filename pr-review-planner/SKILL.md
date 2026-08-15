---
name: pr-review-planner
description: Reads reviewer comments from a GitHub PR (URL, owner/repo#N, or bare number) and produces a structured plan to address every comment. Use whenever the user asks to "plan PR changes", "address review feedback", or "fix PR comments".
argument-hint: "<github-pr-url | owner/repo#123 | 123>"
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
disable-model-invocation: false
---

You are given a GitHub PR reference as `$ARGUMENTS`. Produce a written plan
addressing every reviewer comment. Do NOT modify code yet — your output is
a plan the user will approve.

## Step 1 — Parse the input

Accept any of:
- `https://github.com/<owner>/<repo>/pull/<n>`
- `<owner>/<repo>#<n>`
- `<n>` (use current repo from `gh repo view --json nameWithOwner -q .nameWithOwner`)

Store `OWNER`, `REPO`, `NUMBER`. If parsing fails, stop and ask the user.

## Step 2 — Preflight & system status (log every check)

Run each command and echo its output into the transcript so the user can
audit the access path. Stop on the first failure.

1. `command -v gh` — confirm CLI is installed
2. `gh auth status` — confirm authenticated; capture the `Logged in to github.com as <user>` line and the token scopes
3. `gh api repos/<OWNER>/<REPO>` — confirm repo is visible to the token
4. `gh pr view <OWNER>/<REPO>#<NUMBER> --json url,number,title,state,author,headRefName,baseRefName` — confirm PR exists and is readable

If step 4 fails with HTTP 404/403, report:
  > ACCESS_DENIED: The authenticated user `<user>` cannot read PR `<ref>`.
  > Auth scopes observed: `<scopes>`.
  > Likely causes: (a) token lacks `repo` scope, (b) PR is in a private org
  > the token cannot see, (c) SAML/SSO not authorized for that org.

## Step 3 — Collect all three comment streams

Run in parallel where possible:

- General comments:
  `gh pr view <OWNER>/<REPO>#<NUMBER> --json comments`
- Inline review comments:
  `gh api repos/<OWNER>/<REPO>/pulls/<NUMBER>/comments --paginate`
- Reviews (state + body):
  `gh api repos/<OWNER>/<REPO>/pulls/<NUMBER>/reviews --paginate`

For inline comments also fetch the diff hunk via the `pull_request_url` +
`path` + `line` so you can show context. Use `--jq` to keep payload size
sane, e.g.:

  `gh api .../comments --jq '.[] | {id, user: .user.login, path, line, body, in_reply_to_id, original_line, commit_id}'`

## Step 4 — Normalize & classify

Build an in-memory list of comment records. For each record:

- De-duplicate by `(path, line, normalized_body)` where `normalized_body`
  strips whitespace and lowercases the first 60 chars.
- Skip comments whose thread is marked `resolved` (check via
  `gh api graphql` with `PullRequestReviewThread.resolved` if needed).
- Classify as: `blocking | bug | design | nit | question | outdated`.
  Use the parent review's `state` (`REQUEST_CHANGES` → blocking) as a hint.

## Step 5 — Locate in the working tree

For each comment with a `path`, run `git ls-files <path>` to confirm the
file exists in the current checkout. If the branch in the PR is not the
current HEAD, warn the user and suggest:
  `git fetch origin pull/<NUMBER>/head:pr-<NUMBER> && git checkout pr-<NUMBER>`

## Step 6 — Write the plan

Create `pr-<NUMBER>-review-plan.md` in the repo root (or `--output` if the
user specified one). Structure:

```
# Plan for PR #<NUMBER>: <title>
- Author: <author>, base: <baseRef> ← head: <headRef>
- Auth context: user=<gh user>, scopes=<scopes>
- Total comments: <N> (blocking: <b>, nit: <n>, …)

## Blocking issues
### [B1] <path>:<line> — <reviewer>
> <quote>
**Plan:** <concrete change>
**Files touched:** <list>
**Effort:** S/M/L   **Risk:** low/med/high

## Bugs
…
## Design feedback
…
## Nits (batch these)
…
## Open questions for the reviewer
- Q1: …

## Recommended order of operations
1. <step>
2. <step>
```

## Step 7 — Report back

Print a one-paragraph summary to the chat including:
- counts per category
- the path to the written plan file
- any access warnings from Step 2
- the suggested git checkout command if HEAD ≠ PR head

Then STOP. Ask the user whether to proceed to implementation.
```
