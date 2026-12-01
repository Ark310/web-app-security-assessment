# Web App Security Assessment: Methodology & Templates

> A reusable, OWASP-aligned methodology and document kit for running an **authorized** security
> assessment of a web application: rules of engagement, test checklist, severity model, finding and
> report templates, and example scanner configuration.

![OWASP WSTG](https://img.shields.io/badge/OWASP-WSTG%20v4.2-000000?logo=owasp&logoColor=white)
![CVSS](https://img.shields.io/badge/severity-CVSS%203.1%20%2F%204.0-orange)
![ZAP](https://img.shields.io/badge/scanner-OWASP%20ZAP-00549E)
![Templates](https://img.shields.io/badge/content-methodology%20%26%20templates-informational)
![License](https://img.shields.io/badge/license-MIT-green)
![Built with Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-D97757?logo=anthropic&logoColor=white)

---

> ## 🔒 Why the actual assessment is not here
> This kit came out of an **authorized assessment of a production support portal's staging
> environment** (September 2026). The assessment itself cannot be published for security reasons:
> the scope, target hosts, endpoints, findings, evidence, payloads, scanner output and report
> stay confidential, now and after remediation.
>
> What *is* published is the reusable part: **how** the assessment was planned, run, rated and
> reported. Every target in this repo is a placeholder (`staging.example.com`), and nothing here
> describes a real system's weaknesses.

---

<!-- showcase:banner:start -->
> 🧭 Part of **Abdul Raqeeb Khatri's portfolio**: [📂 Hub](https://github.com/Ark310/portfolio) · [🌐 Site](https://portfolio.khatris.ca) · [💼 Experience](https://github.com/Ark310/experience)
<!-- showcase:banner:end -->

## Overview

Support teams often inherit a customer-facing web portal with no security baseline. This kit turns
a one-off pentest into a **repeatable process** that a small team can run against its own
application, with the paperwork a client or auditor expects:

1. **Agree the rules**: written authorization, scope, timing, data handling and stop conditions.
2. **Test methodically**: an OWASP WSTG-aligned checklist, run manually and with scanners.
3. **Rate consistently**: CVSS base score, adjusted for business context.
4. **Report usefully**: executive summary, per-finding write-ups with remediation, and a retest plan.

<!-- showcase:why-impact:start -->
## 💡 Why I Built It

Support teams often inherit a customer-facing portal with no security baseline, and a one-off pentest doesn't leave a repeatable process behind.

## 📈 Impact

- Turns one assessment into a reusable kit: rules of engagement, checklist, severity model and report template.
- Findings are rated consistently with CVSS, adjusted for business context.
- The real engagement stays confidential; only the generalized method is public.

`OWASP WSTG` · `CVSS-rated`
<!-- showcase:why-impact:end -->

## What's inside

| Path | What it is |
|---|---|
| [`templates/rules-of-engagement.md`](templates/rules-of-engagement.md) | Authorization, scope, engagement model, environment parity, schedule, contacts, data handling and stop conditions, to fill in and sign before testing |
| [`methodology/testing-checklist.md`](methodology/testing-checklist.md) | Phase-by-phase checklist mapped to OWASP WSTG categories |
| [`methodology/severity-model.md`](methodology/severity-model.md) | How findings are rated: CVSS base score and OWASP Top 10 mapping, conditional and carried findings, then business-context adjustment and SLA |
| [`methodology/isolated-test-instance.md`](methodology/isolated-test-instance.md) | Passive vs. active: when intrusive tests need an isolated, synthetic-data clone, and what to report until one exists |
| [`templates/finding.md`](templates/finding.md) | One-finding write-up template (description, impact, evidence handling, remediation, retest) |
| [`templates/assessment-report.md`](templates/assessment-report.md) | Full report skeleton: executive summary, scope, method, findings table, pending active tests, priority roadmap, remediation plan |
| [`config/zap-automation.example.yaml`](config/zap-automation.example.yaml) | OWASP ZAP Automation Framework plan for an authenticated baseline scan (placeholders only) |

## Methodology at a glance

```mermaid
flowchart LR
    A[Pre-engagement<br/>RoE signed, scope frozen] --> B[Recon & mapping<br/>passive, then crawl]
    B --> C[Automated baseline<br/>ZAP, dependency and TLS checks]
    C --> D[Manual testing<br/>auth, access control, input, logic]
    D --> E[Triage & rating<br/>CVSS + business context]
    E --> F[Report<br/>exec summary + findings]
    F --> G[Remediation<br/>owners and SLAs]
    G --> H[Retest<br/>verify and close]
```

- **Staging first, always.** Production is out of scope unless the RoE explicitly says otherwise.
- **Passive before active, and active only where it is safe.** Intrusive tests run only on an isolated
  instance with synthetic data. Until one exists, unconfirmed weaknesses are reported as *conditional*
  together with the test that would confirm them.
- **Least-damage testing.** No denial of service, no destructive payloads, no real customer data.
  Test accounts are created for the engagement and removed afterwards.
- **Evidence stays private.** Screenshots, requests and logs go to an access-controlled location
  named in the RoE, never into tickets, chat or a repo. `.gitignore` here blocks the usual
  evidence formats as a safety net.

## Getting started

```bash
git clone https://github.com/Ark310/web-app-security-assessment.git
cd web-app-security-assessment
```

1. Copy `templates/rules-of-engagement.md`, fill it in and **get it signed** by the system owner.
   No signature, no testing.
2. Work through `methodology/testing-checklist.md` and record results outside the repo.
3. Optional baseline scan: edit `config/zap-automation.example.yaml` (target, context, test user)
   and run it with ZAP's automation framework:
   `zap.sh -cmd -autorun config/zap-automation.example.yaml`
4. Rate each finding with `methodology/severity-model.md` and write it up with `templates/finding.md`.
5. Assemble `templates/assessment-report.md`, agree remediation owners, schedule the retest.

## Project Journey

| Date | Step |
|---|---|
| 2026-09-03 | Wrote the rules of engagement and scope, then ran the authorized staging assessment of a support portal (manual testing plus automated baseline). |
| 2026-09-04 | Triage, severity rating and the confidential report, using a Claude Code session to structure findings and remediation guidance. |
| 2026-09-24 | Generalized the process into this public kit. All engagement-specific content was left out. |
| 2026-10-13 | Follow-up staging review, done as static analysis of passive recon with no intrusive testing on the internet-facing host. Its lessons were folded in: the passive-vs-active rule, conditional and carried ratings, a wider checklist, and a roadmap-style report. |

## 🤖 Built with AI

- The assessment workflow and report structure were developed in **1 Claude Code session**
  (September 2026), with Claude helping organise the methodology, the severity rationale and the
  remediation write-ups. All testing decisions and every finding were made and verified by me.
- The October follow-up review was AI-assisted in the same way. Its findings stay confidential, and only
  the generic lessons are published here.
- This public kit was assembled with Claude Code. Commits carry a `Co-Authored-By: Claude` trailer.

Designed and built by Abdul Raqeeb Khatri, with Claude Code and Codex as AI pair-programmers.

## ⚖️ Responsible use

Only test systems you own or have **written permission** to test. Unauthorized testing is illegal
in most jurisdictions. These templates are provided for defensive, authorized assessments.

## License

[MIT](LICENSE) © 2026 Abdul Raqeeb Khatri

<!-- showcase:footer:start -->
---

<p align="center"><a href="https://github.com/Ark310/portfolio">← Back to the portfolio hub</a> · <a href="https://portfolio.khatris.ca">Interactive site</a> · <a href="https://github.com/Ark310/experience">Experience</a></p>
<!-- showcase:footer:end -->
