---
name: commit-and-pr
description: Create concise past-tense git commits and file structured pull requests. Use when the user asks to commit changes or open, create, or file a PR.
---

# Commit and PR

Use this skill whenever you create git commits or file a pull request.

## Creating commits

Before committing, inspect `git status` and `git diff` to make sure only intended changes are staged and no secrets or temporary files slip in.

Every commit message must follow these rules:

- **Maximum 5 words.**
- **Past tense** (e.g. `Added`, `Fixed`, `Removed`, `Updated`, `Simplified`).
- **No conventional commits** — never use prefixes like `feat:`, `fix:`, `chore:`, `refactor:`, or scopes like `fix(ui):`.

BAD

> ❌ feat(auth): add session refresh middleware for expired tokens
> ❌ fix: resolve sidebar scroll issue on mobile devices
> ❌ Update button styles

GOOD

> ✅ Added session refresh middleware
> ✅ Fixed mobile sidebar scroll bug
> ✅ Updated primary button styles

## Filing pull requests

Before filing, check whether a PR for the current branch already exists (`gh pr view`). Review the full diff against the base branch (usually `origin/main`) to verify the changes match the goal and contain no secrets or private details.

Keep the PR title short, human-readable, and free of conventional commit prefixes.

Always structure the PR description with these three parts in order:

### 1. Opening summary (2–3 sentences)

Start with 2–3 easy-to-understand sentences explaining what this PR is about in plain language. Focus on the goal and outcome, not an inventory of files or functions.

BAD

> ❌ Refactored `AccountFilter.svelte`, removed `legacyFilterStore`, and updated `loadTransactions` in `+page.server.ts` to accept an optional `accountIds` array parameter.

GOOD

> ✅ You can now filter transactions by multiple accounts at once instead of picking one at a time. Previously, switching between accounts reset your active search and date range. This makes it much easier to compare spending across accounts.

### 2. User-facing changes

Add a `## User-facing changes` section that clearly describes what changes for the user.

- **Always include before and after screenshots** for any visual or UI change (e.g. in a side-by-side table).
- If a change has no visual or user-facing effect (purely internal refactor, CI, or backend plumbing), state that explicitly.

```markdown
## User-facing changes

- Added a multi-select account picker to the transactions toolbar.
- Preserved active search and date filters when switching accounts.

| Before | After |
|---|---|
| ![Before](before.png) | ![After](after.png) |
```

### 3. Code changes

Add a `## Code changes` section that highlights the most important code changes. For each key change, include a short description and a fenced `diff` block showing the relevant change.

````markdown
## Code changes

Switched the transaction loader from a single `accountId` to an `accountIds` list so multiple accounts can be queried together:

```diff
-export async function loadTransactions(accountId?: string) {
-  return db.query.transactions.findMany({
-    where: accountId ? eq(transactions.accountId, accountId) : undefined,
-  });
+export async function loadTransactions(accountIds: string[] = []) {
+  return db.query.transactions.findMany({
+    where: accountIds.length ? inArray(transactions.accountId, accountIds) : undefined,
+  });
 }
```
````

## Submitting the PR

Push the branch if needed and open a real PR (not a draft unless the user asks for one) using `gh pr create`. If `gh pr create` fails due to GraphQL rate limits, fall back to REST:

```bash
gh api repos/<owner>/<repo>/pulls -f title="..." -f head="..." -f base="..." -F body=@<file>
```
