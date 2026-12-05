# PICO Protocol, v1.4.2

## 1. Scope

PICO applies to every action that can change what users see or what the system stores:

- code and page deploys;
- database migrations and data operations;
- changes made through dashboards and consoles (DNS, analytics, search consoles, access control);
- deletion, moving or overwriting of approved content.

It binds every participant equally: AI agents and humans.

## 2. Principles

- **Blocked by default.** If evidence is missing, the answer is NO-GO.
- **No silent loss.** Losing approved content, functionality or configuration requires explicit authorization and can never be a side effect of another change.
- **Declarations are not evidence.** "Deployed", "saved" or "tests passed" from a tool or agent count only after independent read-back.
- **Nobody self-certifies.**

## 3. Reversibility levels

| Level | Examples | Why | Requirement |
|---|---|---|---|
| **R1**: reversible in minutes | Worker/server code, HTML, CSS, pages | Platform keeps previous versions and supports rollback | Automated gates + owner OK bound to the hash |
| **R2**: reversible with loss | Database contents | Point-in-time restore **overwrites everything**, including legitimate data written after the snapshot | Export before; test migration on a copy; reconciliation plan |
| **R3**: hard or impossible to reverse | DNS, secrets, access policies, bot protection, e-mail recipients, content that exists on a single machine | No undo button | Forbidden to agents; owner only, logged |

A code rollback does **not** roll back data or bindings, so R2 needs its own backup.

A one-character HTML fix is R1 and clears automated gates in minutes. A two-line database migration is R2 and goes through the full rite. Rigor follows reversibility, not size.

## 4. Roles

- **Executor:** builds the change and produces the package. Never reviews their own work.
- **Independent reviewers (two):** verify the package against the approved scope, hashes and inventory.
- **Owner:** decides and authorizes. Does not check hashes, read code or inspect preflight, in-flight or postflight results. No agent asks the owner to.
- **Mechanism:** scripts and platform checks. Binding the owner's OK to the hash is the agents' and the mechanism's responsibility.

The owner's moment comes **after** publication: approving the result or auditing published content from a commercial, editorial or strategic angle. That audit never replaces the postflight.

## 5. Credential segregation

Any checklist can be bypassed while the developing agent holds production credentials. Therefore:

- the developing agent works **without** production deploy credentials;
- publishing uses a least-privilege token stored outside agents' reach (e.g. the OS keychain), triggered only by a command that runs the full preflight first;
- the human who authorizes is the one who releases.

## 6. Backups

- At least one verified copy of the current state **outside the local disk** (3-2-1 minimum: private remote repository at every release, database export stored off-volume).
- A backup counts only after a restore test in an isolated environment.

## 7. Release flow

1. **Preflight:** answer the [8 questions](checklists/pre-publish-8-questions.md). Any "no" or "don't know" means NO-GO.
2. **Clean package:** built from a clean export of the approved commit, never from the working folder.
3. **Inventory:** path, size and hash of each file must match the commit. Extra, missing or different files mean NO-GO.
4. **Diff against production:** only authorized changes; nothing approved disappears. For editorial changes, include an automated link comparison by destination, surface and position, plus a real-click test of navigation.
5. **Two independent reviews**, then the [Release Opinion](templates/release-opinion.md) to the owner.
6. **Owner authorizes this hash and this destination** ([manifest](templates/release-manifest.md)). If the live version changed since approval, the approval is void.
7. **Publish.**
8. **Postflight read-back** from the real destination, done by two independent verifiers: approved content present, removed content gone, hashes match.

## 8. Dashboard actions

Each dashboard action is logged: who asked, what changed, how to undo it. R3 dashboard actions stay with the owner.

## 9. Agent signature

Every agent message ends with a `PICO:` status: `n/a` · `pending` · `verified — [evidence]` · `NO-GO — [reason]`. See [template](templates/agent-signature.md).

## 10. Version history

- v1.0 (2026-10-09): adopted after the regression incident; six refinements (credential segregation, reversibility levels, off-disk backup, hash-bound authorization, dashboard actions, read-back over declarations).
- v1.3–v1.4.2 (2026-10-11): owner decides but does not verify; Release Opinion; editorial navigation gates; agent signature.
