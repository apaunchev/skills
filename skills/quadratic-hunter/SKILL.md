---
name: quadratic-hunter
description: Scan a JS/TS(X) codebase for accidental O(n^2) (or worse) complexity hotspots and propose refactors that preserve behavior. Use when the user asks to "find slow code", "find n^2", "audit for performance", "find quadratic complexity", or after shipping features that touch list-processing code. Skip for one-off scripts and code that provably handles small bounded inputs.
---

# Quadratic Hunter

Static, pattern-based audit for JavaScript and TypeScript (including JSX/TSX) codebases. Surfaces the kind of hidden O(n^2) complexity Aral Roca describes in [The O(n^2) bug that looked like clean code](https://dev.to/aralroca/the-on2-bug-that-looked-like-clean-code-3556) — code that reads as clean, functional, idiomatic, and behaves fine in dev with a 10-row fixture, then times out in prod when the dataset hits a real shape.

This skill does **not** profile, instrument, or run code. It greps for known-dangerous patterns, then reads each hit in context to confirm it is real and to draft a refactor that keeps semantics identical.

## When to use

- User asks to "find slow code", "find n^2 / quadratic", "audit performance", "find hot loops", "look for nested loops on arrays".
- After shipping a feature that joins, deduplicates, flattens, or filters lists — the canonical breeding ground.
- Before scaling a feature from internal beta to real traffic.
- During PR review on code that touches list processing.

## When to skip

- One-off scripts, migrations, or code that provably handles bounded inputs (`< ~100` items, with that bound enforced upstream).
- Hot paths the user has already profiled and accepted.
- Pure UI markup with no data transformation.
- Test files unless the user asks — slow tests are annoying but rarely production incidents.

## Workflow

### 1. Discover

Run the ripgrep recipes from [references/PATTERNS.md](references/PATTERNS.md). Default scope is the repo root the user is in; if they passed a path or glob, use that. Always exclude `node_modules`, `dist`, `build`, `.next`, `coverage`, `out`, `.turbo`, `.cache`, `*.min.js`, `*.bundle.js`, and snapshot files.

Each recipe in PATTERNS.md targets one named pattern. Run them and collect raw `file:line` hits per pattern.

If the user says "scan only changed files", replace the file walk with `git diff --name-only <base>...HEAD -- '*.js' '*.jsx' '*.ts' '*.tsx' '*.mjs' '*.cjs'` and feed that list into ripgrep with `-f` or by passing paths.

### 2. Confirm in context

A grep hit is a suspect, not a verdict. For each hit:

1. Read ~40 lines of surrounding context (the enclosing function, ideally).
2. Drop the hit if any of these holds:
   - The outer collection is a small, bounded literal (e.g. an enum of 4 statuses).
   - The "inner lookup" is already on a `Map`, `Set`, plain object dictionary, or `Record` — `.has` / `.get` / `o[k]` is O(1).
   - The inner call is on a different, constant-size array (e.g. `KNOWN_ROLES.includes(role)` where `KNOWN_ROLES` has 5 entries).
   - The function is unreachable / dead code (rare; only drop if obvious).
3. For each surviving hit, record:
   - `file:line`
   - pattern name (from PATTERNS.md)
   - estimated complexity — `O(n^2)`, `O(n*m)`, `O(n^3)`, `O(n^2)` space, latency `O(n)` round-trips, etc. Be honest: if the outer is `n` and the inner is `m`, say `O(n*m)`, not `O(n^2)`.
   - one-sentence reason it is real (what unbounded input feeds it).
   - which refactor template from [references/REFACTORS.md](references/REFACTORS.md) applies.

### 3. Rank

Order by likely production blast radius:

1. **High** — array-on-array joins of unbounded user/tenant/customer data (the article's flagship case).
2. **High** — recursive tree flattens with `[...acc, ...x]` on user-shaped trees (comments, folders, org charts).
3. **Medium** — `findIndex`-based dedupe; `.includes` / `.indexOf` on arrays inside iteration.
4. **Medium** — N+1 awaits over user-sized lists.
5. **Low** — `.sort()` inside iteration on small arrays; dictionary double-walks; string concat in loops.

Tie-break by file path: production code over tests; library/entry code over leaf utilities. Lower-risk hits still belong on the list — they just sit at the bottom.

### 4. Present

Print a numbered list. One line per item:

```
1. src/users/roles.ts:42 — nested .find in .map — O(n*m) — fix: build permMap (Map<userId, role>) before .map
2. src/comments/flatten.ts:18 — spread-in-reduce flatten — O(n^2) space+time — fix: comments.flat(Infinity) or iterative stack
3. ...
```

Then ask: "Which would you like to fix? (numbers, ranges, 'all', or 'none')".

Do not start editing yet. Wait for the user.

### 5. Apply

For each accepted item, in order:

1. Show the before/after diff inline (a few lines either side, not the whole file).
2. State the **preserved invariants** — what the refactor still guarantees (first-match-wins, ordering, nullish handling) — and any **changed invariants** if applicable. If you cannot match a semantic, say so and stop; do not silently change behavior.
3. Apply the change as a single, isolated edit (one edit per item). Do not bundle multiple fixes into the same edit, even in the same file — the user wants to be able to review and revert each independently.
4. Move to the next item.

If a fix would require changes in multiple files (e.g. moving a Map construction up to a parent component), surface that explicitly before editing and confirm with the user.

### 6. Verify

When all accepted items are applied:

- If `package.json` has a `scripts.test` entry, suggest running it. Do not run it unprompted.
- If TypeScript: suggest `tsc --noEmit` (or the project's typecheck script) — Map-based refactors sometimes shake out latent type errors that the array-based code hid behind `?.`.
- Remind the user that this skill does not profile. If a hit was ranked High, recommend they re-run with production-shaped data before declaring victory.

## Guardrails

- **Never propose a fix without reading the function.** A grep hit alone is not enough context to refactor.
- **Preserve `.find` vs `.filter` semantics.** `find` returns the first match — refactor to `Map<key, value>`. `filter` returns all — refactor to `Map<key, value[]>` (group-by). Don't conflate.
- **Preserve nullish handling.** `match?.role ?? 'viewer'` becomes `permMap.get(id) ?? 'viewer'`. Don't drop `??` defaults; don't replace them with `||` (different behavior on `0` / `''` / `false`).
- **No new dependencies.** Use built-in `Map`, `Set`, `Array.prototype.flat`, `Object.groupBy` (only if `tsconfig.json` `target` / `lib` supports it — otherwise hand-roll the group-by).
- **React: respect render boundaries.** A `Map` built at the top of a function component rebuilds every render — wrap in `useMemo` keyed on the source array, or hoist the map construction outside the component if the source is module-level. A "fix" that makes every render slower is a regression.
- **Do not edit generated files.** Skip `*.min.js`, `*.bundle.js`, `dist/`, `build/`, `.next/`, `coverage/`, `out/`, vendored copies, and anything with a banner comment indicating generated output.
- **Do not chase microoptimizations.** A `.find` over a 4-element constant array is fine. The point is unbounded input meeting nested iteration.

## Reference guides

| Guide | Contents |
|---|---|
| [PATTERNS.md](references/PATTERNS.md) | Catalog of dangerous patterns with ripgrep recipes and false-positive notes. |
| [REFACTORS.md](references/REFACTORS.md) | Before/after refactor templates with preserved-invariant notes. |
