---
name: generate-agents-md
description: Analyze a codebase and generate or update a lightweight, token-efficient AGENTS.md hierarchy (root index plus sub-folder AGENTS.md files only where needed) using JIT indexing and verified repo commands. Use when setting up AGENTS.md for a repository, onboarding AI coding agents, trimming bloated agent instructions, or splitting a monorepo into nearest-wins agent guides. Do not use for writing user-facing README.md docs, general codebase audits, or editing a single unrelated source file.
---

# generate-agents-md

Analyze a repository and produce a token-efficient, stack-agnostic `AGENTS.md` structure using nearest-wins hierarchy and Just-In-Time (JIT) indexing. Keep root guidance short and point agents to exact files and commands instead of pasting long explanations. Match the user's language in conversation, and keep generated `AGENTS.md` files in English unless the user requests another language.

## Core Principles

- **Lightweight root:** Target 60 to 120 lines for root `AGENTS.md` (hard cap 150 lines). Include only universal rules, root commands, and links to sub-files.
- **Nearest-wins hierarchy:** Add sub-folder `AGENTS.md` files only for distinct packages, apps, services, or infra modules with their own stack, commands, or conventions. For a small single-project repo, generate one clean root `AGENTS.md` only.
- **JIT indexing over essays:** Point to file paths, globs, and fast search commands (`rg -n`, `rg --files`) instead of summarizing code inline.
- **Verify every claim:** Extract commands from real config and CI files (`pyproject.toml`, `package.json`, `Makefile`, `Cargo.toml`, `go.mod`, `.github/workflows`, etc.). Never invent commands or file paths.
- **Preserve human rules:** Check for existing `AGENTS.md`, `CLAUDE.md`, or repo rule files first. Retain existing human-authored constraints, safety rules, and permission boundaries unless the user asks to remove them.

## Workflow

### Phase 1: Inspect and Propose the Map

Before writing or printing any `AGENTS.md` file, inspect the repository and present a compact map:

1. **Repo shape and size gate:** Single project, multi-module, or monorepo? State clearly whether sub-folder `AGENTS.md` files are justified or if a single root file is better.
2. **Existing agent/rule files:** List any existing `AGENTS.md`, `CLAUDE.md`, or lint/CI configs whose rules must be preserved.
3. **Verified stack and tooling:** Primary languages, frameworks, package/build manager, and test/lint/typecheck runners found in actual configs.
4. **Proposed `AGENTS.md` tree:** Exact target paths and one line explaining what each file will cover.
5. **Key reference files and real pitfalls:** Concrete exemplar files (`DO`) and verified legacy/anti-pattern files (`DON'T`, only if they genuinely exist).

**Stop and wait for the user's approval** on the proposed file list before generating files, unless the user explicitly asked to generate immediately without pausing.

### Phase 2: Build Root `AGENTS.md` (60 to 120 lines, max 150)

Include only universal information:

1. **Project Snapshot** (3-5 lines): Repo shape, primary stack, and a note on sub-folder `AGENTS.md` files if present.
2. **Root Commands** (5-10 lines): Verified install, build, lint/typecheck, and test commands ready to copy-paste.
3. **Universal Conventions** (5-10 lines): Formatting, commit/branch rules, and repo-wide standards.
4. **Security and Boundaries** (3-5 lines): Secrets/env handling, protected files, destructive-action guardrails, and any preserved human rules.
5. **JIT Index** (10-20 lines): Directory map linking to every sub-folder `AGENTS.md` plus 3 to 5 repo-specific `rg` search commands.
6. **Definition of Done** (3-5 lines): Minimal verification checklist before opening a PR or finishing a task.

### Phase 3: Build Sub-Folder `AGENTS.md` Files (Only If Justified)

For each approved package, service, or module, write a focused file with zero duplication from root:

1. **Package Identity** (2-3 lines): Purpose and local stack.
2. **Local Commands** (5-10 lines): Dev, build, test, and lint/typecheck commands scoped to this unit.
3. **Patterns and Conventions** (10-20 lines): Directory layout, naming, and concrete file references (`DO: follow <real/path>`, and `DON'T: repeat <real/path>` only when a real anti-pattern exists).
4. **Touch Points** (5-10 lines): Core entrypoints, config, types/schemas, and shared clients.
5. **JIT Search Hints** (5-10 lines): Cross-platform `rg -n` and `rg --files` commands tuned to this directory.
6. **Domain Add-Ons (Conditional):** Include a short subsection ONLY if relevant to that directory (such as Database/Migrations, API/Auth/Validation, UI/Design System, Infra/Docker/IaC, or Test Fixtures/Mocks).
7. **Common Gotchas and Pre-PR Check** (5-8 lines): Real local traps plus one copy-paste verification command.

### Phase 4: Deliver and Verify

- If workspace write tools are available and the user approved writing, create or update the files directly in place and report the diff summary.
- Otherwise (read-only environment or user requested chat output), output each file clearly fenced with its exact relative path header (`File: path/to/AGENTS.md`).

## Quality Checklist

Verify before finishing:

- Root `AGENTS.md` is at most 150 lines (ideally 60-120) and links to every generated sub-file.
- No instructions are duplicated between root and sub-folder files.
- Every command is verified from real repo files and copy-paste ready.
- Every referenced file path and `DO`/`DON'T` example actually exists in the repository.
- Search hints use cross-platform `rg` patterns rather than OS-specific shell assumptions.
- Existing human rules and security boundaries were preserved.

## Gotchas

- Never force sub-folder `AGENTS.md` files on a small single-service repository; extra files add noise and hurt agent accuracy.
- Never invent a `DON'T` anti-pattern just to fill a checklist if the codebase has no legacy file matching it.
- Never paste long code snippets, schema dumps, or architecture essays into `AGENTS.md`; link the file path so agents read it just in time.
- Never hardcode JS/TS tools (`pnpm`, `Prisma`, `Zod`, `Next.js`) into repos that do not use them.
