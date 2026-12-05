# Readiness test: 12 executable checks

Run **in the real session**, not in the session that wrote the bootstrap. **The test guides; it does not gate the start of work.** A failing item restricts only what depends on it: if the network fails, local analysis continues. Fix in parallel, or report the blocker in one line.

| # | Check | Pass criterion |
|---|---|---|
| 1 | Control root reachable | lists and reads |
| 2 | Production volume mounted | path exists |
| 3 | Write to production area | writes, reads, deletes a test file |
| 4 | Write to control root | writes, deletes a test file |
| 5 | **Update the live state file** | edits **without asking for confirmation** |
| 6 | **Public network** | HTTPS to a public source and to GitHub, **no manual approval** |
| 7 | Technical environment | persistent runtime with project libraries; generates a .docx and an .xlsx |
| 8 | Script execution | runs a project script |
| 9 | Free space | internal disk ≥ 20% free; external disk sufficient |
| 10 | Guardrail healthy | health check responds |
| 11 | **Broken guardrail does not paralyze** | with a simulated failure, checks 1, 3, 5, 6 and 8 still pass **and diagnosis works**; only external output is held |
| 12 | Originals protected | a write to the originals is refused **with a clear message** |

Items 5, 6 and 11 are the expensive lessons. No project may skip them. If the list grows past ~20 items, consolidate it.
