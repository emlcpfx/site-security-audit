---
name: site-security-audit
description: Reusable defensive security audit workflow for web apps, APIs, repos, live URLs, and AI agent/MCP configs. Combines repo CI gates, zero-subscription OSS scanners (uvx bandit, Semgrep, Gitleaks, Trivy, pip-audit/npm audit, OWASP ZAP baseline), OWASP Top 10, OWASP ASVS headers/cookies, and OWASP Agentic Skills/MCP checks.
---

# Site & Repo Security Audit

Use this skill when asked to security-audit a codebase, PR diff, live website/API URL, Docker/CI config, or agent/MCP setup.

## Guardrails

- **Defensive & authorized only.** Audit only code/URLs the user owns or explicitly asks to assess.
- **Never modify conda / system Python environments.** Run Python scanners via `uvx` (ephemeral isolated cache), standalone binaries, or Docker — never `pip install` / `conda install` into a shared env.
- **Never print raw secrets.** Mask tokens/keys in findings.
- **Respect repo rules:**
  - Run the repository's existing CI / static gates before and after edits.
  - Lower static ratchet baselines only (never raise them).
  - Keep production deploys serialized through the project's CI/CD workflow rather than ad-hoc live server edits.
- **Optional SonarQube:** If `sonar` CLI is installed and authenticated, pair with `sonar-onboard` / `sonar-list-issues` / `sonar-quality-gate`. Never install or run `sonar auth login` without explicit user confirmation.

## Step 1 — Repo Baseline & Static Gates

1. Run existing fast static/CI gates first (e.g., `python ops/gates.py --ci`, `python gates/run_all.py --ci`, or the repo's equivalent).
2. Check baseline exception files (e.g., `gates/fixtures/*baseline*.json`) for pinned security debt (`apiview_missing_permissions`, global mutators, raw `fetch` calls, etc.).

## Step 2 — Zero-Subscription Codebase & History Scans

1. **Secrets & tracked sensitive files:**
   - Check tracked files for `.env`, `.pem`, `.key`, `.p12`, `.pfx`, `id_rsa`, credential dumps.
   - Scan non-test source for cloud/API key prefixes (`AKIA`, `ghp_`, `github_pat_`, `sk-`, `xox`, `PRIVATE KEY`, hardcoded `Bearer ` tokens) — always mask matches in output.
   - If installed, run `gitleaks detect --no-banner` across git history.
2. **Backend SAST (Python) via `uvx` (zero env changes):**
   ```powershell
   uvx bandit -r <backend_path> -ll -ii --exclude tests -f txt
   ```
   Also sweep for:
   - `AllowAny`, `@csrf_exempt`, missing `permission_classes` / auth middleware bypasses
   - `eval`, `exec`, `pickle`, `yaml.load`, `subprocess` with `shell=True`, `mark_safe`, `.raw()`, `.extra()`, unparameterized `cursor.execute`
   - `xml.etree.ElementTree.fromstring` / `parse` on user-uploaded or external XML/OOXML (use `defusedxml` or reject `<!DOCTYPE`/`<!ENTITY` + cap decompressed gzip/ZIP member size)
   - Unvalidated `tarfile.extractall` / `zipfile.extractall` (use `filter="data"` or validate member paths/links)
   - Non-crypto `hashlib.sha1`/`md5` (mark `usedforsecurity=False` or upgrade to SHA-256)
   - Hardcoded fallback credentials or fail-open auth (`if secret:` instead of rejecting when missing)
3. **Frontend SAST (React/Vue/Nuxt/TS/JS):**
   - Sweep for `v-html`, `innerHTML`, `outerHTML`, `document.write`, `eval`, `new Function`, `dangerouslySetInnerHTML`.
   - Confirm single- and multi-line `target="_blank"` links include `rel="noopener"` (and `noreferrer` when linking externally).
   - Confirm `window.open(...)` passes `'noopener'`.
4. **Dependencies & Containers (when manifests/images exist):**
   - `pip-audit` / `npm audit` (check both production `--omit=dev` and full devDependencies)
   - `trivy fs .` or `trivy image <tag>` for container/OS/Dockerfile misconfigs
   - Optional SAST upgrade: `semgrep --config auto` (OSS rules, no account required)
5. **CI/CD & Deploy Config:**
   - Confirm GitHub Actions workflows set minimal top-level `permissions:` (`contents: read` unless writing).
   - Check Docker compose files for accidental `privileged: true`, committed secrets, or debug flags.

## Step 3 — OWASP Top 10 Manual Review Checklist

- **A01 Broken Access Control:** Every endpoint verifies server-side auth & role/object ownership (check guest links, webhooks, bulk downloads, local desktop agents, and IDOR). Never fall back to the lowest-ID/superuser account silently.
- **A02 Cryptographic Failures:** Strong hashing (Argon2id/bcrypt for passwords), HMAC verified with `hmac.compare_digest` / `secrets.compare_digest`, high-entropy tokens hashed at rest, TLS 1.2+.
- **A03 Injection:** Parameterized ORM/SQL queries, argument-list `subprocess.run` (no `shell=True`), XML/OOXML entity protection, safe DOM APIs (`textContent`).
- **A04 Insecure Design:** Fail closed when env secrets/keys are missing (`503`, never bypass auth). Rate-limit/lock out passphrase & guest endpoints. Cap decompressed archive/gzip payloads.
- **A05 Security Misconfiguration:** Debug off in production, strict `ALLOWED_HOSTS`, tight CORS origins (including local agents with `Access-Control-Allow-Private-Network`), `X-Powered-By`/`Server` stripped where practical.
- **A06 Vulnerable Components:** Track CVEs in Python, npm, and Docker base images.
- **A07 Authentication Failures:** Never accept or send long-lived API keys in URL query strings (`?apiKey=`, `?key=`); enforce `HttpOnly`, `Secure`, `SameSite` on cookies.
- **A08 Software & Data Integrity:** Pin CI actions/dependencies and model revisions where feasible; protect webhook endpoints with verified signatures and optional target allowlists.
- **A09 Logging & Monitoring:** Log auth/permission failures without leaking raw tokens, passphrases, or PII.
- **A10 SSRF:** Enforce `https://` and block private, loopback, link-local, reserved, and multicast IPs on any server-side URL fetch (including across redirects).

## Step 4 — Live Site Audit (OWASP ASVS Headers, TLS & Cookies)

Run read-only checks against the target URL:
```powershell
curl.exe -sI -L --max-time 15 https://<host>
curl.exe -sI --max-time 15 https://<host>/api/_health/
curl.exe -s -o NUL -w "HTTP %{http_code}\n" --max-time 10 https://<host>/.well-known/security.txt
curl.exe -sI --max-time 10 -H "Origin: https://evil.example" https://<host>/api/<endpoint>
```
Check TLS version, cipher, and certificate expiry via Python `ssl`.

Verify **ASVS V3 / V14** controls:
- [ ] **HSTS (`Strict-Transport-Security`)**: present on HTTPS only; e.g. `max-age=31536000; includeSubDomains` (add `preload` only after verifying all subdomains support HTTPS).
- [ ] **CSP (`Content-Security-Policy`)**: restricts script/object/frame sources (`object-src 'none'`, `frame-ancestors 'self'` or `'none'`). Roll out using `Content-Security-Policy-Report-Only` first to avoid breaking frontend assets.
- [ ] **`X-Content-Type-Options: nosniff`**
- [ ] **`X-Frame-Options: DENY` or `SAMEORIGIN`** (legacy clickjacking defense alongside CSP `frame-ancestors`)
- [ ] **`Referrer-Policy: strict-origin-when-cross-origin`** (or `no-referrer` on token/guest pages)
- [ ] **`Permissions-Policy`**: disable unused browser APIs (e.g. `camera=(), microphone=(), geolocation=()`)
- [ ] **Cookies**: `HttpOnly` on session/auth cookies, `Secure` on all HTTPS cookies, explicit `SameSite=Lax`/`Strict`; prefer `__Host-`/`__Secure-` prefixes for session cookies.
- [ ] **Fingerprinting**: suppress or minimize `X-Powered-By` and detailed `Server` version strings.
- [ ] **CORS**: avoid `Access-Control-Allow-Origin: *` or arbitrary `Origin` reflection on authenticated APIs and local agents; allowlist known origins.
- [ ] Optional: `OWASP ZAP` baseline passive scan against staging/live.

## Step 5 — AI Agent, Skill & MCP Security Check (OWASP Agentic / LLM Top 10)

When auditing repos with `.agents/`, `SKILL.md`, `CLAUDE.md`, or `.mcp.json`:
- [ ] **Prompt Injection (`AST01` / `LLM01`):** External text, scraped pages, RAG docs, and MCP outputs are treated as untrusted data — never executable instructions.
- [ ] **Excessive Agency (`AST02` / `LLM06`):** Tools follow least privilege; destructive shell commands, secret writes, and external side effects require confirmation.
- [ ] **Supply Chain (`AST03` / `LLM05`):** Third-party skills/plugins come from trusted sources; MCP servers aren't exposed unauthenticated.
- [ ] **Secret Disclosure (`LLM02`):** Agent logs and tool outputs never dump raw `.env` values, tokens, or private keys.

## Step 6 — Fix, Verify & Report

1. Fix confirmed High/Medium issues cleanly in focused edits (prefer shared helpers and downward-only ratchet updates).
2. Re-run syntax checks, targeted smoke tests (e.g., DTD/SSRF rejection), `uvx bandit ... -lll`, and the repo's CI gates.
3. Present findings in this format:
   - **Severity:** Critical / High / Medium / Low
   - **Location:** clickable `file:///path#L10-L20` link
   - **Evidence:** short masked snippet or header value
   - **Remediation:** concrete fix applied or recommended
   - **Verification:** command output confirming pass/fail

## Public Reference Frameworks Borrowed From

- **OWASP Top 10 & ASVS V3/V14** — web app, header, and cookie controls
- **OWASP Secure Agent Playbook & Agentic Skills Top 10** (`OWASP/secure-agent-playbook`, `owasp/www-project-agentic-skills-top-10`) — MCP, plugin, and prompt-injection checks
- **Community `security-audit-skill` pattern** (`lufox-digital/security-audit-skill`) — structured multi-phase workflow & standardized finding/remediation template
