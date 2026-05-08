---
name: prep-pr
description: One-shot "prep it" — split a dirty working tree into logically grouped commits and prepare a senior-engineer-quality PR description using the repo's PR template, without pushing or opening the PR. Use when the user says "prep it", "prep this", "prep-pr", "/prep-pr", "commit and draft a PR description", "wrap this up but don't push", "turn these changes into commits and a description", "get this ready for a PR", or finishes a feature with many changed files and wants commits + a ready PR body to review locally before pushing. Skip for — single-file copy tweaks, work the user has already committed (just draft a description), branches with an open PR (use `gh pr edit`), amend/fixup workflows, force-push requests.
---

# prep-pr

Take a dirty working tree to grouped commits and a merge-ready PR description in one pass — without pushing or opening the PR. The user reviews locally, then pushes and opens the PR themselves.

A reviewer should understand the change in under a minute. Granularity is judgment; safety is mechanical. **When confidence drops, reduce granularity rather than fabricate intent.**

---

## When NOT to run

- Working tree is clean and the user only wants a description → skip the commit phases; go straight to Phase 5 (synthesis).
- Fewer than ~3 changed files with one obvious purpose → one commit + a short description is faster.
- Branch already has an open PR → use `gh pr edit`.
- User asked to amend, squash, force-push, or actually push/open the PR → different workflow.

---

## Workflow

### Phase 1 — Inventory (parallel)

Run your reflexive checks (`git status`, `git diff`, current branch, recent `git log` for message style) **plus** these non-obvious ones in one batch:

```
gh repo view --json defaultBranchRef -q .defaultBranchRef.name   # base branch (do NOT assume main)
git rev-parse --abbrev-ref --symbolic-full-name @{u} 2>/dev/null # has upstream? (informational only — we will not push)
```

**Exit conditions:**
- You know every changed file and its status (M/A/D/R/??).
- You know the repo's commit-message convention.
- You know the base branch (do **not** assume `main`).

If `git status` shows already-staged files: ask before `git reset`. Don't silently undo the user's staging.

### Phase 2 — Risk scan

Before grouping, scan paths and diffs for risky areas. Note any of these — they will surface in the PR description's `# Highlights` section:

- `auth`, `session`, `login`, `password`, `token`, `oauth`, `permission`, `rbac`
- `payment`, `billing`, `stripe`, `subscription`, `invoice`, `charge`
- `migration`, `schema`, `drizzle`, `prisma`, `alembic`, raw SQL changes
- `.env`, secrets, key material, credential handling
- Public API surface: route handlers, exported library entry points, server functions
- Anything > 400 lines changed in one file (potential rewrite, deserves a callout)

This is a flag, not a block. Note what was touched and why a reviewer should look closely.

### Phase 3 — Group

Draw group boundaries by relatedness signals: shared module, feature slice, test+impl, rename+edit, config+consumer. **Do not split** when ≤3 changed files with one obvious purpose — group is trivially "one commit".

Produce a draft grouping as a numbered list:

```
Group N — <one-line theme>
  Files:
    path/to/file.ts
    path/to/file.test.ts
  Rationale: <why these belong together>
  Depends on: Group <M> | none
  Risk flags: <auth/payment/migration/none>
```

**Show the grouping to the user and wait for approval before staging anything.** This is the only judgment-heavy step; do not skip the checkpoint.

If confidence on a boundary is low → **merge groups, don't split harder**. One coarser commit beats two commits that imply a story that isn't there.

### Phase 4 — Order & commit

Topological sort by `Depends on`. Tie-breakers in order: schema → shared types → backend → frontend → tests-with-their-layer → chore/format last.

Each commit must be buildable in isolation. If reordering would break that, merge the two groups.

For each group, run these as **separate shell calls** (not chained — most agent harnesses' safety checks can interrupt a chained command mid-sequence, leaving stage state ambiguous):

1. `git reset` (clears prior staging from this run).
2. `git add -- <exact paths>` (never `git add -A` / `git add .`).
3. `git status` — verify only intended files are staged.
4. `git diff --cached --stat` — sanity-check size.
5. Compose message in repo's style (from Phase 1 `git log` sample). One-line subject; body only when *why* is non-obvious.
6. Commit with HEREDOC:
   ```
   git commit -m "$(cat <<'EOF'
   <subject>

   <optional body>
   EOF
   )"
   ```
7. `git status` — confirm tree shrank by exactly that group.

If a hook fails: do **not** `--no-verify`, do **not** `--amend`. Fix it, re-stage, new commit.

### Phase 5 — PR description synthesis

Synthesize from the **cumulative diff** (`git diff <base>...HEAD` — three dots), not the last commit.

**Title** — ≤70 chars, imperative, no trailing period, no issue numbers unless the user added them. For 1-commit branches use the subject verbatim. For multi-commit, synthesize.

**Body** — use this exact template, in this order. Keep only the sections that apply; delete `# Highlights` and `# Screenshots` when they don't add value (instructions below).

```
# Type of change

- <one of: Bugfix | Feature | Code style changes (formatting, linter change) | Refactoring or optimization (no functional changes, better code structure and/or performance) | Deletion (unused code or feature) | Tests | Other>

# Context

<2–6 sentences. Why the change exists, what problem it solves, and — for a bugfix — what the bug was and why this is the right fix. Stay high-level: no code snippets unless the change introduces a new pattern the whole codebase should follow. If a Sentry link is available, include it.>

# Highlights

<Bulleted list of files or parts of the change the reviewer should pay close attention to. Use this to surface the Phase 2 risk flags (auth/payment/migration/large rewrite/etc.). Delete the entire section, including the heading, if the change should be reviewed as a whole.>

# Screenshots

<Include screenshots if the change is visual. Delete the entire section, including the heading, otherwise — never leave the heading with a placeholder underneath. When the change is visual, include the side-by-side table scaffold below for the user to fill in (or trim columns/rows as needed):>

<table>
  <tr>
    <th>
      Header 1
    </th>
    <th>
      Header 2
    </th>
  </tr>
  <tr>
    <td>
      <img src="" width="300"/>
    </td>
    <td>
      <img src="" width="300"/>
    </td>
  </tr>
</table>
```

Rules for filling the template:

- **Type of change** — pick exactly one bullet from the list above based on the dominant change type. Drop the other bullets; do not leave them as a checklist.
- **Context** — high-level only. Reviewers read the diff for code; the description is for *why* and *what to look at*. No code snippets for routine changes.
- **No hard-wrapping inside paragraphs.** Each paragraph in `# Context` (and any prose in `# Highlights`) must be a single unbroken line — no soft wraps at 80 / 100 columns. GitHub Flavored Markdown renders mid-paragraph newlines as line breaks, so a hard-wrapped paragraph pastes into the PR field with visible jagged breaks. Use blank lines only to separate paragraphs. Bullet items are one line each (wrap to a new bullet, not a continuation line).
- **Highlights** — populate from Phase 2 risk flags and any group whose review needs framing (e.g. "the migration in Group 2 backfills column X non-transactionally — verify on staging first"). If there are no flags and no group needs framing, delete the section entirely.
- **Screenshots** — if any changed path looks visual (templates, components, CSS), keep the section and include the `<table>` scaffold above with empty `src=""` attributes and placeholder `Header 1` / `Header 2` labels for the user to fill in. Adjust the number of columns/rows to match what's worth showing (e.g. before/after, mobile/desktop). If nothing in the diff is visual, delete the section entirely.

### Phase 6 — Present (final output)

Print the metadata as plain text, then the title and the body each in **their own fenced code block** so GitHub's UI shows a copy-to-clipboard button on each:

`````
Base:    <base-branch>
Branch:  <current-branch>     (not pushed)

Title:

```
<title>
```

Body:

```markdown
<body>
```
`````

Both the title and the body must each sit inside their own fence — not inline, not indented under their label. The user copies each fence's contents into the matching GitHub field.

**Whitespace rule:** inside the body fence, every paragraph is a single unwrapped line, with blank lines only between paragraphs. Do not hard-wrap prose at 80 / 100 columns — GitHub will render those soft wraps as visible line breaks when pasted.

Then stop. Do **not** push. Do **not** run `gh pr create`. Do **not** offer to do either unless the user asks — the whole point of this skill is to leave that step to them.

If the user follows up with "ship it" / "push it" / "open the PR" — push with `git push -u origin HEAD` and open with `gh pr create`. This skill's job is done at the end of Phase 6.

---

## NEVER

- **NEVER push or open the PR**
  **Instead:** Stop after Phase 6. The user pushes and opens the PR themselves.
  **Why:** This skill exists specifically so the user can review the commit split and the PR body locally before anything fans out to reviewers, CI, or webhooks.

- **NEVER fabricate intent or split aggressively when grouping is ambiguous**
  **Instead:** Merge into a coarser group; one honest commit beats two commits that invent a story.
  **Why:** A clean-looking log that misrepresents the change is worse than a messy one — reviewers and `git bisect` both rely on commit subjects being true.

- **NEVER modify files outside the user's working tree to "tidy up" before committing**
  **Instead:** Commit only what the user already changed. If unrelated files appear staged, ask.
  **Why:** Silent edits — reformatting, lint-fixes, drive-by renames — bury the user's actual change and break their mental model of the diff.

- **NEVER hard-wrap paragraphs in the PR body**
  **Instead:** Each paragraph is one unbroken line. Separate paragraphs with blank lines. Bullets are one line per item.
  **Why:** GitHub Flavored Markdown renders mid-paragraph newlines as `<br>`. A body wrapped at 80 columns in your terminal pastes into GitHub with jagged visible breaks. The user sees those before they ever look at the diff.

- **NEVER include code snippets in the PR description for routine changes**
  **Instead:** Stay high-level. Code snippet is allowed *only* when the change introduces a new pattern the whole codebase should adopt going forward (new helper, new convention) — and then exactly one snippet, captioned "new pattern to follow".
  **Why:** Reviewers read the diff for code; the description is for *why* and *what to look at*. Snippets in the description duplicate the diff and bury the reasoning.

- **NEVER leave the full "Type of change" checklist in the body**
  **Instead:** Pick exactly one bullet matching the dominant change type and delete the rest.
  **Why:** A checklist with every option still listed signals the description was never edited.

- **NEVER leave empty `# Highlights` or `# Screenshots` sections with placeholder text**
  **Instead:** Delete the entire section, including the heading, when it doesn't apply.
  **Why:** The template tells you to delete unused sections; leaving "N/A" or "None" under a heading is noise.

- **NEVER use `Closes #N` / `Fixes #N` / `Resolves #N` unless the user explicitly said the change closes that issue**
  **Instead:** Don't reference issues at all unless the user asks. If they want a soft link, use `Might address #N — _<issue title>_`.
  **Why:** GitHub treats those keywords as closing intent regardless of surrounding prose. A wrong auto-close silently dismisses a real bug report.

- **NEVER use two-dot `git diff <base>..HEAD` for PR synthesis**
  **Instead:** Three dots: `git diff <base>...HEAD`.
  **Why:** Two-dot includes upstream changes the branch hasn't merged, polluting the diff and the resulting description.

- **NEVER `git add -A` or `git add .`**
  **Instead:** `git add -- <explicit paths>` per group.
  **Why:** Bulk-add sweeps in untracked scratch files, `.env`, editor backups, partial work — and silently merges groups you meant to keep apart.

- **NEVER skip hooks with `--no-verify`**
  **Instead:** Read the hook error, fix it, re-stage, new commit.
  **Why:** Hooks encode the team's invariants (lint, types, secret scanning). Bypassing ships unsafe code under your name.
