---
name: code-security-audit
description: Systematic code security and quality audit for web applications, full-stack projects, and API services after major refactors or before production deployment. Use when the user needs to (1) perform a post-refactor security review, (2) audit code for injection vulnerabilities, authentication flaws, data leaks, file upload risks, XSS/CSRF, dependency CVEs, race conditions, or deployment misconfigurations, (3) generate a structured security audit report with pass/fail/risk-accepted status for each item, (4) run a pre-merge or pre-deploy safety checklist. Supports Node.js, Python, and generic web stacks. Triggers on phrases like "security audit", "security check", "code review", "安全审查", "安全检查", "漏洞扫描", "post-refactor audit", "deploy check".
---

# Code Security Audit

Systematic security audit for web applications after major refactors or before production deployment.

## When to Use

- User requests a security/quality audit of their codebase
- Before merging a major refactor to main branch
- Before deploying to production
- User says any trigger phrase from the description

## Execution Strategy

**Always prioritize by severity:** 高危 → 必查 → 中危 → 建议. Do not waste time on 【建议】items until all 【高危】and 【必查】are cleared.

**Never fabricate results.** If you cannot verify an item (e.g., no access to production environment, cannot run the actual app), mark it "待验证" and note what the user needs to check manually.

## Pre-Audit Setup

1. **Identify tech stack:** Ask or infer from file structure (Node.js/Python/Go/Java/etc.)
2. **Identify project type:** Full-stack / backend-only / frontend-only / API service
3. **Mark inapplicable items:** Frontend checks (1-5-x) for backend-only; backend checks for static sites
4. **Load references** for the relevant modules below

## Audit Modules

Read the reference file for each module being audited. All 67 items are in these files:

- **Module 1 — Security Vulnerabilities:** `references/module-1-injection-auth.md`
  - Injection (SQL/NoSQL/Command/LDAP/XPath)
  - Authentication & Authorization (login coverage, password hashing, JWT/Session, horizontal/vertical privilege escalation, 2FA)
  - Sensitive Data Leaks (hardcoded secrets, `.env` protection, error/log sanitization, response minimization)
  - File & Path Security (upload validation, storage isolation, path traversal, static resource exposure)
  - Frontend Specifics (XSS output encoding, DOM XSS, CSRF, SRI, Clickjacking)
  - Dependency & Supply Chain (CVE scan, version locking, deprecated deps)

- **Module 2 — Functional Logic:** `references/module-2-functional.md`
  - Boundary & Exception Handling (input validation, null/edge cases, async catch, fallback, unified error handler)
  - Concurrency & Race Conditions (atomic operations, TOCTOU, idempotency, locking)
  - Business Logic Integrity (schema migrations, state machines, webhook signatures, infinite loops, transactions)
  - Configuration & Environment (env isolation, hardcoded cleanup, CORS whitelist)

- **Module 3 — Code Quality:** `references/module-3-quality.md`
  - Dead Code (commented blocks, unused modules, deprecated endpoints, debug statements, temp files)
  - Duplication & Over-engineering (repeated logic, unnecessary abstraction, unused CSS)
  - Performance (N+1 queries, streaming for large files, lazy loading, index coverage)

- **Module 4 — Git & Deployment:** `references/module-4-git-deploy.md`
  - Git History (secret leak scan, commit messages, large files)
  - Runtime Security (debug mode off, HTTP method restrictions, HTTPS+HSTS, security headers, port minimization, version hiding)

- **Module 5 — Execution Log Template:** `references/module-5-execution.md`
  - Copy the table structure to record results for all 67 items

- **Appendix — Tools & Commands:** `references/appendix-tools.md`
  - Recommended tools per tech stack
  - Quick shell commands for common checks
  - **Must-pass checklist** (one-strike veto items)

## Audit Workflow

### Step 1: Scope
Confirm with the user:
- What changed in this refactor? (new features, schema changes, new dependencies, new routes?)
- What is the tech stack?
- Is there a staging environment to test against?

### Step 2: Automated Scanning (if tools available)
Run applicable quick checks from `references/appendix-tools.md`:
- Dependency audit: `npm audit --audit-level=high` or `pip-audit`
- Git secret scan: `gitleaks detect --source . --verbose`
- Unused code: `depcheck` or `vulture`
- Static analysis: `eslint-plugin-security` or `bandit`

Record tool output verbatim for the report.

### Step 3: Manual Code Review
For each 【高危】and 【必查】item in Modules 1–4:
- Search the codebase using `grep`, file reads, or the user's IDE
- Mark: ✅ 通过 / ❌ 不通过 / ⏳ 待验证 / ⛔ 不适用
- For ❌ items: quote the problematic code snippet, explain the risk, suggest fix

### Step 4: Generate Report
Produce a structured Markdown report containing:

```markdown
# Security Audit Report — [Project Name]
**Date:** YYYY-MM-DD
**Scope:** [What was audited]
**Auditor:** AI Agent (code-security-audit skill)

## Executive Summary
- Total items: 67
- Passed: X | Failed: Y | Pending: Z | N/A: W
- **Blocking issues (must fix before deploy):** [list]
- **Accepted risks:** [list with justification]

## Findings by Module

### 1. Injection Vulnerabilities
| # | Item | Status | Evidence / Fix |
|---|---|---|---|
| 1-1-1 | SQL Injection | ✅ 通过 | All queries use `db.query('SELECT ... WHERE id = ?', [id])` |
| ... | ... | ... | ... |

## Must-Pass Veto Checklist
[ ] 1-1-1 SQL injection protected
[ ] 1-1-3 Command injection protected
[ ] 1-2-1 Auth coverage complete
[ ] 1-2-4 Horizontal privilege escalation prevented
[ ] 1-2-5 Vertical privilege escalation prevented
[ ] 1-3-1 No hardcoded secrets
[ ] 1-3-3 Production errors sanitized
[ ] 1-4-1 File upload validated
[ ] 1-5-1 / 1-5-3 XSS protected
[ ] 1-5-4 CSRF protected
[ ] 2-1-3 Async exceptions caught
[ ] 2-2-1 Atomic operations for critical fields
[ ] 2-3-2 State machine valid
[ ] 2-3-5 DB transactions consistent
[ ] 4-2-1 Debug mode off in prod
[ ] 4-2-4 HTTPS + HSTS enabled
[ ] 4-2-5 Ports minimized

## Recommendations (Priority Order)
1. **[高危]** Fix X before deployment
2. **[中危]** Address Y this sprint
3. **[建议]** Consider Z for next iteration

## Appendix: Tool Output
[Paste raw output from npm audit, gitleaks, etc.]
```

### Step 5: User Review
Present the report. Ask the user to:
- Confirm or dispute any "待验证" items
- Decide on risk acceptance for any acknowledged but unfixable issues
- Prioritize the remediation list

## Critical Rules

1. **Never mark a 【高危】item "通过" without evidence.** Either show the safe code pattern or flag it as unverified.
2. **Never ignore `console.log` or `debugger` in production code.** These are 【必查】and must be removed.
3. **If you find malware patterns** (credential harvesters, backdoors, exfiltration scripts), **stop the audit immediately**, remove the code, and alert the user per AGENTS.md safety rules.
4. **Do not leak secrets** found during the audit into the report or chat. Redact API keys, passwords, tokens with `[REDACTED]`.
5. **One-strike veto:** If any must-pass item (Appendix C in `references/appendix-tools.md`) fails, recommend blocking deployment until fixed.
