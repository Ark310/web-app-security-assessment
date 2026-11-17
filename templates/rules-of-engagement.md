# Rules of Engagement: Web Application Security Assessment

> Fill in every `<placeholder>`. Testing starts only after the **Authorization** section is signed.
> Keep the signed copy with the engagement records, not in this repository.

## 1. Parties

| Role | Name | Contact |
|---|---|---|
| System owner (authorizes testing) | `<name, title>` | `<email / phone>` |
| Assessment lead | `<name>` | `<email / phone>` |
| Technical contact (ops/on-call) | `<name>` | `<email / phone>` |
| Escalation contact | `<name>` | `<email / phone>` |

## 2. Objective

`<one paragraph: why the assessment is happening, e.g. baseline before a release, client due-diligence request>`

## 3. Scope

**In scope**

| Asset | Environment | Notes |
|---|---|---|
| `https://staging.example.com` | Staging | Web UI and its API under `/api/` |
| `<additional asset>` | `<env>` | `<notes>` |

**Out of scope** (explicitly)

- Production environments and production data
- Third-party services the application calls (identity provider, email, payment, analytics)
- Denial-of-service, load or stress testing
- Social engineering, phishing and physical testing
- `<anything else>`

**Test accounts**: `<n>` accounts per role (`<roles>`), created for this engagement and disabled when it closes.
Passwords are handed over out-of-band and never written into this document.
For tenant-isolation testing, provide accounts in **at least two organisations**. Otherwise record that
only horizontal and vertical checks within one organisation are possible.

**Environment parity**: `<Is the target an exact clone of production? List the known differences
(extra apps on the host, different headers or builds), so findings can be labelled by production applicability.>`

## 3a. Engagement model

| Item | Agreed value |
|---|---|
| Knowledge | `<black-box / grey-box (accounts + some docs) / white-box (source)>` |
| Testing depth | `<passive only / active non-destructive / active + intrusive>` (intrusive only on an isolated instance, see `methodology/isolated-test-instance.md`) |
| Data on the target | `<synthetic / scrubbed with residual real data / real>`. Any personal data encountered is redacted in every output |
| Request signing / payload encryption | `<none / tested through the real client / bypass provided for tooling>` |
| Email delivery for reset flows | `<test mailbox provided / not provided: reset flows tested only up to the send step>` |
| WAF / allow-listing | `<tester IP allow-listed / tested as-is>` |

## 4. Schedule & windows

| Item | Value |
|---|---|
| Start / end | `<date>` – `<date>` |
| Testing window | `<days, hours, timezone>` |
| Automated scanning | `<allowed windows, max request rate e.g. 10 req/s>` |
| Status updates | `<daily / on critical finding>` |

## 5. Rules

1. Test only in-scope assets from the source IPs listed in section 8.
2. No destructive actions: no deleting or modifying other users' data, and no persistent changes
   beyond the test accounts.
3. Stop and notify the technical contact immediately if:
   - service degradation is observed,
   - real personal or customer data is exposed, or
   - a **critical** issue is confirmed.
4. Don't pivot beyond the application into internal networks.
5. Don't keep any real data you encounter. Record its existence only.
6. Credentials, tokens or keys found in the test environment are reported and are **never** used
   against any other environment.
7. If a precondition in this document is withdrawn (e.g. an isolated instance or a signing bypass), record the
   revision and its date here, and reduce the testing depth to match.

## 6. Data handling

- Evidence is stored in `<access-controlled location>`, encrypted at rest, and kept for `<period>`.
- Evidence never goes into tickets, chat tools or source control.
- Reports are shared only with the people listed in section 1.
- Test-account credentials are rotated or disabled at close.

## 7. Deliverables

- Executive summary and full report (`templates/assessment-report.md`)
- Per-finding write-ups (`templates/finding.md`) with remediation guidance
- Retest results after remediation

## 8. Tester details

| Item | Value |
|---|---|
| Source IP(s) | `<ip or range>` |
| Tools | OWASP ZAP, browser developer tools, `<others>` |
| User-agent tag | `<e.g. "SecAssessment-2026">`, so testing traffic can be identified in logs |

## 9. Authorization

By signing, the system owner confirms they are authorized to approve this testing of the assets
in scope, under these rules.

| | Name | Signature | Date |
|---|---|---|---|
| System owner | | | |
| Assessment lead | | | |
