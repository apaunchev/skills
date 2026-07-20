---
name: frontend-modernization-audit
description: Audit a project's frontend and produce a prioritized modernization roadmap as an HTML plan. Use when the user wants to modernize, upgrade, refactor, or clean up a frontend codebase — whether it's badly outdated or already fairly current. Triggers include "modernize this project", "audit the frontend", "our tech is behind", "what should we upgrade", "clean up dependencies", "deprecate legacy code", or requests for a modernization plan.
---

# Frontend Modernization Audit

## Purpose

Audit the current state of a project's frontend and produce a prioritized, actionable modernization roadmap delivered as an HTML plan. This skill works for codebases at any point on the spectrum — from badly outdated and unmaintained to already modern and well-kept. It does not assume the project is behind.

## When to use

Use when the user wants to assess and improve the frontend of a project: identifying what's worth modernizing, upgrading, refactoring, or deprecating. Do not use for backend-only work, or for implementing changes directly (this skill produces a plan, not code changes).

## Workflow

### 1. Establish the baseline

Before auditing, understand what the frontend actually is. Inspect (as available):

- Framework and version (React, Vue, Angular, Svelte, vanilla, jQuery, etc.)
- Build tooling and bundler (Vite, Webpack, esbuild, Parcel, CRA, Gulp/Grunt, none)
- Package manager and lockfile (`package.json`, lockfiles, engines)
- Language and config (TypeScript/JavaScript, tsconfig, Babel, ESLint, Prettier)
- Styling approach (CSS, Sass, CSS modules, Tailwind, styled-components, legacy global CSS)
- Testing setup (Jest, Vitest, Testing Library, Cypress, Playwright, none)
- Directory structure, module system (ESM vs CommonJS), and prevailing patterns
- CI/CD, node version constraints, and any documented conventions

Do NOT assume the project is outdated. Read the code and config first, then judge.

### 2. Break up the audit with subagents

Always parallelize. Spin up subagents to investigate independent areas concurrently. A typical split:

- **Dependencies** — outdated, deprecated, unmaintained, or vulnerable packages; major version gaps; duplicate or redundant libraries.
- **Build & tooling** — bundler, transpilation, linting, formatting, module system; opportunities to adopt faster or better-supported tooling.
- **Framework & patterns** — deprecated APIs, legacy patterns (class components, mixins, callback-heavy code), state management, routing, data fetching.
- **Styling & UI** — CSS architecture, design-token opportunities, dead styles, accessibility gaps.
- **Testing & quality** — coverage, framework currency, type safety, CI health.

Adjust the split to fit the actual project. Have each subagent report concrete findings with file references.

### 3. Judge fairly, don't invent work

For each area, distinguish between:

- **Worth modernizing/upgrading** — clear, justified improvements with real payoff.
- **Worth deprecating/removing** — dead code, unused deps, obsolete patterns.
- **Already healthy** — call this out explicitly. Where the project is already modern, note what's in good shape and flag only genuine incremental improvements. Do not manufacture problems in a well-maintained codebase.

### 4. Produce the HTML plan

Synthesize findings into a single self-contained HTML file that reads as a **prioritized modernization roadmap**, not just a catalog. It should:

- Open with a brief summary of the frontend's current state and overall health.
- Group findings by area, and rank them by impact vs. effort.
- Organize recommendations into phases (e.g., quick wins → foundational upgrades → larger migrations), each with rationale and, where useful, file references.
- Clearly separate "modernize", "deprecate/remove", and "already healthy / optional" items.
- Be clean and readable as a standalone document (inline CSS, no external dependencies required).

Save the HTML file to the outputs directory.

### 5. Deliver

Present the HTML file to the user (via the file-sharing tool) and respond with the link to the plan. Keep the accompanying message succinct — a one or two sentence summary of the headline findings. The plan itself carries the detail.
