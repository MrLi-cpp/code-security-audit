# Code Security Audit

A systematic code security and quality audit skill for AI agents (OpenClaw / Codex / Claude Code). Designed to run after major refactors or before production deployment.

**67 audit items** across 5 modules, with **17 must-pass veto checks** that block deployment if failed.

---

## 📦 Structure

```
code-security-audit/
├── SKILL.md                              ← Core workflow & reporting guide
└── references/
    ├── module-1-injection-auth.md        ← Injection, Auth, Data Leaks, Files, Frontend, Dependencies (29 items)
    ├── module-2-functional.md            ← Boundaries, Concurrency, Business Logic, Config (16 items)
    ├── module-3-quality.md               ← Dead Code, Over-engineering, Performance (11 items)
    ├── module-4-git-deploy.md            ← Git History & Deployment Security (9 items)
    ├── module-5-execution.md             ← 67-item execution log template
    └── appendix-tools.md                 ← Tool list, shell commands, must-pass checklist
```

---

## 🎯 Coverage

| Module | Focus | Items |
|--------|-------|-------|
| **1** | Security Vulnerabilities | 29 |
| **2** | Functional Logic & Bugs | 16 |
| **3** | Code Quality & Dead Code | 11 |
| **4** | Git & Deployment | 9 |
| **5** | Execution Log Template | 2 (template) |

### Module 1 — Security Vulnerabilities

- **Injection:** SQL, NoSQL, Command, LDAP/XPath
- **Authentication:** Login coverage, password hashing (bcrypt/Argon2), JWT/Session security, horizontal/vertical privilege escalation, 2FA
- **Sensitive Data:** Hardcoded secrets, `.env` protection, error/log sanitization, response minimization
- **File & Path:** Upload validation (type/size/magic number), storage isolation, path traversal, static resource exposure
- **Frontend:** XSS (output encoding & DOM-based), CSRF, SRI, Clickjacking
- **Dependencies:** CVE scanning, version locking, deprecated deps

### Module 2 — Functional Logic

- **Boundary & Exception:** Input validation, null/edge cases, async exception catching, fallback strategies, unified error handling
- **Concurrency & Race Conditions:** Atomic operations, TOCTOU prevention, idempotency, optimistic/pessimistic locking
- **Business Logic:** Schema migrations, state machine validity, webhook signature verification, infinite loop prevention, database transactions
- **Configuration:** Environment isolation, hardcoded cleanup, CORS whitelist

### Module 3 — Code Quality

- Dead code, unused dependencies, deprecated endpoints, debug statements, temp files
- Duplicate logic abstraction, over-engineering, unused CSS
- N+1 queries, streaming for large files, lazy loading, index coverage

### Module 4 — Git & Deployment

- Git history secret scanning, commit message conventions, large file detection
- Debug mode off, HTTP method restrictions, HTTPS + HSTS, security headers, port minimization, version hiding

---

## ⚠️ 17 Must-Pass Veto Checks

Any single failure blocks deployment:

| # | Check |
|---|-------|
| 1-1-1 | SQL Injection protected (parameterized queries) |
| 1-1-3 | Command Injection protected |
| 1-2-1 | Login coverage complete |
| 1-2-4 | Horizontal privilege escalation prevented |
| 1-2-5 | Vertical privilege escalation prevented |
| 1-3-1 | No hardcoded secrets |
| 1-3-3 | Production errors sanitized |
| 1-4-1 | File upload validated |
| 1-5-1 / 1-5-3 | XSS protected (output encoding + DOM-based) |
| 1-5-4 | CSRF protected |
| 2-1-3 | Async exceptions caught (prevent crash) |
| 2-2-1 | Atomic operations for critical fields (inventory/balance) |
| 2-3-2 | State machine transitions valid |
| 2-3-5 | Database transactions consistent |
| 4-2-1 | Debug mode OFF in production |
| 4-2-4 | HTTPS + HSTS enabled |
| 4-2-5 | Ports minimized (no DB/Redis/admin public exposure) |

---

## 🛠️ Quick Commands

See `references/appendix-tools.md` for the full list. Here are the most common:

```bash
# Dependency audit
npm audit --audit-level=high              # Node.js
pip-audit                                  # Python

# Git secret scan
gitleaks detect --source . --verbose

# Unused code
depcheck                                   # Node.js
vulture . --min-confidence 80              # Python

# Deployment headers
curl -I -s https://your-domain.com
```

---

## 📝 Usage

1. Install as an OpenClaw / Codex skill
2. Trigger with phrases like:
   - *"帮我安全审查一下这个项目"*
   - *"security audit"*
   - *"deploy check"*
   - *"post-refactor audit"*
3. The agent will:
   - Identify your tech stack
   - Run automated scans (npm audit, gitleaks, etc.)
   - Perform manual code review for 【高危】and 【必查】items
   - Generate a structured Markdown report with pass/fail/risk-accepted status

---

## 📄 License

MIT
