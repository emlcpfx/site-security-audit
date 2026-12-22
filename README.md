# site-security-audit

Reusable defensive security audit skill for coding agents (Antigravity, Claude Code, Codex, Cursor).

Combines repository CI/static gates, zero-subscription OSS scanners (`uvx bandit`, `npm audit`, `pip-audit`, `gitleaks`, `trivy`, `semgrep`), OWASP Top 10 manual review, OWASP ASVS V3/V14 live header & TLS checks, and OWASP Agentic / MCP security checks.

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

> Run the `site-security-audit` skill on this repo (and optionally `https://your-site.example`).

## What It Checks

1. **Repo Baseline & Static Gates** — existing CI gates and ratchet baselines
2. **Codebase & History Scans** — secrets, Python SAST (`uvx bandit`), frontend XSS/tabnabbing sinks, `npm audit` / `pip-audit`, GitHub Actions `permissions:`, Docker configs
3. **OWASP Top 10 Manual Review** — access control, crypto, injection, SSRF, archive/gzip bombs, XML DTDs, query-string API keys
4. **Live Site Audit (OWASP ASVS V3/V14)** — TLS version/cert, HSTS, CSP, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, cookies, CORS
5. **AI Agent, Skill & MCP Security** — prompt injection surfaces, least-privilege tool boundaries, secret redaction
6. **Standardized Report** — prioritized findings with Severity, Location, Evidence, Remediation, and Verification

## License

MIT
