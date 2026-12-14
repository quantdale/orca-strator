# Fresh-machine onboarding

Practical bootstrap guide for setting up a new Windows workstation or coding-agent environment so you can build, launch, and iterate on Orca-Strator quickly. For development philosophy and runtime invariants, read `AGENTS.md`.

## 1. Quick bootstrap

1. Use the canonical repo or an isolated worktree under `D:\Documents\tryPython\_AgentWorktrees\orca-strator\<slug>`.
2. Confirm the branch and fetch `origin/main`.
3. Read `AGENTS.md` (and `docs/DEVELOPMENT.md` if running packaging or endurance harnesses).
4. Verify Node 24 LTS and Playwright Chromium, run `npm ci` and `npm run build`, and launch the app to verify the local setup.

Credentials, API keys, signing material, account logins, licensed assets, and other secrets are machine/user responsibilities. Never commit them.

## 2. Supported host and prerequisites

**Primary host:** Windows-first. Native PowerShell/Windows execution is first-class; WSL is an optional per-repository execution plane.

**Required machine tools**
- Git
- Node.js 24 LTS + npm
- PowerShell
- installed Chrome/Chromium suitable for Playwright
- Playwright browser/runtime dependencies
- GitHub CLI when operational workflows require it

**Task-dependent / optional tools**
- WSL + target distro for Linux executor lanes
- Tailscale for private phone route
- configured executor CLIs (Codex/Kimi/OpenCode/etc.) required by the repositories Orca will manage


## 3. Agent setup

- Load repository instructions before acting. Prefer committed repository state over chat history.
- Repository-local skills: `goal` and legacy-compatible `go`.
- Discover and use committed agent adapter/config directories in-place; do not duplicate them globally unless the harness cannot load repository-local configuration.
- Relevant committed agent surfaces: `.agent/`, `.agents/`, `.claude/`, `.kimi-code/`, `.opencode/`.
- MCP policy: Use committed `.mcp.json`: pinned `chrome-devtools` for development diagnostics only and pinned `context7` for documentation. Chrome DevTools MCP must never become Orca's production Sol automation channel.
- Keep diagnostic/documentation MCPs narrow. An MCP does not grant architecture, publishing, production, or gate-bypass authority.
- Authenticate GitHub and coding-agent CLIs separately on the machine. Never store tokens in tracked files.

## 4. Bootstrap

```powershell
npm ci
npx playwright install chromium
npm run build
# Then use Orca's System Readiness / repository provisioning flows for machine-specific executor checks.
```

Authentication to ChatGPT, GitHub, and executor CLIs remains user-owned. Preserve the controller as runtime source of truth; Electron is only the desktop shell.


## 5. Editor/LSP baseline

Use the repository-local TypeScript server across npm workspaces plus ESLint/React diagnostics where configured. Keep Node 24 API typing aligned with the pinned runtime.

The editor is optional; reliable language diagnostics are not.

## 6. Baseline verification

```powershell
npm test
npm run build
npm run version:check
npm run smoke:package
npm run test:crash-recovery
npm run test:endurance:short
npm run test:stress:repos
```

A fresh machine is **development-ready** when all applicable non-external gates pass. Hardware/device/signing/account gates may remain explicitly blocked when repository state already classifies them that way.

## 7. Fresh-agent instruction

> Read `AGENTS.md` first for the **Product First, Engineering Second** philosophy and runtime invariants. Use `ONBOARDING.md` to bootstrap Node 24, Playwright, and local builds. Skip broad startup baseline suites; distinguish rapid product exploration from production hardening, and never commit credentials or weaken security/privacy boundaries.
