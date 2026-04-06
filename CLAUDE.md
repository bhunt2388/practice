# CLAUDE.md

Guidance for AI assistants (Claude Code) working in this repository.

## Repository status

This repository is currently **empty / uninitialized**. As of the latest commit, it contains only:

- `.gitkeep` — placeholder to keep the repo tracked
- `CLAUDE.md` — this file

There is no source code, no build system, no package manifest, no tests, and no CI configuration yet. The repository name (`practice`) suggests it is intended as a sandbox/scratch space.

When the repository gains real content, **update this file** to reflect the actual structure, tooling, and conventions.

## Repository layout

```
/
├── .gitkeep      # placeholder
└── CLAUDE.md     # this file
```

## Git workflow

- Default branch: `master`
- Remote: `origin` → `bhunt2388/practice` on GitHub
- Feature work happens on dedicated branches (e.g. `claude/<topic>-<suffix>`); do **not** push directly to `master` without explicit instruction.
- Push with `git push -u origin <branch-name>`. On transient network failures, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s).
- Create commits with clear, descriptive messages. Prefer new commits over `--amend` for already-pushed work.
- Do **not** create pull requests unless the user explicitly asks.

## Conventions for AI assistants

1. **Read before you write.** Always inspect files (and the current branch state) before editing. Don't assume structure that isn't there.
2. **Don't scaffold speculatively.** Because this repo is empty, it's tempting to add boilerplate (linters, package.json, CI, etc.). Do not do this unless the user explicitly requests it. Add only what the task requires.
3. **Match the language/tooling the user introduces.** Once the user adds code in a particular language, mirror its style and use its native tooling (e.g. `cargo` for Rust, `npm`/`pnpm` for Node, `pytest` for Python).
4. **Keep changes minimal and focused.** No drive-by refactors, no unrequested comments/docstrings, no unrelated cleanups.
5. **Use dedicated tools** (Read, Edit, Write, Glob, Grep) instead of shell equivalents (`cat`, `sed`, `find`, `grep`).
6. **Confirm before destructive actions** (force pushes, history rewrites, deleting files the user authored).

## GitHub access

Use the `mcp__github__*` MCP tools for any GitHub interaction. The `gh` CLI is **not** available. GitHub access is restricted to `bhunt2388/practice`.

## When to update this file

Update CLAUDE.md whenever any of the following change materially:

- New top-level directories or a project skeleton are added
- A package manifest or build tool is introduced (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`, etc.)
- Test or lint commands become available (record the exact commands here)
- CI workflows are added under `.github/workflows/`
- Coding conventions or architectural patterns emerge that future assistants should follow
