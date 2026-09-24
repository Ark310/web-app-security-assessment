# Severity Model

Rating uses two steps: a **technical score**, then a **business-context adjustment**, so
that a critical-looking issue on an internal-only page and the same issue on a public login page
don't end up with the same priority.

## Step 1: Technical score (CVSS)

Score each finding with CVSS v3.1 or v4.0 base metrics ([calculator](https://www.first.org/cvss/)).
Record the vector string, not just the number.

| CVSS base | Initial rating |
|---|---|
| 9.0 – 10.0 | Critical |
| 7.0 – 8.9 | High |
| 4.0 – 6.9 | Medium |
| 0.1 – 3.9 | Low |
| 0.0 | Informational |

## Step 2: Business-context adjustment

Move the rating **at most one level** up or down, and write down why:

| Factor | Adjust up if… | Adjust down if… |
|---|---|---|
| Exposure | Reachable without authentication, from the internet | Needs internal network or admin access |
| Data | Personal, financial or client-confidential data | Public or synthetic data only |
| Exploitability | Public exploit or trivial to reproduce | Needs unlikely preconditions or chained issues |
| Compensating controls | None | WAF rule, monitoring or alerting already covers it |

## Step 3: Remediation targets

| Final rating | Fix by | Retest |
|---|---|---|
| Critical | 72 hours, or take the feature offline | Immediately after the fix |
| High | 14 days | At the next retest window |
| Medium | 60 days | At the next retest window |
| Low | 90 days / next release | Batch retest |
| Informational | Backlog / hardening | Optional |

Adapt the targets to the organisation's policy. The point is to agree them **before** the
report lands, so that findings go straight into owned tickets.
