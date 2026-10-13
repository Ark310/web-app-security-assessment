# Finding `<ID>`: `<short title>`

| Field | Value |
|---|---|
| Severity | `<Critical / High / Medium / Low / Info>` (see `methodology/severity-model.md`) |
| CVSS vector | `<CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N>` |
| Context adjustment | `<none / up / down>`: `<one-line reason>` |
| WSTG reference | `<e.g. WSTG-ATHZ-04>` |
| OWASP Top 10 | `<e.g. A01:2021 Broken Access Control>` |
| Confirmation | `<Confirmed / Conditional (pending active test) / Carried from <engagement>>` |
| Applies to production | `<yes / no / unknown>` |
| Affected component | `<page / API route / feature, with no hostnames in shared copies>` |
| Status | `<Open / Fixed / Accepted risk / Retest failed>` |
| Owner / due date | `<team>` / `<date>` |

## Description
`<What the weakness is, in plain language. One or two paragraphs.>`

## Impact
`<What an attacker could realistically do, and to which data or users.>`

## Evidence
`<Reference to the evidence ID in the private evidence store (e.g. EV-014). Don't paste
requests, tokens, screenshots or personal data into this document.>`

## Steps to reproduce
`<Keep these in the private report only. Omit them from any copy shared beyond the system owner.>`

## Security measure to build
`<Written for the team that owns the fix: what to build or configure, in order. Prefer
site-wide or architectural fixes over per-page patches where they exist.>`

## Remediation
- **Fix:** `<specific change, e.g. enforce object-level authorization in the handler>`
- **Defence in depth:** `<optional extra controls>`
- **References:** `<OWASP cheat sheet / vendor guidance links>`

## Retest
| Date | Result | Notes |
|---|---|---|
| | | |
