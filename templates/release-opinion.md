# Release Opinion: <project> / <release id>

**Recommendation:** GO | NO-GO

## What changes (plain language)
- ...

## Residual risks
- ...

## Evidence
| Check | Result | Evidence |
|---|---|---|
| Automated checks (tests, inventory, diff) | pass/fail | link or log |
| Independent reviewer 1 (<agent>) | pass/fail | report |
| Independent reviewer 2 (<agent>) | pass/fail | report |
| Backup and recovery | verified / missing | location + restore test |
| Reversibility level | R1 / R2 / R3 | |

## Technical identification (already cross-checked by reviewers)
- Commit: `<sha>`
- Package hash: `<sha256>`
- Destination: `<account / service / domain>`
- Live version before release: `<id>`

> If any check failed or reviewers disagree, the recommendation is NO-GO **for this package only**; other work continues. The owner is never asked to accept the risk of a failed package.
>
> Both reviews may run **in parallel**; neither waits for the other.
