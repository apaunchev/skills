# skills

Claude / Codex skills I use often. Agent-agnostic Markdown — drop them into any harness that supports skills.

## Quickstart

For Claude Code, install via [skills.sh](https://skills.sh):

```bash
npx skills@latest add apaunchev/skills
```

The `SKILL.md` files are plain Markdown with YAML frontmatter. Any agent harness that understands the [skills convention](https://github.com/anthropics/skills) can use them — Claude Code reads `~/.claude/skills/`, Codex reads its own skills directory, and so on. See [Manual install](#manual-install) for those.

## Skills

### [commit-message](skills/commit-message/SKILL.md)

Generates a single-line commit message for currently staged changes. Capitalized imperative verb, no conventional-commit prefix.

- **Trigger:** "give me a commit message", "what should this commit say", `/commit-message`.
- **Example output:** `Fix null pointer when user has no profile photo`.

### [prep-pr](skills/prep-pr/SKILL.md)

Splits a dirty working tree into logically grouped commits and drafts a senior-engineer-quality PR description. Stops before pushing — you review locally, then push and open the PR yourself.

- **Trigger:** "prep it", "prep this", "prep-pr", "wrap this up but don't push".
- **Output:** numbered group plan you approve, then per-group commits, then title + body in fenced blocks ready to paste into GitHub.

### [quadratic-hunter](skills/quadratic-hunter/SKILL.md)

Static, ripgrep-based audit for accidental O(n²) hotspots in JS/TS/JSX/TSX codebases. Surfaces the kind of "looks clean, kills prod" patterns Aral Roca [described](https://dev.to/aralroca/the-on2-bug-that-looked-like-clean-code-3556). Confirms each hit in context, ranks by blast radius, then offers behavior-preserving refactors.

- **Trigger:** "find slow code", "find quadratic complexity", "audit performance", "find n^2".
- **Scope:** JS/TS only. Skips bounded inputs and dead code.

### [frontend-modernization-audit](skills/frontend-modernization-audit/SKILL.md)

Audits a project's frontend — dependencies, build tooling, framework patterns, styling — and produces a prioritized modernization roadmap. Parallelizes the investigation across subagents and works for any codebase, from badly outdated to already current. Produces a plan, not code changes.

- **Trigger:** "modernize this project", "audit the frontend", "what should we upgrade", "clean up dependencies".
- **Output:** a prioritized, actionable modernization plan delivered as an HTML file.

## Prerequisites

- `git` — `commit-message`, `prep-pr`, `quadratic-hunter`.
- `gh` CLI — `prep-pr` uses it to detect the default branch.
- `rg` (ripgrep) — recommended for `quadratic-hunter`. `grep` works as a fallback but the recipes are less precise.
- No extra tooling for `frontend-modernization-audit` — it reads your project's config and code directly.

## Manual install

If you'd rather not use `skills.sh`, clone the repo and symlink each skill into your agent's user-level skills directory:

```bash
git clone https://github.com/apaunchev/skills.git ~/repos/skills

# Claude Code
for s in commit-message prep-pr quadratic-hunter frontend-modernization-audit; do
  ln -s ~/repos/skills/skills/$s ~/.claude/skills/$s
done

# Codex (or any other agent that reads from a user skills dir, adjust the path)
for s in commit-message prep-pr quadratic-hunter frontend-modernization-audit; do
  ln -s ~/repos/skills/skills/$s ~/.codex/skills/$s
done
```

Symlinks mean `git pull` updates every harness at once.

## Customizing

A few opinionated defaults worth knowing about:

- **`prep-pr` "Type of change" list** (Bugfix | Feature | Refactoring | …) and the `<table>` screenshot scaffold are fallbacks for repos with no PR template. Edit `skills/prep-pr/SKILL.md` to match your team's template.
- **`commit-message`** does *not* use conventional-commit prefixes by design. If your team requires `feat:` / `fix:` prefixes, edit `skills/commit-message/SKILL.md` accordingly.

## License

[MIT](LICENSE).
