# Patterns

Catalog of patterns the discovery sweep looks for. Each entry has:

- **Smell** — the shape that gets flagged.
- **Why it bites** — the complexity and the realistic input that turns it from cute into a P0.
- **Recipe** — a ripgrep command. All recipes use the same shared flags below.
- **False positives** — when the hit is fine and should be dropped during the "Confirm in context" step.
- **Fix** — which template in [REFACTORS.md](REFACTORS.md) to use.

## Shared ripgrep flags

Every recipe below assumes these flags. Build a small shell helper or paste them inline:

```bash
RG_FLAGS=(
  -n -P --no-heading
  --type-add 'js:*.{js,jsx,ts,tsx,mjs,cjs}' -t js
  --glob '!node_modules' --glob '!dist' --glob '!build'
  --glob '!.next' --glob '!coverage' --glob '!out'
  --glob '!.turbo' --glob '!.cache'
  --glob '!*.min.js' --glob '!*.bundle.js'
  --glob '!*.snap' --glob '!__snapshots__'
)
```

`-P` (PCRE) is required; the patterns below use lookahead and non-greedy quantifiers.

If `rg` is not installed, fall back to `grep -RnE` with manual `--exclude-dir` for each ignored directory. Recipes will be less precise.

---

## 1. Nested lookup in iteration (the flagship)

**Smell.** A `.find` / `.findIndex` / `.some` / `.indexOf` / `.includes` called inside the callback of `.map` / `.filter` / `.forEach` / `.reduce` — or inside a `for…of` body — where the searched array is also caller-supplied.

```js
// classic
const results = users.map(user => {
  const match = permissions.find(p => p.userId === user.id);
  return { ...user, role: match?.role ?? 'viewer' };
});
```

**Why it bites.** O(n*m). When `users` and `permissions` grow together, that is O(n^2). At 20k users it is 400M comparisons — well past one frame, often past one request timeout.

**Recipe.**

```bash
# Same-line chain: .map(...).find(...) etc — rare but worth catching
rg "${RG_FLAGS[@]}" \
  '\.(map|filter|forEach|reduce|some|every|flatMap)\([^)]*\)\s*\.\s*(find|findIndex|some|includes|indexOf)\b'

# Multi-line: the inner lookup lives inside the outer callback body.
# Match an outer iteration whose callback contains a .find/.findIndex/.includes/.indexOf/.some.
# We accept up to ~8 lines between the outer call and the inner lookup.
# NOTE: includes .every and .some as outer methods — easy to miss because they read like
# boolean checks rather than "loops", but they are O(n) outer iterations.
rg "${RG_FLAGS[@]}" -U \
  '\.(map|filter|forEach|reduce|flatMap|every|some)\(\s*(?:async\s+)?\(?[^)]*\)?\s*=>\s*\{?(?:[^{}]*\n){0,8}[^{}]*\.(find|findIndex|includes|indexOf|some)\('

# for…of with inner .find/.includes
rg "${RG_FLAGS[@]}" -U \
  'for\s*\([^)]*\bof\b[^)]*\)\s*\{(?:[^{}]*\n){0,12}[^{}]*\.(find|findIndex|includes|indexOf|some)\('
```

**False positives.**

- The inner lookup is on a constant, small literal array (`['admin','member','viewer'].includes(role)`). Skip.
- The inner lookup is on a `Set` / `Map` / object dictionary already (`roleMap.get(role)`, `bySlug[s]`). The grep cannot tell — read the file.
- The outer iteration is over a constant-size array (e.g. weekdays, months).
- The inner lookup is over the *same row* (`row.tags.includes('foo')`) — that's O(per-row tags), not nested over an outer array.

**Bounded-input caution.** "The current callers only pass small arrays" is NOT a safe reason to skip. Only skip if the bound is *structural* — enforced by a type, a constant, or a literal at the call site. A general utility function like `haveCommonElements(arr1, arr2)` that happens to be called with 9-element and 8-element arrays today can trivially be called with larger arrays tomorrow. Fix it so correctness is by construction, not by coincidence of callers.

**Fix.** [REFACTORS.md → Nested .find → Map lookup](REFACTORS.md#nested-find--map-lookup). For `.filter` semantics use the group-by variant.

---

## 2. Membership check on array (`.includes` / `.indexOf` as a Set)

**Smell.** Code uses an array as a membership set, often `seen` / `visited` / `dedup` / `excluded`.

```js
const seen = [];
for (const x of items) {
  if (!seen.includes(x.id)) { seen.push(x.id); /* ... */ }
}
```

**Why it bites.** `Array.prototype.includes` is O(n). Doing it inside the loop that grows the array is O(n^2). `Set` makes both check and insert O(1).

**Recipe.**

```bash
# Variable-named "seen-style" arrays + .includes/.indexOf
rg "${RG_FLAGS[@]}" \
  '\b(seen|visited|dedup(?:e|ed)?|excluded|already|known|processed)\b\.(includes|indexOf)\('

# Generic .includes inside any iteration body (broader; produces overlap with pattern 1)
rg "${RG_FLAGS[@]}" -U \
  '\.(map|filter|forEach|reduce|flatMap)\([^)]*\)\s*=>\s*\{?(?:[^{}]*\n){0,8}[^{}]*\.includes\('
```

**False positives.**

- Membership against a small constant array (covered above).
- The array is short and stays short by construction (e.g. CLI flags).
- It is `String.prototype.includes` on a string — different complexity, usually fine.

**Fix.** [REFACTORS.md → Array-as-Set → Set membership](REFACTORS.md#array-as-set--set-membership).

---

## 3. `findIndex`-based dedupe

**Smell.** The classic "unique by callback" trick:

```js
const unique = items.filter((x, i, a) => a.findIndex(y => y.id === x.id) === i);
```

**Why it bites.** `.findIndex` walks the whole array for every element — O(n^2) regardless of input distribution. With 50k rows, ~1.25B comparisons.

**Recipe.**

```bash
rg "${RG_FLAGS[@]}" \
  '\.filter\(\s*\([^)]*\)\s*=>\s*[^)]*\.findIndex\('

# Looser variant catching multi-line bodies
rg "${RG_FLAGS[@]}" -U \
  '\.filter\(\s*\([^)]*\)\s*=>\s*\{?(?:[^{}]*\n){0,4}[^{}]*\.findIndex\('
```

**False positives.** Almost none. If you see this pattern it is almost always a real fix.

**Fix.** [REFACTORS.md → findIndex dedupe → Map/Set keyed dedupe](REFACTORS.md#findindex-dedupe--mapset-keyed-dedupe).

---

## 4. Spread-in-reduce flatten

**Smell.**

```js
const flat = chunks.reduce((acc, x) => [...acc, ...x], []);
// or recursive tree variant
const flatten = (n) => [n, ...n.children.flatMap(flatten)]; // (the spread in flatMap is fine; the issue is when reduce + spread reallocates the accumulator)
const all = nodes.reduce((acc, n) => [...acc, ...flatten(n)], []);
```

**Why it bites.** `[...acc, ...x]` allocates a new array each step and copies all of `acc`. Total work is O(n^2) in the size of the accumulator.

**Recipe.**

```bash
rg "${RG_FLAGS[@]}" \
  '\.reduce\(\s*\([^)]*\)\s*=>\s*\[\s*\.\.\.[^,\]]+,\s*\.\.\.[^\]]+\]'

# Multi-line body variant
rg "${RG_FLAGS[@]}" -U \
  '\.reduce\(\s*\([^)]*\)\s*=>\s*\{(?:[^{}]*\n){0,6}[^{}]*\[\s*\.\.\.[^,\]]+,\s*\.\.\.'

# Object spread variant (less catastrophic but flag): { ...acc, [k]: v } in reduce
rg "${RG_FLAGS[@]}" \
  '\.reduce\(\s*\([^)]*\)\s*=>\s*\(?\s*\{\s*\.\.\.[A-Za-z_$][\w$]*\s*,'
```

**False positives.**

- Tiny inputs (config merging, 2–3 items).
- The "outer" structure is genuinely small and the inner items are the hot path.

**Fix.** [REFACTORS.md → Spread-in-reduce → flat / push](REFACTORS.md#spread-in-reduce--flat--push). Object-spread variant: [REFACTORS.md → Object-spread reduce → Map / mutate accumulator](REFACTORS.md#object-spread-reduce--map--mutate-accumulator).

---

## 5. Repeated `.sort()` inside iteration

**Smell.**

```js
const top = users.map(u => u.scores.sort((a,b) => b-a)[0]);
// or
const sortedByX = items.map(i => other.sort(byX)[0]);
```

**Why it bites.** `.sort()` is O(k log k) — fine alone, but called per outer item it becomes O(n * k log k), and `.sort()` mutates the array, which is also a bug. If `other` is the same array each time, sorting it n times wastes n-1 sorts.

**Recipe.**

```bash
rg "${RG_FLAGS[@]}" -U \
  '\.(map|filter|forEach|reduce|flatMap)\([^)]*\)\s*=>\s*\{?(?:[^{}]*\n){0,4}[^{}]*\.sort\('
```

**False positives.** The sorted array is per-row and small (≤ ~50 items) and the outer is also small.

**Fix.** [REFACTORS.md → Sort inside iteration → sort once, then index](REFACTORS.md#sort-inside-iteration--sort-once-then-index).

---

## 6. Object dictionary double-walk

**Smell.**

```js
Object.keys(obj).forEach(k => {
  Object.keys(obj).forEach(k2 => {
    if (obj[k].linkedTo === k2) { /* ... */ }
  });
});
```

**Why it bites.** O(n^2) over the dictionary's keys. Often hides as "graph traversal" but is just a join.

**Recipe.**

```bash
rg "${RG_FLAGS[@]}" -U \
  'Object\.(keys|values|entries)\([^)]+\)\.(forEach|map|filter|reduce)\([^)]*\)\s*=>\s*\{?(?:[^{}]*\n){0,8}Object\.(keys|values|entries)\('
```

**False positives.** The two iterations are over different small dictionaries, or are sequential (not nested) — rg cannot always tell. Read the file.

**Fix.** [REFACTORS.md → Dictionary join → indexed lookup](REFACTORS.md#dictionary-join--indexed-lookup).

---

## 7. N+1 await in a loop

**Smell.**

```js
for (const id of ids) {
  const row = await db.fetch(id);
  // ...
}
// or
const rows = [];
for (const id of ids) rows.push(await fetch(`/api/${id}`));
```

**Why it bites.** Latency is O(n) round-trips. Not strictly quadratic, but the article calls it out as the same flavor of "looks clean, kills prod". Fixing it usually means a batch fetch or `Promise.all`.

**Recipe.**

```bash
rg "${RG_FLAGS[@]}" -U \
  'for\s*\([^)]*\bof\b[^)]*\)\s*\{(?:[^{}]*\n){0,8}[^{}]*\bawait\b'

# while-loop variant
rg "${RG_FLAGS[@]}" -U \
  'while\s*\([^)]+\)\s*\{(?:[^{}]*\n){0,8}[^{}]*\bawait\b'
```

**False positives.**

- The await is a rate-limited writer (we *want* sequencing — e.g. a paid API with 1 RPS).
- The await is for ordering (e.g. transactional writes that must commit one at a time).
- The list is bounded and the latency is acceptable.

In all of those, mark and move on — do not refactor without explicit user approval.

**Fix.** [REFACTORS.md → N+1 await → Promise.all / batch](REFACTORS.md#n1-await--promiseall--batch).

---

## 8. JSX list rendering with per-row `.find`

**Smell.**

```jsx
function UserList({ users, permissions }) {
  return users.map(u => {
    const perm = permissions.find(p => p.userId === u.id);
    return <Row key={u.id} user={u} role={perm?.role ?? 'viewer'} />;
  });
}
```

**Why it bites.** Same as pattern 1, but it runs every render. With 5k users and 5k permissions, every render does 25M comparisons.

**Recipe.**

```bash
# .map(...) directly inside a JSX return, with .find inside.
# tsx/jsx files only — narrows noise.
rg "${RG_FLAGS[@]}" -U -g '*.tsx' -g '*.jsx' \
  '\.map\(\s*\([^)]*\)\s*=>\s*\{?(?:[^{}]*\n){0,10}[^{}]*\.(find|findIndex|some|includes|indexOf)\('

# return ( ... .map(...) ... ) — heuristic for "this map is rendering JSX"
rg "${RG_FLAGS[@]}" -U -g '*.tsx' -g '*.jsx' \
  'return\s*\((?:[^()]*\n){0,30}\.map\(\s*[^)]*\)\s*=>\s*[^)]*\.(find|includes|findIndex)\b'
```

**Known blind spot — JSX `{}` breaks the `[^{}]*` line-scanner.**

JSX uses `{}` for every expression attribute (`key={id}`, `className={twJoin(...)}`). The `[^{}]*\n` in the recipes above stops at the first `{` or `}` in the callback body, so any `.includes`/`.find` that sits a few lines below a JSX attribute is invisible to those recipes.

Use this supplementary recipe to catch those cases. It drops the `{}` exclusion and instead limits by raw character budget. Expect more noise — read every hit in context.

```bash
# Supplementary: handles JSX bodies where {} in attributes break the standard recipe.
# Matches .map callbacks that return JSX (open-paren return, not open-brace) and contain
# a .includes/.find anywhere within ~400 chars of the arrow.
# Higher false-positive rate — always confirm the looked-up array is outer-scope.
rg "${RG_FLAGS[@]}" -U -g '*.tsx' -g '*.jsx' \
  '\.map\(\s*\([^)]*(?:,\s*[^)]+)?\)\s*=>\s*\([\s\S]{0,400}?\.(find|findIndex|includes)\b'
```

**False positives.** The component's parent already memoizes the lookup map and passes it in.

**Fix.** [REFACTORS.md → React per-row .find → useMemo Map](REFACTORS.md#react-per-row-find--usememo-map). Watch out for the "Map built every render" anti-fix.

---

## 9. String concat in loop on large input

**Smell.**

```js
let out = '';
for (const chunk of bigArrayOfStrings) out += chunk;
```

**Why it bites.** V8's rope strings usually save this — but not always (e.g. when the string is later interned, hashed, or sent through `String.prototype.normalize`). Worst case is O(n^2).

**Recipe.**

```bash
rg "${RG_FLAGS[@]}" -U \
  'for\s*\([^)]*\bof\b[^)]*\)\s*\{(?:[^{}]*\n){0,4}[^{}]*[A-Za-z_$][\w$]*\s*\+=\s*'
```

**False positives.** Almost always low-priority. Flag, don't push hard. If it's a hot path and the input is large, suggest `chunks.join('')`.

**Fix.** [REFACTORS.md → String concat → join](REFACTORS.md#string-concat--join).

---

## 10. Recursive flatten via spread

**Smell.**

```js
function flatten(node) {
  return [node, ...node.children.flatMap(flatten)];
}
```

**Why it bites.** Each level reallocates the accumulator. Worst-case (deep, narrow trees) is O(n^2) in time and space.

**Recipe.**

```bash
rg "${RG_FLAGS[@]}" -U \
  'function\s+\w+\s*\([^)]*\)\s*\{(?:[^{}]*\n){0,6}\s*return\s*\[[^\]]*\.\.\.[^\]]*\.flatMap\('

rg "${RG_FLAGS[@]}" -U \
  '=\s*\([^)]*\)\s*=>\s*\[[^\]]*\.\.\.[^\]]*\.flatMap\('
```

**False positives.** Bounded depth (e.g. 3-level menus). Skip.

**Fix.** [REFACTORS.md → Recursive flatten → iterative stack](REFACTORS.md#recursive-flatten--iterative-stack).

---

## 11. Recursive tree traversal with per-call full-scan

**Smell.** A recursive function builds a tree (or collects descendants) by calling `.filter()` / `.find()` on the **full node collection** captured from outer scope on every invocation.

```js
function buildTree(node) {
    const children = allNodes.filter(n => n.parentId === node.id);
    return { ...node, children: children.map(child => buildTree(child)) };
}
const tree = buildTree(root);
```

**Why it bites.** O(n) scan per node × n nodes = O(n²). With 500 category nodes that's 250k comparisons just to build the first render. The code looks clean because the recursion and the filter are in different places — nothing screams "nested loop".

**Recipe.**

```bash
# Named inner function that contains .filter/.find — confirm recursion by reading context.
rg "${RG_FLAGS[@]}" -U \
  'function\s+\w+\s*\([^)]*\)\s*\{(?:[^{}]*\n){0,15}[^{}]*\.(filter|find)\('
```

The recipe over-matches (it hits any named function with a `.filter`). After getting hits, confirm two things manually:
1. The `.filter` / `.find` searches a variable captured from *outer* scope (the full collection), not a local per-node array.
2. The function calls itself by name somewhere in its body (it is recursive).

**False positives.**

- Non-recursive functions (common — always check for the self-call before filing as real).
- Trees with bounded depth and few nodes per level (e.g. a 3-level nav menu with ≤ 20 nodes total).

**Fix.** [REFACTORS.md → Recursive tree traversal → pre-built children Map](REFACTORS.md#recursive-tree-traversal--pre-built-children-map).

---

## Running them all

Save each recipe to a file or a shell array and loop:

```bash
for pattern in "${PATTERNS[@]}"; do
  echo "=== $pattern ==="
  rg "${RG_FLAGS[@]}" "$pattern"
done
```

Deduplicate `file:line` hits across recipes — the same site often matches several patterns (a `.find` inside a `.map` inside a JSX return matches 1, 2, and 8). Pick the most specific pattern when reporting.
