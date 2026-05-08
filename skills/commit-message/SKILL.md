---
name: commit-message
description: 'Generate a commit message for currently staged git changes. Use when the user wants a commit message suggestion without actually committing. If nothing is staged, says so and prompts the user to stage files first. Messages start with a capitalized imperative verb (e.g., "Add", "Fix", "Remove", "Update").'
allowed-tools: Bash(git diff:*), Bash(git status:*)
---

# Commit Message Generator

Generate a concise, descriptive commit message for the currently staged changes.

## Steps

### 1. Check for staged changes

```bash
git status --porcelain
```

If there are no staged changes (no lines starting with a letter in the first column), **stop and tell the user**:

> No staged changes found. Stage files with `git add <file>` before generating a commit message.

### 2. Inspect the staged diff

```bash
git diff --staged
```

### 3. Generate a commit message

Analyze the diff and produce a commit message that:

- **Starts with a capitalized imperative verb** — e.g., "Add", "Fix", "Remove", "Update", "Refactor", "Rename", "Extract", "Move", "Replace", "Enable", "Disable", "Simplify"
- Is a single sentence, ≤72 characters
- Describes *what* changed and, when non-obvious, *why*
- Uses present tense ("Add feature" not "Added feature")
- Does **not** use conventional-commit prefixes (`feat:`, `fix:`, etc.)

### 4. Output

Print the suggested commit message(s) as plain text. Do not execute `git commit` or any other write command.

If the changes span multiple unrelated concerns, suggest one message per logical group and note which files each covers.

## Examples

| Staged change | Good message |
|---|---|
| New button component | `Add primary button component with size variants` |
| Null check fix | `Fix null pointer when user has no profile photo` |
| Dependency bump | `Update lodash to 4.17.21` |
| Rename variable | `Rename userId to accountId for clarity` |
| Delete dead code | `Remove unused legacy payment adapter` |
