# The PICO Protocol

It combines the release-integrity core (card v1.4.2, October 2026) with the PICO-KM annexes ([doctrine](doctrine/PICO-KM-001.md) and [bootstrap manual](manual/PICO-KM-002.md)). The Portuguese sources (PICO-KM-001 v1.1, PICO-KM-002 v0.3 and the team playbook) were **ratified by the owner on 2026-12-04**. This English adaptation was prepared on 2026-12-05 and is **not itself covered by that ratification**: its specific approval is recorded in the [CHANGELOG](CHANGELOG.md) by date and commit.

**Precedence:**
1. owner's rule;
2. PICO-KM-001 (doctrine);
3. PICO-KM-002 (manual);
4. agent master file;
5. domain playbook.

## 1. Mother rule

**SECURITY MUST NOT CAUSE INACTION. AUTONOMY MUST NOT RESULT IN USELESSNESS.**

Strong control exists only for what is **destructive, irreversible or external**. Everything else is free work.

## 1-A. Production is free; publication is gated

PICO was born to prevent regressions. It must never prevent progress.

| Stage | Regime |
|---|---|
| Research, production, experiments, tests, alternatives | **Free and parallel.** No authorization, no queue |
| Review | **Independent and parallel.** Reviewers work on candidates as they appear; nobody waits for a whole batch |
| Promotion inside the team | Acceptance criteria of the mission |
| Publication / external release, irreversible acts | **Gated:** two reviews + the owner's authorization |

- **Block only the affected component.** A NO-GO holds one package; every independent front keeps moving.
- **Synchronize only on real dependencies**, never because the harness was drawn in series.
- **Audit the harness itself.** Time spent waiting for approvals or for another agent, unnecessary blocks, and failure propagation are defects to remove, including in PICO.

## 2. What the harness does: seven dimensions

| Dimension | Purpose |
|---|---|
| Operational | Turn decisions into work actually delivered |
| Epistemic | Separate documents, third-party information, inferences, interpretations and gaps ([evidence scale F1–F5](#2-a-evidence-scale-f1f5)) |
| Critical | Let any member question anyone's work, with grounds |
| Educational | Turn explicit knowledge into individual and collective competence |
| Cooperative | Offset each member's limits with the others' strengths |
| Institutional | Make knowledge survive the change of people, agents and tools |
| Evolutionary | Carry lessons into the method of the next missions |

## 2-A. Evidence scale (F1–F5)

Every finding carries a grade:

| Grade | Meaning |
|---|---|
| **F1** | Document: a primary document supports it |
| **F2** | Public source or third-party information |
| **F3** | Inference drawn from F1/F2 |
| **F4** | Legal hypothesis or interpretation |
| **F5** | Gap: information needed and not available |

- **F1 means a document exists, not that its content is true.** A document can be wrong, forged or outdated.
- **Never promote F3 to F1 by repetition.** An inference repeated across reports is still an inference.
- The scale grades the **support** of a finding, not its importance.

## 3. Workflow

**READ → SNAPSHOT → DIFF → ADJUST → TEST → REPORT → SIGN**

1. **Read** the full current state (live document, published version, latest decisions).
2. **Snapshot**: keep a verified, hashed copy of the current state before touching it.
3. **Diff**: identify exactly what changes.
4. **Adjust**: a minimal, surgical change in a derived file. **Originals are never altered.**
5. **Test**: the author's technical checks (totals, counts, integrity, sensitive terms).
6. **Report**: what was done, evidence, failures, limits. Never claim execution or verification without proof.
7. **Sign** with the PICO state (§7).

A document the owner edited is never regenerated from scratch; changes are applied on top of the edited version. **A backup counts only after a restore test**; cloud sync is not proof of backup.

## 4. Autonomy

An authorized mission includes the ordinary, proportionate and reversible technical acts it needs, without asking again at each step:

- reading the corpus;
- searching public sources;
- writing derived files in the work area;
- running scripts;
- installing dependencies in the work area;
- updating the live state file.

**Specific authorization is still required for:**
- external sharing or publishing;
- deletions;
- irreversible changes;
- scope expansion;
- legal or business decisions.

Ordinary difficulties (large file, truncated output, unavailable tool) are solved by the executor, not by stopping. Declared autonomy is not real autonomy: see the [three permission layers](manual/PICO-KM-002.md#2-the-three-permission-layers).

## 5. Reversibility levels

| Level | Examples | Requirement |
|---|---|---|
| **R1**: reversible in minutes | code, pages, derived documents | Automated checks + owner OK bound to the hash (for release) |
| **R2**: reversible with loss | database contents (a restore overwrites newer data) | Export before; test on a copy; reconciliation plan |
| **R3**: hard or impossible to undo | DNS, secrets, access policies, outgoing e-mail, content that exists on one machine only | Agents may **prepare** and test freely; **authorization** is the owner's; **execution** after authorization may be done by an agent or by the owner, and is logged |

Rigor follows reversibility, not size: a one-character fix is R1, a two-line migration is R2.

## 6. Release gate (external circulation only)

Releasing means sending outside the team (counterparty, board, public, production).

- **Two independent reviewers**, neither of them the author.
- Diverging reviewers, missing evidence, or a package changed after review all mean **NO-GO**.
- Both reviews run **in parallel**; neither waits for the other.
- The owner intervenes at **two distinct moments**:
  1. **Before release: authorization.** On the basis of a plain-language [Release Opinion](templates/release-opinion.md), the owner authorizes **this** package for **this** destination ([manifest](templates/release-manifest.md)). This is a decision, not an inspection: hashes, diffs and tests have already been checked by the reviewers and the mechanism.
  2. **After release: evaluation.** The owner approves or audits the published result from a commercial, editorial or strategic angle. This evaluation never replaces the technical postflight read-back, which agents perform.
- Authorization never compensates for a technical failure; the owner is never asked to "accept the risk".
- **Human sovereignty without micromanagement:** the owner authorizes releases and irreversible acts once per package or scope, and is never asked to approve routine work.
- **Preflight:** answer questions 1–7 of the [checklist](checklists/pre-release-8-questions.md) before releasing, and record **how** the read-back will be done.
- **Postflight:** after releasing, perform the read-back (question 8) and record its **actual** result. A failed read-back triggers containment or correction; it is never answered in advance or retroactively.

## 7. PICO states (mandatory footer of every operational message)

- `PICO: n/a`: no deliverable involved.
- `PICO: pending`: delivered, awaiting independent review.
- `PICO: verified — [evidence]`: reviewed by two independent reviewers, evidence given.
- `PICO: NO-GO — [reason]`: rejected or blocked.

Never use "verified" to suggest a review that did not happen. Sign only work actually done by the signer.

## 8. Credentials and backups

- The developing agent works without production deploy credentials.
- Publishing uses a least-privilege token kept out of agents' reach and is triggered only after preflight.
- At least one verified copy of the current state lives off the local disk.
- **The agent does not alter, on its own, the controls that watch its own actions.** It prepares and tests; the owner applies. This is the only brake the agent keeps, and it blocks no work.

## 9. Implementation status (what exists vs. what is planned)

| Element | Status |
|---|---|
| Roles, cross-review, PICO states, 8 questions, reversibility levels | **In use** since Oct 2026 |
| Doctrine KM-001 and manual KM-002 (permission layers, four control classes, readiness test, progressive delivery) | **In use** since Dec 2026 (Portuguese sources ratified 2026-12-04) |
| Readiness test as scripts | **Exists** per project (project-specific, not published) |
| Single publish script with preflight, hash-bound authorization and postflight; negative tests (wrong destination, divergent artifact, missing backup, failing test, no authorization) | **Planned**, not implemented |
| Public reference implementation | **Planned.** PICO is the working method of [GALO GAMBIARRA](https://github.com/andersonfdp-galo/galo-gambiarra) (public since 2026-12-07), but no packaged implementation exists yet. First experiment applying PICO: [pico-instruction](https://github.com/andersonfdp-galo/galo-gambiarra/tree/main/experiments/pico-instruction) (2026-12-09, small pilot, mixed result) |

PICO today is a **method practiced by people and agents**, backed by per-project scripts. It is not yet a packaged tool.
