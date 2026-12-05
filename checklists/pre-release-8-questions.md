# Releasing outside the team: preflight (1–7) and postflight (8)

These questions gate **publication**, never production. Missing evidence is a failure.

## Preflight: before releasing

One "no" or "don't know" in questions 1–7 means **do not release this package yet**; all other work continues.

1. **Destination:** do I know exactly where it goes (person, group, counterparty, account, domain, database)?
2. **Version:** did I confirm, **immediately before** releasing, that it is the approved version (date, hash, live version ID)? If the live state changed since approval, the approval is void.
3. **Backup:** is the previous state preserved, off the local disk, and restore-tested?
4. **Clean package:** does it come from the approved version or commit, never from a draft or working folder? No temp files (`~$*`, `.DS_Store`), no drafts.
5. **Content:** do counts and totals match? No sensitive term or personal data where it should not be, including document metadata, headers, footers and comments?
6. **Diff:** did only what was authorized change, with nothing approved lost? For websites, add automated link comparison and real-click navigation tests.
7. **Authorization:** did the owner approve **this** package for **this** destination?

Also record **how** question 8 will be answered: which address, which check, and who performs it.

## Postflight: after releasing

8. **Read-back:** at the real destination, without the publisher's authentication, does the right version respond, and does removed content no longer respond? Record the **actual** result and evidence; never trust the tool's "ok".

If the read-back fails, contain or correct according to the case (rollback, withdrawal, erratum) and record it. Question 8 is never answered before the event, and never retroactively.

> *Lesson (2026-12-05, Codex review):* earlier versions required all eight answers before release, but question 8 can only be answered afterwards. PICO found a pulley inside PICO. The fix was to remove the contradiction, not to add a control.
