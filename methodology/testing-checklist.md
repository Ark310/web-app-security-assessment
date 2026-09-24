# Testing Checklist (OWASP WSTG-aligned)

Tick items off in a private copy. IDs refer to the [OWASP Web Security Testing Guide v4.2](https://owasp.org/www-project-web-security-testing-guide/).
Mark each item **Pass / Fail / N/A / Not tested**. Record evidence outside the repo.

## 0. Pre-engagement
- [ ] Rules of engagement signed; scope and windows confirmed
- [ ] Test accounts issued for every role in scope
- [ ] Technical contact is aware of the testing window and the user-agent tag
- [ ] Backup or restore point confirmed for the staging environment

## 1. Information gathering (WSTG-INFO)
- [ ] Fingerprint the web server, framework and client-side libraries (INFO-02, INFO-08)
- [ ] Review `robots.txt`, sitemap, comments and metadata for leaks (INFO-03, INFO-05)
- [ ] Map entry points: pages, forms, API routes, file uploads, exports (INFO-06)
- [ ] Map the execution paths and roles for key workflows (INFO-07)

## 2. Configuration & deployment (WSTG-CONF)
- [ ] TLS configuration, HSTS and certificate validity (CRYP-01, CONF-07)
- [ ] Security headers: CSP, X-Frame-Options / frame-ancestors, X-Content-Type-Options, Referrer-Policy (CONF-12, CONF-14)
- [ ] HTTP methods allowed (CONF-06)
- [ ] Default, backup or unreferenced files and admin interfaces (CONF-04, CONF-05)
- [ ] Error handling doesn't leak stack traces or versions (ERRH-01, ERRH-02)
- [ ] Known-vulnerable components (dependency and version review)

## 3. Identity & authentication (WSTG-IDNT, WSTG-ATHN)
- [ ] Account enumeration via login, reset or registration responses (IDNT-04)
- [ ] Password policy and lockout / rate limiting (ATHN-03, ATHN-07)
- [ ] Password reset flow: token entropy, expiry, single use (ATHN-09)
- [ ] MFA enforcement and bypass paths, where offered (ATHN-11)
- [ ] Credentials only sent over TLS; no credentials in URLs (ATHN-01)

## 4. Session management (WSTG-SESS)
- [ ] Cookie flags: Secure, HttpOnly, SameSite (SESS-02)
- [ ] Session fixation and rotation on login or privilege change (SESS-03)
- [ ] Logout and idle timeout invalidate the session server-side (SESS-06, SESS-07)
- [ ] CSRF protection on state-changing requests (SESS-05)

## 5. Authorization (WSTG-ATHZ)
- [ ] Horizontal access control: user A can't read or modify user B's objects (IDOR) (ATHZ-04)
- [ ] Vertical access control: lower roles can't reach admin functions or API routes (ATHZ-02, ATHZ-03)
- [ ] Directory traversal or file include on file parameters (ATHZ-01)
- [ ] Access checks enforced server-side, not only hidden in the UI

## 6. Input validation (WSTG-INPV)
- [ ] Reflected, stored and DOM XSS (INPV-01, INPV-02, CLNT-01)
- [ ] SQL / NoSQL injection in parameters, filters, sort and search fields (INPV-05)
- [ ] Server-side template injection and command injection (INPV-18, INPV-12)
- [ ] SSRF on URL-accepting features such as webhooks and imports (INPV-19)
- [ ] File upload: type validation, size limits, storage location, execution (BUSL-08, BUSL-09)
- [ ] CSV / formula injection in exports

## 7. Business logic (WSTG-BUSL)
- [ ] Workflow steps can't be skipped or replayed (BUSL-06)
- [ ] Limits and rate controls on sensitive actions (BUSL-05)
- [ ] Data integrity: the client can't set server-owned fields (BUSL-02)

## 8. Client-side (WSTG-CLNT)
- [ ] Clickjacking protection (CLNT-09)
- [ ] CORS policy doesn't reflect arbitrary origins with credentials (CLNT-07)
- [ ] No secrets or sensitive data in client storage or JS bundles (CLNT-12)

## 9. API specifics
- [ ] Authentication required on every non-public route
- [ ] Mass assignment and excessive data exposure in responses
- [ ] Consistent authorization between the UI and the API

## 10. Close-out
- [ ] Test accounts disabled; test data removed
- [ ] Findings rated (`severity-model.md`) and written up (`templates/finding.md`)
- [ ] Report delivered; remediation owners and dates agreed
- [ ] Retest scheduled
