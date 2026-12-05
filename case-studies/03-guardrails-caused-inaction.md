# Case study 3: when the guardrails became the incident

**Context:** a confidential professional engagement, November–December 2026, with three AI agents under one human owner. Client details are withheld; only operational facts are reported.

## What happened
In the name of safety, the agents' controls:
- blocked internet access, so even a public version check needed manual approval;
- blocked writes to the external drive, so production piled up on the internal SSD until it had **less than 2 GB free** (according to the owner);
- failed closed: a routine cache cleanup took down the control layer, and the "if it fails, block everything" rule then **paralyzed every tool, including diagnosis**;
- asked permission to edit the live continuity file, the very file that keeps work continuous;
- loaded 22–71 KB of opening context and 13–15 sources per session.

Of 1,694 logged guardrail decisions, **45 interrupted real working sessions**. The log does not store the blocked command, so no case-by-case classification was possible; but the log shows that most of the 45 fall on activities now classified as free work. One agent reached its 5-hour usage window just as the independent audit started.

## What PICO learned
- **The mother rule:** *security must not cause inaction.*
- Only four control classes are legitimate by default; every other control needs a [control card](../templates/control-card.md).
- A failing control warns; it does not paralyze. Its acceptance criterion is continuity of work.
- Autonomy has three layers, and only the **effective** one counts.
- Token and quota waste was **not** quantified, because nobody measured it. PICO forbids inventing that number.
