# When active testing needs an isolated instance

Passive work (headers, page source, client bundles, enumeration of what is reachable) is safe on
almost any environment that is in scope. **Active and intrusive** tests are not: injection, brute force and
lockout, password-reset token analysis, data-modifying requests, file-upload abuse,
deserialization probes, and per-role access-control sweeps that create or change records.

## Decision rule

Run active tests **only** on an environment that meets all of these conditions:

| Condition | Why |
|---|---|
| **Synthetic data only**: no residual real names, even "scrubbed" ones | Intrusive tests read and write data, and anything real becomes a data-handling incident |
| **No shared database or credentials** with production or with other apps | A flaw exploited in staging must not reach production data |
| **Not internet-reachable**, or reachable only from the tester's allow-listed source | Stops anyone else using the weakened state while it is under test |
| **Restorable**: snapshot or backup taken before the window | Destructive side effects can be rolled back |
| **Same build as the target**, and differences are recorded | Findings have to transfer to the system that matters |

If the available "staging" fails any of these, which is common when it is internet-facing, has no
WAF, co-hosts other apps or shares a database, then **don't run the intrusive phases there**:

1. Finish the passive phases and report what they show.
2. Report the unconfirmed items as **conditional findings** (see `severity-model.md`).
3. In the report, list the exact tests that are waiting and the environment they need (template
   section "Pending active tests").
4. Ask the owner for an isolated clone. Once it exists, run the pending tests there and re-rate.

## Staging is not always a clone

Before testing, compare the target environment with production: same bundle hashes, same
response headers, same apps on the host. Label every finding with whether it **applies to
production**, because staging sometimes carries hardening that production lacks, or legacy apps that
production doesn't serve.

## Never cross environments

Credentials, tokens or keys found in a test environment are reported. They are never tried
against production.
