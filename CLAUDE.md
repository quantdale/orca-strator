# CLAUDE.md

**`AGENTS.md` is the authoritative repository guide** — read it before working here. It defines the **Product First, Engineering Second** philosophy, runtime architecture invariants, verification policy, and workspace rules.

## Quick start

- **Stack:** Windows-first Node.js 24 LTS + TypeScript + Electron shell + standalone controller + React/Vite desktop/phone UI + SQLite + Playwright.
- **Core rule:** Standalone Node/TS controller owns runtime state (Electron is only the shell); phone access stays private via Tailscale Serve; never commit secrets, browser profiles, or SQLite runtime DBs.
- **Fast iteration:** Skip broad startup baseline suites; run narrow checks while iterating, then `npm test`, `npm run build`, and `node scripts/ci/check-source-integrity.mjs` before merging.
- **Workspace:** Work in an isolated git worktree (`D:\Documents\tryPython\_AgentWorktrees\orca-strator\<slug>`). See `docs/DEVELOPMENT.md` for packaging and endurance harnesses.
