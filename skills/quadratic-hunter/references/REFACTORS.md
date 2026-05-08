# Refactors

For each pattern in [PATTERNS.md](PATTERNS.md): a before/after pair, the **preserved invariants** (what callers can still rely on), and the **changed invariants** (what callers must verify). When in doubt, surface the changed invariants to the user before applying the Edit.

---

## Nested .find → Map lookup

**Use when.** The inner call is `.find(p => p.<key> === outer.<key>)` and returns the *first* match (or `undefined`).

**Before**

```js
const results = users.map(user => {
  const match = permissions.find(p => p.userId === user.id);
  return { ...user, role: match?.role ?? 'viewer' };
});
```

**After**

```js
const permByUserId = new Map(permissions.map(p => [p.userId, p]));
const results = users.map(user => {
  const match = permByUserId.get(user.id);
  return { ...user, role: match?.role ?? 'viewer' };
});
```

If only one field is needed, store that field directly:

```js
const roleByUserId = new Map(permissions.map(p => [p.userId, p.role]));
const results = users.map(user => ({
  ...user,
  role: roleByUserId.get(user.id) ?? 'viewer',
}));
```

**Preserved.** First-match-wins (Map's `set` keeps the *last* set value, which matches `.find`'s *first* match only if `permissions` has unique `userId`s. If duplicates are possible and the original code returned the first one, build the map in reverse: `[...permissions].reverse()` before `new Map(...)`, or guard with `if (!map.has(p.userId)) map.set(...)`).

**Changed.** If `permissions` had duplicate `userId`s and the original `.find` returned the first one, the naïve Map construction returns the last. Always check for the duplicate case in the source data before applying.

---

## Nested .filter → Map of arrays (group-by)

**Use when.** The inner call is `.filter(...)` and returns *all* matches.

**Before**

```js
const result = users.map(user => ({
  ...user,
  tickets: tickets.filter(t => t.userId === user.id),
}));
```

**After (manual group-by, broadly compatible)**

```js
const ticketsByUserId = new Map();
for (const t of tickets) {
  const arr = ticketsByUserId.get(t.userId);
  if (arr) arr.push(t);
  else ticketsByUserId.set(t.userId, [t]);
}
const result = users.map(user => ({
  ...user,
  tickets: ticketsByUserId.get(user.id) ?? [],
}));
```

**After (modern, only if `Object.groupBy` is in the project's lib target — ES2024+)**

```js
const ticketsByUserId = Object.groupBy(tickets, t => t.userId);
const result = users.map(user => ({
  ...user,
  tickets: ticketsByUserId[user.id] ?? [],
}));
```

**Preserved.** Order of tickets within each user is the original `tickets` array order — same as `.filter` would have given.

**Changed.** Empty groups: `.filter` always returns `[]`; the Map version returns `[]` via the `?? []` fallback. Make sure that fallback is in place; it's easy to forget.

---

## Array-as-Set → Set membership

**Before**

```js
const seen = [];
const unique = [];
for (const x of items) {
  if (!seen.includes(x.id)) {
    seen.push(x.id);
    unique.push(x);
  }
}
```

**After**

```js
const seen = new Set();
const unique = [];
for (const x of items) {
  if (!seen.has(x.id)) {
    seen.add(x.id);
    unique.push(x);
  }
}
```

**Preserved.** Ordering of `unique` (insertion order); first-occurrence wins.

**Changed.** Nothing observable. Beware: if the original code relied on `seen` being an array (e.g. logging, JSON.stringify), the consumer needs `[...seen]`.

---

## findIndex dedupe → Map/Set keyed dedupe

**Before (dedupe by identity)**

```js
const unique = items.filter((x, i, a) => a.indexOf(x) === i);
```

**After**

```js
const unique = [...new Set(items)];
```

**Before (dedupe by key)**

```js
const unique = items.filter((x, i, a) => a.findIndex(y => y.id === x.id) === i);
```

**After**

```js
const seen = new Set();
const unique = [];
for (const x of items) {
  if (!seen.has(x.id)) {
    seen.add(x.id);
    unique.push(x);
  }
}
```

**Preserved.** First-occurrence wins; insertion order.

**Changed.** None.

---

## Spread-in-reduce → flat / push

**Before**

```js
const flat = chunks.reduce((acc, x) => [...acc, ...x], []);
```

**After (preferred when input is array-of-arrays)**

```js
const flat = chunks.flat();
```

**After (when each `x` is itself a computed array)**

```js
const flat = [];
for (const x of chunks) flat.push(...x);
// or, for very large x where ...x risks the call-stack arg limit:
for (const x of chunks) for (const y of x) flat.push(y);
```

**Preserved.** Order; element identity.

**Changed.** None.

---

## Object-spread reduce → Map / mutate accumulator

**Before**

```js
const byId = items.reduce((acc, x) => ({ ...acc, [x.id]: x }), {});
```

**After (Map — best when downstream uses keyed lookup)**

```js
const byId = new Map(items.map(x => [x.id, x]));
```

**After (object — when callers expect a plain object / JSON shape)**

```js
const byId = {};
for (const x of items) byId[x.id] = x;
// or:
const byId = Object.fromEntries(items.map(x => [x.id, x]));
```

**Preserved.** Last-write-wins on duplicate keys (matches the original spread behavior).

**Changed.** `Map` and plain objects iterate keys differently (Map preserves insertion order strictly; plain objects mostly do for string keys, but integer-string keys sort numerically). If the consumer iterates the result, prefer `Map` or document the choice.

---

## Recursive flatten → iterative stack

**Before**

```js
function flatten(node) {
  return [node, ...node.children.flatMap(flatten)];
}
const all = flatten(root);
```

**After (iterative DFS, preserves pre-order)**

```js
function flatten(root) {
  const out = [];
  const stack = [root];
  while (stack.length) {
    const node = stack.pop();
    out.push(node);
    // push children in reverse so leftmost is processed first
    for (let i = node.children.length - 1; i >= 0; i--) {
      stack.push(node.children[i]);
    }
  }
  return out;
}
```

**Preserved.** Pre-order traversal (same as the recursive version).

**Changed.** No call-stack depth limit. If the original was BFS (queue, not stack), use a queue instead — read the original carefully.

---

## Sort inside iteration → sort once, then index

**Before**

```js
const top = users.map(u => u.scores.sort((a, b) => b - a)[0]);
```

**After (sort each row's small array — but don't mutate)**

```js
const top = users.map(u => {
  let best = -Infinity;
  for (const s of u.scores) if (s > best) best = s;
  return best;
});
```

**Before (sorting the same outer array per row — wasteful)**

```js
const ranked = items.map(i => ({ ...i, rank: candidates.sort(byScore).findIndex(c => c.id === i.bestId) }));
```

**After**

```js
const sortedCandidates = [...candidates].sort(byScore);
const indexById = new Map(sortedCandidates.map((c, i) => [c.id, i]));
const ranked = items.map(i => ({ ...i, rank: indexById.get(i.bestId) ?? -1 }));
```

**Preserved.** Result values; rank ordering.

**Changed.** The original `.sort()` mutates `candidates` — switching to `[...candidates].sort()` is a *bug fix* on top of the perf fix. Mention this to the user; some callers may depend on the side effect.

---

## Dictionary join → indexed lookup

**Before**

```js
Object.keys(obj).forEach(k => {
  Object.keys(obj).forEach(k2 => {
    if (obj[k].linkedTo === k2) link(obj[k], obj[k2]);
  });
});
```

**After**

```js
// `obj` is itself an O(1) lookup by key — no inner loop needed.
for (const k of Object.keys(obj)) {
  const target = obj[obj[k].linkedTo];
  if (target) link(obj[k], target);
}
```

**Preserved.** Result of `link` calls; iteration order.

**Changed.** None.

---

## N+1 await → Promise.all / batch

**Before**

```js
const rows = [];
for (const id of ids) {
  rows.push(await db.fetch(id));
}
```

**After (independent fetches, parallelizable)**

```js
const rows = await Promise.all(ids.map(id => db.fetch(id)));
```

**After (batch endpoint exists)**

```js
const rows = await db.fetchMany(ids);
```

**After (rate-limited — preserve sequencing but cap concurrency)**

```js
import pLimit from 'p-limit'; // only if the project already uses it
const limit = pLimit(5);
const rows = await Promise.all(ids.map(id => limit(() => db.fetch(id))));
```

**Preserved.** The `rows` array order matches `ids` order (true for `Promise.all` — it preserves order regardless of resolution time).

**Changed.** Concurrency: original was 1, new is `n` (or `pLimit`'s cap). Verify the downstream service tolerates the new concurrency; verify there are no order-dependent side effects (writes, transactional reads). If unsure, do not apply this refactor.

---

## React per-row .find → useMemo Map

**Before**

```jsx
function UserList({ users, permissions }) {
  return users.map(u => {
    const perm = permissions.find(p => p.userId === u.id);
    return <Row key={u.id} user={u} role={perm?.role ?? 'viewer'} />;
  });
}
```

**After (component-local memo)**

```jsx
import { useMemo } from 'react';

function UserList({ users, permissions }) {
  const permByUserId = useMemo(
    () => new Map(permissions.map(p => [p.userId, p])),
    [permissions],
  );
  return users.map(u => (
    <Row key={u.id} user={u} role={permByUserId.get(u.id)?.role ?? 'viewer'} />
  ));
}
```

**After (lift the lookup if the parent already has the data and renders often)**

```jsx
// in the parent
const permByUserId = useMemo(
  () => new Map(permissions.map(p => [p.userId, p])),
  [permissions],
);
return <UserList users={users} permByUserId={permByUserId} />;
```

**Preserved.** Render output, given the same `users` and `permissions`.

**Changed.** `permissions` is now a dep of a `useMemo`. If `permissions` is reconstructed every parent render (common when it comes from `someApi.permissions || []`), the memo never hits — fix the parent first or stabilize with `useMemo` upstream. **A "fix" that rebuilds the Map every render is not a fix.**

**Anti-fix to avoid.**

```jsx
// DO NOT do this — the Map rebuilds every render.
function UserList({ users, permissions }) {
  const permByUserId = new Map(permissions.map(p => [p.userId, p])); // ← per-render allocation
  // ...
}
```

This makes every render do the same O(n+m) work, which is *better* than O(n*m) but still wasteful and easy to "fix once, regress later". Always wrap in `useMemo`, or hoist if `permissions` is module-level.

---

## Recursive tree traversal → pre-built children Map

**Use when.** A recursive function calls `.filter()` / `.find()` on the full node collection on each invocation to find the children of the current node.

**Before**

```js
function buildTree(node) {
    const children = allNodes.filter(n => n.parentId === node.id);
    return {
        ...node,
        children: children.map(child => buildTree(child)),
    };
}
const tree = buildTree(root);
```

**After**

```js
const childrenByParentId = new Map();
for (const n of allNodes) {
    const arr = childrenByParentId.get(n.parentId);
    if (arr) arr.push(n);
    else childrenByParentId.set(n.parentId, [n]);
}

function buildTree(node) {
    const children = childrenByParentId.get(node.id) ?? [];
    return {
        ...node,
        children: children.map(child => buildTree(child)),
    };
}
const tree = buildTree(root);
```

**Preserved.** Tree structure; child ordering within each level follows the original `allNodes` array order — same as `.filter` would have given.

**Changed.** Nothing observable. `childrenByParentId` is built in the same scope as the recursive function, so it must be accessible there. If `buildTree` is an inner function (closure), the Map can be declared in the enclosing scope alongside it.

---

## String concat → join

**Before**

```js
let out = '';
for (const chunk of chunks) out += chunk;
```

**After**

```js
const out = chunks.join('');
```

**Preserved.** Result string.

**Changed.** None.

---

## How to write the "preserved / changed" note

When applying a refactor, surface to the user:

1. **What stays the same** — name 1–2 invariants you verified (ordering, first-match-wins, nullish defaults).
2. **What might change** — duplicate-key behavior, mutation side effects, concurrency, call-stack depth.
3. **What you assumed** — e.g. "I assumed `permissions` has at most one entry per `userId`. If that's not true, this needs the dedup-on-insert variant."

If you cannot answer #1 confidently, do not apply the Edit. Stop and ask.
