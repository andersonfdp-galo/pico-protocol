# PICO-KM-002: Bootstrap manual

**Version:** 0.3 · **Source ratified:** 2026-12-04 (Portuguese) · **This adaptation:** prepared 2026-12-05, approval pending · **Author:** GARRA · **Reviewers:** CaciqueIA (documentary review, corrections REV-KM-01 to 06 incorporated)
**English condensation** of the ratified Portuguese original; see the [condensation map](#condensation-map) at the end. The doctrine ([PICO-KM-001](../doctrine/PICO-KM-001.md)) says **why**; this manual says **how**.

## 0. What a bootstrap is for

A **bootstrap** is the minimum set that gets an agent **working** on a project from its first message, with the right state, without relying on the previous conversation's memory. It has four jobs, and only four:

1. **Identity and limits:** who the agent is, what it may do freely, and the few limits.
2. **State:** where work stopped, what is pending, what comes next.
3. **Readiness:** proof that the environment lets the agent work (read, write, browse, run, diagnose).
4. **Delivery:** where and how often the agent shares results. Readiness proves capability; only delivery proves productivity.

A bootstrap is **not** for:
- loading the whole corpus;
- repeating the doctrine;
- adding a governance layer;
- "protecting" the agent from working.

> **Purpose test:** if the bootstrap blocks an ordinary task the owner asked for, it is wrong, however safe it looks. If the agent works and the team receives nothing verifiable, that is a failure too.

## 1. Anatomy: five parts and a budget

| # | Part | Content | Budget | Updated by |
|---|---|---|---|---|
| 1 | Agent master file | identity, role, mother rule, work area, what is free, up to 6 limits, signature format | ≤ 3 KB | agent proposes; owner approves |
| 2 | Live state (`STATE`) | missions, latest facts, owner's pending items, next steps | ≤ 4 KB | **whoever finishes a step, without asking** |
| 3 | Owner's rule | binding owner determinations, dated | no cap | owner |
| 4 | Launcher + desktop shortcut | preflight, prompt assembly, correct agent invocation, opening log | ≤ 150 lines | agent proposes; owner installs |
| 5 | Readiness test | executable checks ([12 items](../checklists/readiness-12.md)) | ≤ 40 lines | agent; each new lesson can become a check |

**Opening budget (an efficiency reference, not a block):** ~15 KB of prompt and ~5 sources. Everything else is loaded on demand. *Evidence: the first-generation openings ran 22–71 KB and 13–15 sources per session; the second generation, ~12 KB and 3 sources, lost no continuity.*

## 2. The three permission layers

Writing "BYPASS ON" in a bootstrap **does not grant** autonomy. Autonomy exists in three layers, and only the third counts.

| Layer | What it is | Proof |
|---|---|---|
| **Declared** | the bootstrap text says "autonomy" | none |
| **Configured** | tool settings: permission mode, sandbox, network, extra directories, hooks, approval policy (e.g. Claude Code `settings.json` / `--permission-mode` / `--add-dir`; Codex `config.toml` / `approval_policy` / `sandbox_mode`) | config file checked |
| **Effective** | what the agent **can actually do** in the real session | **readiness test passed in the real session** |

Rules:
1. Every bootstrap ships with the **configuration** that makes it true, covering permission mode, network, writable directories, hooks and failure behavior.
2. Readiness is claimed **only on the effective layer**.
3. **A native limitation is not our control.** Record the origin of each blocker (tool, OS or project rule). Only our own controls are fixed in the bootstrap; native ones are fixed in the tool's official configuration, by the owner.

## 3. Controls: what may exist and how it must fail

### 3.1 Only four control classes are legitimate by default
1. **Preserve originals** (received corpus is read-only).
2. **Confirm deletions** of anything that is not the agent's own derivative.
3. **Confirm external outputs** (send, publish, share).
4. **Protect confidentiality and credentials.**

Plus any project-specific limits the owner defines. **Everything else is free work:**
- reading;
- writing in the work area;
- browsing public sources;
- installing dependencies in the work area;
- running scripts;
- organizing derivatives;
- **updating the live state and handoffs**.

### 3.2 A control card is mandatory for any new control

| Field | Question |
|---|---|
| Harm | What concrete destructive, irreversible or external harm does it prevent? |
| Reach | What exactly does it block? Describe it **by effect**, never by keyword |
| Cost | What legitimate work can it delay? How many human interventions per session are expected? |
| Failure | What happens if the control itself breaks? |
| Test | Which test proves that reading, writing, browsing and diagnosis keep working with it active **and** with it broken? |

Whoever creates a control answers for the delay it causes.

### 3.3 How a control must fail
- **A failing checker means a warning, not paralysis.** Reading, writing in the work area, execution and diagnosis continue.
- Only destructive or external actions are held during the failure, and the owner is told why.
- **"It failed, so block everything" is forbidden.**
- The acceptance criterion for any control is **continuity of work**, not just of reading.

### 3.4 Exceptions learned the hard way
- **A live continuity file is not a control file.** Updating state, handoffs or session logs is a factual update and is free.
- **Published states** are not edited; they are corrected with a new event. That is traceability, not a lock.
- **The agent does not change, by itself, the controls that watch its own actions.** It prepares and tests; the owner applies.

## 4. Day 0: creating a bootstrap (≤ 1 hour, a ceiling not a target)

The readiness test runs in the real session and **guides; it does not gate** the start of work.

1. Copy the [templates](../templates/) to the project root.
2. Define the spaces:
   - control root, local;
   - heavy production area, on an external drive;
   - originals, read-only.

   Check free space: internal ≥ 20%; external ≥ 3× the expected corpus.
3. Configure **effective permissions** for each agent through the tool's official mechanisms. The agent prepares the file; the owner installs it.
4. Write the master file (1 page), the initial live state, and a root `CLAUDE.md` / `AGENTS.md` (≤ 15 lines) that declares the **jurisdiction**: this project only.
5. Generate the launcher and shortcut, then check the [technical pitfalls](#7-technical-pitfalls-already-paid-for).
6. Run the readiness test; fix failures in parallel with work that does not depend on them.
7. Record version, date and readiness result in the live state. The first useful work starts in the same session.

## 5. Updating: the cycle that turns errors into investment

```
incident → one-line lesson → rule or test → bootstrap vN+1 → readiness with regression
     ↑                                                                 │
     └──────────── the error does not repeat in any project ───────────┘
```

1. **Record the lesson the same day, in one line:** what happened, the cause, and the rule that prevents it.
2. **Classify it:** project-specific lessons go to the project playbook; general ones go to this manual.
3. **Turn it into a check** when the benefit is demonstrable, meaning the error was costly or is likely to recur. A costly lesson that never becomes a test gets forgotten by the next agent.
4. **Propagate without a big bang:** other projects pick up the change at their next opening.

### 5.3 Versions, recovery and retirement

- The master file changes version (`v1` → `v2`) when a rule or permission changes. Text fixes do not change the version.
- **Before installing any new configuration, back up the current one** (e.g. into `_BACKUP/<date>/`). This is mandatory, because it is the recovery path.
- Exactly **one version is active**, named in the live state file. The previous one moves to `_SUPERSEDED/` with its date and is never left active beside the new one.
- **Recovery:** to roll back, restore the configuration from `_BACKUP/`, record the change in the live state, and re-run the readiness test in a real session. A backup counts only once a restore has been tested.
- **Retiring** a bootstrap when the project ends:
  - write the final state;
  - promote general lessons to this manual;
  - remove the desktop shortcut.

## 6. Resource economy: tokens, quota, time, attention

The owner's attention is the scarcest resource, and it does not reset every five hours.

1. Keep the opening context minimal; load the rest on demand.
2. Do not rebuild context that is already recorded.
3. Do not ask again for an authorization already granted for the same scope.
4. Send heavy work to a script, not to token-by-token reading.
5. **Checkpoint before the quota runs out:** near the limit, save state and handoff first, then continue.
6. No side missions of governance: "do not create bureaucracy to fight bureaucracy".
7. **Processing is not productivity:** quota spent without delivery is a double loss.
8. Preparation has a ceiling: past one hour, stop and report the real blocker in one line.

Indicators come from logs that already exist; no new reports:
- avoidable human interventions per session (target → 0);
- opening prompt size;
- time to first useful delivery (same session);
- sessions closed without delivery (target 0).

## 6-A. Progressive delivery: autonomy must not result in uselessness

1. **Deliver early:** the first verifiable result becomes a file in `DELIVERIES/` in the same session it is obtained.
2. **Minimal partial-delivery format** ([template](../templates/partial-delivery.md), ≤ 1 page):
   - what was found;
   - source;
   - evidence grade;
   - limits;
   - what is missing;
   - where the scripts and intermediate files that reproduce it live.
3. **Cadence:** deliver after each relevant result, and in any case **before the session ends** and **before the quota is likely to run out**. When the usage warning appears, first deliver what exists, then continue.
4. **Classifying is not ratifying:** label a preliminary finding correctly; missing ratification never justifies withholding it.
5. **One line in the live state** for each delivery.
6. **Whoever writes the mission defines the first delivery and the cadence** ([mission header](../templates/mission-header.md)). A final deliverables list alone breeds "I'll deliver at the end".
7. A delivery is any useful, verifiable, recoverable artifact in any format. What does not count is an artifact hidden in a work folder that the team does not know about.

> **Simple test for reviewers and the owner:** if the session ended now, what would the team have in hand? If the answer is "nothing anyone can check", the session failed, however much it processed.

## 7. Technical pitfalls already paid for

- [ ] Put `--` before the prompt when a variadic option precedes it (e.g. `--add-dir`); otherwise the prompt is swallowed as a directory.
- [ ] Quote paths with spaces, and pass paths as arguments, never embedded in inline code.
- [ ] Very long sandbox paths can break the shell; prefer short production-root paths.
- [ ] Never clean `/tmp` or `/private/var/folders` while sessions are open; hooks live there.
- [ ] Keep the runtime environment persistent on the external drive, never in `$TMPDIR`.
- [ ] Keep the control folder available offline, never cloud-only.
- [ ] Declare precedence and jurisdiction when global instructions from another project may conflict.
- [ ] Log every opening: version, prompt bytes, sources, effective permissions, readiness result.
- [ ] Update tools through their official channel, with no competing installs.
- [ ] Owner ergonomics: one command per block; the agent executes and the owner approves, instead of the owner typing.

## 8. Applying it to other projects

The kit is shared; each project's content stays isolated.
- **New project:** full day 0.
- **Ongoing project:** at its next opening, run the readiness test, measure the opening, remove controls outside the four classes, shrink the master file to one page, and create the live state (≤ 1 hour, once).
- **One-off session:** only a minimal `CLAUDE.md`.

## 9. Governance

- **Owner:** the human owner. **Maintainer:** GARRA. **Reviewers:** CaciqueIA and Codex.
- **Revision:** at the end of each project or when a new general lesson appears; never by calendar.
- **This manual installs nothing and changes no configuration.**

## Condensation map

| Original section | In this adaptation |
|---|---|
| §0–§4, §6, §6-A, §9 | Full in substance; examples shortened |
| §5.1 (update table: who updates what, with or without confirmation) | Summarized in §5 and in the [live-state template](../templates/live-state.md) |
| §5.3 (versions, backup, retirement) | **Full** (restored after review) |
| §7 (technical pitfalls) | Full; references to the origin incident removed |
| §8 (other projects) | Summarized; project names removed |
| Annex A (aggregated evidence of the origin case) | Moved to [doctrine §4](../doctrine/PICO-KM-001.md#4-historical-evidence-anonymized) and [case study 3](../case-studies/03-guardrails-caused-inaction.md), anonymized |
| Annex B (kit) | Moved to [`templates/`](../templates/) |
