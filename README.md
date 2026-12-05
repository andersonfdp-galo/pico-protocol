# PICO: Operational Integrity and Continuity Protocol

**A field-tested protocol for shipping production work with multiple AI agents without losing what was already approved.**

PICO (*Protocolo de Integridade e Continuidade Operacional*) came out of two real incidents in which AI-assisted deployments destroyed or regressed approved work. It defines who may build, who may verify, who may authorize, and what evidence is required before anything reaches production.

It is used day to day in a multi-agent setup where Claude Code, Codex and ChatGPT work on the same projects under one human decision-maker.

> **"I don't want regression when we are working to progress."** (the project owner)
>
> **"The wearer is not the inspector of the armor."** Builders and verifiers make sure it is sound before letting it pass.

## Why this exists

AI coding agents are fast, confident and, so far, unreliable narrators of their own work. In our projects we saw:

- A deploy that **wiped out finished work**. Recovery took about a month. ([case study](case-studies/01-deploy-wiped-approved-work.md))
- A deploy that **regressed two approved pages and published a file outside the approved package**. ([case study](case-studies/02-regression-and-unapproved-file.md))
- A file-writing tool that **answered "saved" while the file stayed unchanged**, twice. Only an independent read-back caught it.

The common root cause: **a tool's or agent's declaration was treated as evidence.** PICO replaces declarations with independent verification.

## Core rules

1. **Blocked by default.** Missing evidence means NO-GO.
2. **Nobody self-certifies.** Whoever executes is reviewed by someone else.
3. **The human decides; the human does not verify.** Agents and mechanisms check hashes, diffs and read-backs. The owner approves a specific, already-verified artifact.
4. **Authorization never compensates for a technical failure.** A failed gate or a disagreement between reviewers means NO-GO. Nobody asks the owner to "accept the risk".
5. **Rigor scales with reversibility, not with change size.** ([levels R1–R3](PROTOCOL.md#3-reversibility-levels))
6. **Read back from the real destination.** Check that what was approved is live **and** that what was removed no longer responds.

## Roles (cross-verification)

| Executes | Reviews |
|---|---|
| Codex | Claude Code (GARRA) + ChatGPT (CaciqueIA) |
| Claude Code (GARRA) | Codex + ChatGPT (CaciqueIA) |
| ChatGPT (CaciqueIA) plans, does not execute | Claude Code + Codex review the plan |
| Human owner (Cacique) | Decides and authorizes; never asked to verify |

The names are those of our reference setup. The pattern is model-agnostic: any agent, Grok included, can take any seat as long as **executor ≠ reviewer**.

## Contents

- [`PROTOCOL.md`](PROTOCOL.md): the full protocol
- [`checklists/pre-publish-8-questions.md`](checklists/pre-publish-8-questions.md): the 8 questions to answer before any publish, panel change or data operation
- [`templates/release-opinion.md`](templates/release-opinion.md): the Release Opinion the owner receives (GO / NO-GO in plain language)
- [`templates/release-manifest.md`](templates/release-manifest.md): binds the authorization to an exact commit and hash
- [`templates/agent-signature.md`](templates/agent-signature.md): the `PICO:` status line every agent message ends with
- [`case-studies/`](case-studies/): the incidents that shaped the protocol
- [`README.pt-BR.md`](README.pt-BR.md): Portuguese version

## Status

Version 1.4.2 (October 2026), applied in production web projects. Planned next: a single publish script with preflight, hash-bound authorization and postflight, plus negative tests (wrong destination, divergent artifact, missing backup, failing test, missing authorization), each of which must be refused.

## License

Documentation licensed under [CC BY 4.0](LICENSE).
