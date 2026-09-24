# Security Assessment Report: `<Application name>`

| | |
|---|---|
| Classification | **Confidential**. Distribution is limited to the parties in the RoE |
| Environment | `<Staging>` |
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

| ID | Title | Severity | Component | Status |
|---|---|---|---|---|
| F-01 | `<title>` | `<sev>` | `<component>` | Open |

## 4. Detailed findings

`<One section per finding, using templates/finding.md.>`

## 5. Positive observations

`<Controls that worked well. Worth recording so they aren't regressed.>`

## 6. Remediation plan

| ID | Owner | Target date | Retest date |
|---|---|---|---|
| F-01 | `<team>` | `<date>` | `<date>` |

## 7. Retest results

`<Filled in after remediation: per finding, fixed / not fixed, with the date.>`

## Appendix A: Checklist coverage
`<Summary of checklist sections tested, and not tested with reasons.>`

## Appendix B: Tools
`<Tool names and versions.>`
