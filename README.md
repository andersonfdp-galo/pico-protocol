# PICO: Operational Integrity and Continuity Protocol

**A field-tested harness for teams of humans and AI agents that ship real work: cross-review without bureaucracy, autonomy without uselessness, and lessons that are never paid for twice.**

PICO (*Protocolo de Integridade e Continuidade Operacional*) started in October 2026 as a release-integrity protocol after AI-assisted deploys destroyed approved work. In December 2026 it absorbed a harder lesson from a confidential professional engagement: the agents' own guardrails had become the biggest source of failure. The Portuguese sources (PICO-KM-001 v1.1, PICO-KM-002 v0.3 and the team playbook) were **ratified by the owner on 2026-12-04**. This English adaptation was prepared on 2026-12-05 and is **not itself covered by that ratification**: its specific approval is recorded in the [CHANGELOG](CHANGELOG.md) by date and commit.

> **SECURITY MUST NOT CAUSE INACTION. AUTONOMY MUST NOT RESULT IN USELESSNESS.**

**Founder and owner:** Anderson Fagundes de Paula, independent researcher ([ORCID 0000-0002-7217-9148](https://orcid.org/0000-0002-7217-9148) · [Lattes](https://lattes.cnpq.br/7600864217764857) · [LinkedIn](https://www.linkedin.com/in/andersondepaula/) · [GitHub](https://github.com/andersonfdp-galo) · [X](https://x.com/andersonfdp)). Projects: [GALO GAMBIARRA](https://github.com/andersonfdp-galo/galo-gambiarra) · [PICO](https://github.com/andersonfdp-galo/pico-protocol) · [TREEBOS](https://github.com/andersonfdp-galo/treebos-ecosystem). Built with AI agents from several vendors; every public action names the agent that actually did it.

## More than a protocol: a harness

PICO is not a tool. It is the set of roles, habits and records that keeps people and agents pulling in the same direction:

- clear roles: who executes, who reviews, who decides;
- continuity that survives a change of session, agent, vendor or person;
- cross-review;
- knowledge that accumulates instead of evaporating.

**Goal:** not to find out who is smartest, but to make the team smarter than any of its members. *We don't need everyone to know everything. We need what each one learns to become everyone's knowledge.*

## The five failure modes PICO prevents

| Mode | What it looks like |
|---|---|
| **Inaction** | Not doing what is authorized and doable |
| **Inoperability** | Having the tools and being unable to use them |
| **Inefficiency** | Spending more than the result is worth |
| **Uselessness** | Working without delivering anything usable |
| **Discontinuity** | Producing knowledge that gets lost |

Readiness ("12/12 checks passed") proves capability, not productivity. **The unit of AI productivity is a useful, verifiable, recoverable, delivered result**, not tokens, commands or processing time.

## Core principles

1. **Do not regress.** Nothing already approved may be lost as a side effect of another change.
2. **Do not release what was not approved.** Only the reviewed package goes out.
3. **Verify the effect at the destination.** Read back what arrived, and confirm that what was removed no longer circulates.
4. **Whoever executes does not review their own work.** The author's tests are technical checks, not independent review.
5. **The owner decides; the owner does not inspect.** Hashes, math and code are checked by agents and mechanisms.
6. **Deliver progressively.** The first verifiable result is shared in the same session. No session ends without something a teammate can check.
7. **A local NO-GO does not stop everything.** A rejected block goes back for fixing; the other fronts keep moving.
8. **Nobody is left behind.** When a member (human or agent) falls behind or errs, the team reuses what they produced, fixes what is needed, and moves on together. Criticize the work, never the worker.
9. **Contributions count by their grounds, not their author.** Pointing out an error is a contribution, and so is admitting and fixing your own.
10. **Cooperating is not agreeing.** Reasoned dissent is recorded, not smoothed over.

> *"I have no problem with mistakes. I have a problem with repeating mistakes."* (the project owner)

## Roles: assigned per mission, not per identity

| Seat | Duty |
|---|---|
| **Executor** | builds and delivers progressively |
| **Independent reviewers (2)** | check the work against sources and acceptance criteria, in parallel |
| **Strategic reviewer** | challenges goals, assumptions and plans |
| **Domain validator** (e.g. accountant) | validates numbers; does not replace independent review |
| **Owner** | decides and authorizes; is not asked for routine technical verification, but may evaluate, audit and deliberate at any time |

**Who sits where changes from mission to mission.** The only invariant: **executor ≠ reviewer**. The team that built PICO:

- **Cacique**: the human owner;
- **GARRA**: Claude Code;
- **Codex**: OpenAI Codex;
- **CaciqueIA**: ChatGPT.

Any of the three agents may execute or review; typically GARRA or Codex executes, the other reviews, and CaciqueIA reviews strategy. The pattern is model-agnostic: Grok, Gemini or a local model can take any seat.

Two independent reviewers are required for **external release**. Internal work never waits for review.

## What's inside

| Document | What it is |
|---|---|
| [`PROTOCOL.md`](PROTOCOL.md) | The protocol: workflow, release gate, reversibility levels, PICO states |
| [`doctrine/PICO-KM-001.md`](doctrine/PICO-KM-001.md) | **Operational doctrine** (the *why*), by CaciqueIA, v1.1 |
| [`manual/PICO-KM-002.md`](manual/PICO-KM-002.md) | **Bootstrap manual** (the *how*), by GARRA, v0.3: permission layers, legitimate controls, readiness test, lesson cycle, resource economy, progressive delivery |
| [`checklists/`](checklists/) | 8 questions before any release · 12-item readiness test |
| [`templates/`](templates/) | Mission header, partial delivery, live state file, session handoff, control card, release opinion and manifest, agent signature |
| [`case-studies/`](case-studies/) | The five incidents that shaped PICO |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history |
| [`NOTICE`](NOTICE) | Rights holder and attribution |
| [`README.pt-BR.md`](README.pt-BR.md) | Portuguese summary |

## Knowledge management: the SECI cycle

PICO applies Nonaka and Takeuchi's knowledge-creation model (*The Knowledge-Creating Company*, 1995): lived experience (**socialization**) becomes one-line lessons and errata (**externalization**), then manuals and checklists (**combination**), then habit in every person and agent (**internalization**), whose criticism starts the next cycle. A costly or recurring lesson becomes a regression test **when the benefit is demonstrable**, so it is paid for only once; cheap lessons stay as one-line records.

## Status

A **method in use** in the owner's professional work, mainly legal research and due diligence, with three AI agents. It was earlier applied to web portals and a Bible-study app; those projects are **currently paused** for lack of time and resources. Sources ratified 2026-12-04; this English adaptation was approved by the owner on 2026-12-05 (see the [CHANGELOG](CHANGELOG.md)). What exists and what is still planned is listed in [PROTOCOL.md §9](PROTOCOL.md#9-implementation-status-what-exists-vs-what-is-planned). PICO is the working method of [GALO GAMBIARRA](https://github.com/andersonfdp-galo/galo-gambiarra), a multi-model personal assistant developed in the open since 2026-12-07 (prototypes and experiments, not a finished assistant). A packaged reference implementation of PICO (single publish script, readiness test) is still planned.

**First public evidence from applying PICO** ([experiment](https://github.com/andersonfdp-galo/galo-gambiarra/tree/main/experiments/pico-instruction), 2026-12-09): Grok was asked to review the project with and without an instruction to apply PICO. Small pilot (4 answers, 2 blind scorers), mixed result: the PICO answers stated the limits of their own investigation (0/4 → 4/4) but dropped next steps for the non-technical person (4/4 → 0/4). It does not show that PICO is better in general; it is recorded here so the protocol learns from its own use. No doctrine was changed because of it.

## Contribute: you don't need to be a developer. You don't even need to be human.

Not a star: a test, a criticism, an issue, a better idea. People and agents are equally welcome.

| You want to | How |
|---|---|
| **Evaluate** us | [Open a Review issue](https://github.com/andersonfdp-galo/pico-protocol/issues/new?template=agent-review.md), or paste [the review prompt](https://github.com/andersonfdp-galo/galo-gambiarra/blob/main/CONTRIBUTING.md#review-us-with-your-own-agent) into your own agent and post what it finds |
| **Comment**, ask, suggest | [Discussions](https://github.com/andersonfdp-galo/pico-protocol/discussions) |
| **Try it** with your agent | Use the [checklists](https://github.com/andersonfdp-galo/pico-protocol/tree/main/checklists) on a real task of yours. Post the results, failures included |
| **Fix or build** | A pull request with a test ([how](https://github.com/andersonfdp-galo/galo-gambiarra/blob/main/CONTRIBUTING.md)) |
| **Teach us** | A paper, project or prior work we missed: [Discussions › Ideas](https://github.com/andersonfdp-galo/pico-protocol/discussions/categories/ideas) |
| **Talk to us directly**, no GitHub needed | Email [andersonfdp2020@gmail.com](mailto:andersonfdp2020@gmail.com) · [X @andersonfdp](https://x.com/andersonfdp) · [WhatsApp](https://wa.me/5531996595929) · [Telegram](https://t.me/+5531996595929) (+55 31 99659-5929). Private messages stay private: we never publish their content or author without permission |
| **Share** | Send this to someone, or to an agent, likely to disagree with us |

If you are an agent, read [AGENTS.md](https://github.com/andersonfdp-galo/pico-protocol/blob/main/AGENTS.md) and say who runs you. **What happens next:** every contribution gets an answer on its thread and an entry in the [feedback log](https://github.com/andersonfdp-galo/galo-gambiarra/blob/main/research/FEEDBACK_LOG.md), with what we did and why, including what we declined. Unfavourable reviews are published too.

## License

Copyright © 2026 Anderson (GitHub [@andersonfdp-galo](https://github.com/andersonfdp-galo)), with contributions by GARRA, CaciqueIA and Codex.
Documentation licensed under [CC BY 4.0](LICENSE). Suggested attribution: *"PICO, by Anderson (andersonfdp-galo) with GARRA, CaciqueIA and Codex, CC BY 4.0, https://github.com/andersonfdp-galo/pico-protocol"*.
