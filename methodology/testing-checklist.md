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
- [ ] Map **everything else served from the same host**: other apps on other paths, legacy predecessors, admin consoles (INFO-04)
- [ ] Review the shipped client bundle (JS source, source maps) for routes, role checks, feature flags and embedded keys (INFO-05)

## 2. Configuration & deployment (WSTG-CONF)
- [ ] TLS configuration, HSTS and certificate validity (CRYP-01, CONF-07)
- [ ] Security headers: CSP, X-Frame-Options / frame-ancestors, X-Content-Type-Options, Referrer-Policy (CONF-12, CONF-14)
- [ ] HTTP methods allowed (CONF-06)
- [ ] Default, backup or unreferenced files and admin interfaces (CONF-04, CONF-05)
- [ ] Error handling doesn't leak stack traces or versions (ERRH-01, ERRH-02)
- [ ] Known-vulnerable components (dependency and version review)
- [ ] Version disclosure in response headers (`Server`, `X-Powered-By`, framework version headers) (INFO-02)
- [ ] Security headers are applied **site-wide at the server or edge**, so that every app on the host gets them and not only the newest one
- [ ] Co-hosted or legacy applications: is anything unmaintained or end-of-life sharing the host, database or credentials with the app in scope? (CONF-01)
- [ ] Debug and trace handlers disabled; framework default error pages replaced with generic ones (CONF-05, ERRH-01)

**Stack-specific: ASP.NET / IIS** (adapt the idea for other stacks)
- [ ] WebForms ViewState: MAC enabled, encryption on, and a strong, unique, secret `machineKey` that is not a default or copied one (deserialization class)
- [ ] `trace.axd` and `elmah.axd`-style handlers return 404, not 403
- [ ] `customErrors` on, `<deployment retail="true"/>` on non-dev servers, and `enableVersionHeader="false"`

## 3. Identity & authentication (WSTG-IDNT, WSTG-ATHN)
- [ ] Account enumeration via login, reset or registration responses (IDNT-04)
- [ ] Password policy and lockout / rate limiting (ATHN-03, ATHN-07)
- [ ] Password reset flow: token entropy, expiry, single use (ATHN-09)
- [ ] MFA enforcement and bypass paths, where offered (ATHN-11)
- [ ] Credentials only sent over TLS; no credentials in URLs (ATHN-01)
- [ ] Self-registration pages (including on legacy apps) are disabled unless they are intended (IDNT-02)
- [ ] Password fields carry `autocomplete="current-password"` / `"new-password"` so password managers work

## 4. Session management (WSTG-SESS)
- [ ] Cookie flags: Secure, HttpOnly, SameSite (SESS-02)
- [ ] Session fixation and rotation on login or privilege change (SESS-03)
- [ ] Logout and idle timeout invalidate the session server-side (SESS-06, SESS-07)
- [ ] CSRF protection on state-changing requests (SESS-05)
- [ ] Where session and refresh tokens live: prefer `HttpOnly; Secure; SameSite` cookies. Tokens in web storage are readable by any XSS (SESS-02, CLNT-12)
- [ ] Client-side "encryption" of stored tokens: if the key ships in the bundle, it is obfuscation, not protection

## 5. Authorization (WSTG-ATHZ)
- [ ] Horizontal access control: user A can't read or modify user B's objects (IDOR) (ATHZ-04)
- [ ] Vertical access control: lower roles can't reach admin functions or API routes (ATHZ-02, ATHZ-03)
- [ ] Directory traversal or file include on file parameters (ATHZ-01)
- [ ] Access checks enforced server-side, not only hidden in the UI
- [ ] Build a **per-role request matrix** (every role × every record-scoped and admin route, expected allow/deny) and keep it as an automated test in CI
- [ ] Tenant isolation: needs test accounts in **at least two organisations**. With one organisation only horizontal and vertical checks are possible, and the report should say so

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
- [ ] Client-controlled flags can't switch off a security control: e.g. a request header that opts out of payload signing or encryption must be ignored by the server, which enforces the policy itself (BUSL-02)

## 8. Client-side (WSTG-CLNT)
- [ ] Clickjacking protection (CLNT-09)
- [ ] CORS policy doesn't reflect arbitrary origins with credentials (CLNT-07)
- [ ] No secrets or sensitive data in client storage or JS bundles (CLNT-12)

## 9. API specifics
- [ ] Authentication required on every non-public route
- [ ] Mass assignment and excessive data exposure in responses
- [ ] Consistent authorization between the UI and the API
- [ ] If the API requires request signing or payload encryption, test through the real client (browser-driven) rather than asking for a bypass, and confirm separately that unsigned or unencrypted requests are rejected

## 10. Passive vs. active: where each test may run
- [ ] Classify every remaining test as **passive** (observation, static review of recon and bundles) or **active / intrusive** (injection, brute force, data-modifying, deserialization)
- [ ] Run active tests only on an **isolated** instance; see [`isolated-test-instance.md`](isolated-test-instance.md)
- [ ] Findings that can't be confirmed passively are reported as **conditional**, with the isolated test that would confirm them

## 11. Close-out
- [ ] Test accounts disabled; test data removed
- [ ] Findings rated (`severity-model.md`) and written up (`templates/finding.md`)
- [ ] Report delivered; remediation owners and dates agreed
- [ ] Retest scheduled
