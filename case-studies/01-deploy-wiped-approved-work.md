# Case study 1: a deploy wiped approved work

**Project:** VIVA BÍBLIA, a Bible study web app built with AI coding agents.

## What happened
A deploy erased work that was finished and approved. There was no gate comparing the outgoing package with what was live, and no independent check before publishing. Getting back to the approved state took about a month.

A related failure showed up later in the same project: a deploy was reported as successful while production was not serving the new version (a false positive). The cause was found only by reading back from the real destination.

## Lessons that became PICO rules
- Diff against production before publishing (question 6).
- Off-disk, restore-tested backups (question 3).
- A tool's "success" is not evidence; read back from the destination (question 8).
