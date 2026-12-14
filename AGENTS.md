# Orca-Strator Agent Guide

This is the authoritative repository guide for coding agents working on Orca-Strator — a Windows-first autonomous development orchestrator with a standalone Node/TypeScript controller, Electron desktop shell, and responsive React/Vite desktop & phone UI.

## Development Philosophy: Product First, Engineering Second

Orca-Strator is an operator and developer control plane: its value is how effortlessly and clearly an engineer can monitor concurrent repository sessions, intervene when needed, and trust crash-safe orchestration from desktop or phone. Engineering discipline protects reliability and privacy — it never replaces product craft.

1. **Vision over prescription** — Understand the operator's real workflow deeply; exercise independent judgment instead of mechanically following checklists.
2. **Creative autonomy** — Think ambitiously about orchestration UX, desktop/phone clarity, and developer ergonomics. Make bold creative and implementation decisions without waiting for approval on ordinary choices.
3. **Exceptional design** — Reject generic, cookie-cutter dashboard UI. Research strong developer-tool and control-plane references, hold a coherent visual direction, and cut taglines, helper text, and secondary labels — if a screen needs them to make sense, fix the layout.
4. **Experience over metrics** — Judge success by actual operator/developer clarity and reliability — not commit counts, test counts, OpenSpec count, or doc volume.
5. **Radical transformation** — Nothing in the current implementation is sacred. Freely rewrite, simplify, or replace inadequate UI or controller layers while preserving real user outcomes and core runtime/security invariants.
6. **Product discovery before engineering hardening** — Build, launch the app/UI, experience, critique, and refine rapidly before writing heavy OpenSpec artifacts, endurance campaigns, or exhaustive docs. Once an exceptional direction is proven, harden and qualify it without compromising its identity.
7. **Deep independent thinking** — Be relentlessly self-critical. Challenge your own UX, state-machine, and architectural decisions; never settle for technically passing but clunky or confusing tooling.
8. **Efficient autonomy** — Use available tools, references, skills, and subagents opportunistically; parallelize independent work and keep durable context lightweight.
9. **Quality over quota conservation** — Never compromise meaningful product quality to conserve subscription usage.

Always aim for decisions that elevate **UX, DX, and AX** together without breaking anything.

### Experimental Product Development vs. Production Hardening

- **Experimental / discovery work** (desktop/phone UI redesigns, orchestration UX improvements, new operator workflows): iterate rapidly in an isolated git worktree (`D:\Documents\tryPython\_AgentWorktrees\orca-strator\<slug>`), run the UI/controller directly to evaluate the live experience, and skip upfront OpenSpec ceremony until the direction is proven.
- **Production integration / hardening** (merging to `main`, runtime state-machine/crash-recovery/packaging changes, release prep): uphold all architecture/security invariants below, run targeted + full verification (`npm test`, `npm run build`, `node scripts/ci/check-source-integrity.mjs`, `npm run openspec:validate` when touching tracked specs, and packaged smoke/endurance gates when relevant).

## Runtime architecture invariants — do not regress

- **Process ownership**: Electron is the Windows desktop shell only — the standalone Node/TypeScript controller owns runtime state and survives desktop close.
- **UI & persistence**: React/Vite provides one responsive desktop/phone UI; SQLite holds local runtime/orchestration persistence; Git/GitHub is durable cross-agent truth.
- **Coordination protocol**: Sol → executor uses local remote-Git watcher + isolated final dispatch commit; executor → Sol uses Playwright trusted wake submission to the exact configured conversation. Browser output scraping is never the coordination protocol. Chromium is on-demand (up to one page per concurrently active repository).
- **Privacy & security**: phone access remains private via Tailscale Serve (never publicly exposed). Keep secrets, tokens, browser profile data, SQLite runtime databases, signing credentials (`CSC_LINK`/`CSC_KEY_PASSWORD`), and machine-local state out of Git.
- **Source integrity**: `node scripts/ci/check-source-integrity.mjs` runs in `pretest` and CI; keep root-anchored ignore rules (`/logs/`, `/runtime/`, `/browser-profile/`, `/.orca-local/`) so nested production source is never swallowed.

## Key references (load only as needed)

- `docs/DEVELOPMENT.md` — packaging, code-signing seam, smoke/endurance/stress harnesses, and formal OpenSpec/goal-mode procedures.
- `docs/ARCHITECTURE.md`, `docs/RUNTIME-MODEL.md`, `docs/CROSS-AGENT-PROTOCOL.md`, `docs/API-CONTRACT.md`, `docs/DATA-MODEL.md`, `docs/SECURITY.md` — system contracts.
- `docs/UI-UX-SPEC.md` — desktop/phone UI behavior.
- `.agent/state.json` & `docs/ROADMAP.md` — lightweight waypoint and roadmap context for multi-session or `/goal` runs.

## Verification & lightweight workflow

- **Skip broad baseline testing at session startup.** Run narrow, fast checks while iterating and broader verification (`npm test`, `npm run build`, `npm run smoke:package`) at meaningful checkpoints and before merging. Never report unrun checks as passing.
- **OpenSpec**: use `openspec/changes/<change>/` when working on an existing tracked spec or formal hardening change; do not let OpenSpec ceremony block creative product exploration or small fixes.
- **Durable context**: for multi-session or continuous `/goal` work, keep `.agent/state.json` concise (status, active goal/change, next action, blockers — never a transcript). When one subtask is locally blocked, record concise evidence and continue independent safe work rather than halting unnecessarily.
- **Git hygiene**: work in isolated git worktrees (`D:\Documents\tryPython\_AgentWorktrees\orca-strator\<slug>`). Preserve dirty work and reconcile safely; never force-push or run destructive `git reset --hard` / cleanups.
