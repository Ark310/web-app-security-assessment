# Security Assessment Report: `<Application name>`

| | |
|---|---|
| Classification | **Confidential**. Distribution is limited to the parties in the RoE |
| Environment | `<Staging>`, applies to production: `<yes / partly / no>` |
| Method basis | `<active testing / passive review of recon and client bundles / both>` |
| Assessment window | `<date>` – `<date>` |
| Version | `<1.0>`, `<date>` |
| Prepared by | `<name>` |

---

## 1. Executive summary

`<Three to five sentences for a non-technical reader: what was tested, the overall posture, the
most important risks, and what should happen next.>`

| Critical | High | Medium | Low | Info |
|:-:|:-:|:-:|:-:|:-:|
| `<n>` | `<n>` | `<n>` | `<n>` | `<n>` |

**Top priorities**
1. `<finding ID + one line>`
2. `<finding ID + one line>`
3. `<finding ID + one line>`

## 2. Scope & approach

- **In scope:** `<assets, roles tested>`
- **Out of scope:** `<as per RoE>`
- **Approach:** OWASP WSTG-aligned manual testing (`methodology/testing-checklist.md`) plus an
  authenticated automated baseline (OWASP ZAP). Severity per `methodology/severity-model.md`.
- **Limitations:** `<time box, features unavailable in staging, accounts not provided>`

## 3. Findings overview

| ID | Title | Severity | CVSS | OWASP | Component / app | Confirmed? | Status |
|---|---|---|---|---|---|---|---|
| F-01 | `<title>` | `<sev>` | `<score>` | `<A0x>` | `<component>` | `<yes / conditional / carried>` | Open |

*Conditional* means rated at its worst credible case and waiting for an active test (section 6).
*Carried* means confirmed in an earlier engagement on the same codebase and still present.

## 4. Detailed findings

`<One section per finding, using templates/finding.md. Each one reads
Weakness -> Evidence -> Risk (CVSS + OWASP) -> Security measure to build.>`

## 5. Positive observations

`<Controls that worked well. Worth recording so they aren't regressed.>`

## 6. Pending active tests

`<Tests that could not be run safely on this environment, and the isolated instance they need
(see methodology/isolated-test-instance.md).>`

| Finding | Test that confirms it | Environment needed |
|---|---|---|
| F-0x | `<e.g. per-role request matrix across record-scoped routes>` | `<isolated clone, synthetic data>` |

## 7. Priority roadmap

`<Ordered by risk reduction per effort, not by ID. Group quick configuration wins (headers,
error pages, version disclosure) so they ship together, and put architectural fixes first when they
carry the biggest blast radius.>`

1. `<finding IDs + one line>`
2. `<finding IDs + one line>`

## 8. Remediation plan

| ID | Owner | Target date | Retest date |
|---|---|---|---|
| F-01 | `<team>` | `<date>` | `<date>` |

## 9. Retest results

`<Filled in after remediation: per finding, fixed / not fixed, with the date.>`

## Appendix A: Checklist coverage
`<Summary of checklist sections tested, and not tested with reasons.>`

## Appendix B: Tools
`<Tool names and versions.>`

---

*Data-handling statement: `<This report contains no customer personal data, passwords or live secret keys.
Any credential-like string quoted is explained and non-secret.>`*
