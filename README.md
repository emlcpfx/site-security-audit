# site-security-audit

A single-file defensive security review skill for coding agents. It turns project policy, code, existing CI reports and sanitized deployment evidence into a prioritized review with explicit coverage gaps.

## Install

Review [SKILL.md](SKILL.md), then copy it into your project's agent skills directory. From a project root in PowerShell, using a local checkout of this repository:

```powershell
New-Item -ItemType Directory -Force .agents/skills/site-security-audit
Copy-Item ../site-security-audit/SKILL.md .agents/skills/site-security-audit/SKILL.md
```

Adjust the source path if the checkout is elsewhere. For team rollouts, use a reviewed commit and record its SHA. No companion scripts or scanner subscriptions are required.

## Example requests

> Use $site-security-audit to review this PR against main. Focus on tenant isolation and shared callers. Report only changes introduced by this PR and list missing test evidence.

> Use $site-security-audit to review the attached sanitized response metadata and TLS report. Separate HTML and API recommendations. Do not contact the site.

> Use $site-security-audit to review our MCP tool permissions and data destinations. Identify which controls are enforced outside the prompt.

## What to expect

The default is read-only. The skill covers web and API controls, dependency and CI integrity, containers, agents and MCP. It can interpret existing scanner results. It does not launch live probes or automatically patch, deploy or enroll services. Ask explicitly for fixes and local verification when wanted.

Reports distinguish confirmed gaps, unverified assumptions and optional hardening. Each finding includes impact, confidence, evidence, a recommended action and a way to verify it. A skipped check stays visible.

## Design references

- [OpenAI security-threat-model](https://github.com/openai/skills/blob/main/skills/.curated/security-threat-model/SKILL.md) informed the asset and trust boundary review.
- Trail of Bits [differential-review](https://github.com/trailofbits/skills/blob/main/plugins/differential-review/skills/differential-review/SKILL.md) and [audit-context-building](https://github.com/trailofbits/skills/blob/main/plugins/audit-context-building/skills/audit-context-building/SKILL.md) informed the focus on shared callers, assumptions and evidence.
- The skill links to OWASP Top 10:2025, ASVS 5.0.0 and focused implementation guidance. It does not certify compliance.

## License

[MIT](LICENSE)
