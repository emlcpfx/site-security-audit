# site-security-audit

Reusable defensive security & SOC 2 readiness audit skill for coding agents (Antigravity, Claude Code, Codex, Cursor).

Combines repository CI/static gates, zero-subscription OSS scanners (`gh api` governance checks, `uvx bandit`, `npm audit`, `pip-audit`, `osv-scanner`, `gitleaks`, `trivy`, `semgrep`, `syft`), OWASP Top 10:2025, ASVS 5.0.0, AICPA SOC 2 Trust Services Criteria (`CC1`–`CC9`, `A1`, `C1`), and AI agent/MCP security checks.

## Install

Clone or copy `SKILL.md` into your project or global skills directory:

```bash
# Project-level (shared with team)
mkdir -p .agents/skills/site-security-audit
curl -fsSL https://raw.githubusercontent.com/emlcpfx/site-security-audit/main/SKILL.md \
  -o .agents/skills/site-security-audit/SKILL.md

# Or global (Antigravity / Claude Code)
mkdir -p ~/.gemini/config/skills/site-security-audit
curl -fsSL https://raw.githubusercontent.com/emlcpfx/site-security-audit/main/SKILL.md \
  -o ~/.gemini/config/skills/site-security-audit/SKILL.md
```

## Usage

Ask your agent:

> Run the `site-security-audit` skill on this repo (or: run a SOC 2 readiness audit using `site-security-audit`).

## What It Checks

1. **Boundary & Trust Model** — read-only default, git revision, assets, actors, trust boundaries, enforcement points
2. **Assurance Evidence & Toolbox** — CI gates, GitHub rulesets/Dependabot/secret scanning (`gh api`), Python/JS SAST (`bandit`, `semgrep`), secrets (`gitleaks`), CVEs & SBOMs (`npm audit`, `pip-audit`, `osv-scanner`, `trivy`, `syft`)
3. **OWASP Top 10:2025 & ASVS 5.0.0** — access control, SSRF, config, supply chain, crypto, injection, upload/archive limits, auth/CSRF, integrity, logging, fail-closed behavior
4. **SOC 2 Readiness Lens (`CC1`–`CC9`, `A1`, `C1`)** — lightweight policy pack, change management, access/MFA, vulnerability SLAs, incident response, subprocessors, backups/DR, retention & disposal
5. **Browser, API & AI Agent/MCP Security** — HTML vs JSON header hygiene, TLS/cookies/CORS, prompt-injection boundaries, tool-boundary enforcement
6. **Evidence-Backed Report** — prioritized findings with Confidence, Preconditions, Mitigations, Owner, Smallest Corrective Action, and Acceptance Test

## License

MIT
