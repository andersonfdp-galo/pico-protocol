# Before publishing, changing a dashboard or touching data: 8 questions

One "no" or "don't know" means **DO NOT PUBLISH**. Missing evidence is a failure.

1. **Destination:** do I know exactly which account, service, domain and database I will hit?
2. **Current state:** did I check the full ID of the live version **immediately before**? If it changed since approval, the approval is void.
3. **Backup:** is there a verified copy of the current state off the local disk?
4. **Clean package:** does the package come from a clean export of the approved commit, never from the working folder?
5. **Inventory:** does the package file list (path, size, hash) match the commit? Extra, missing or different file = NO-GO.
6. **Diff against live:** does only what was authorized change, and does nothing approved disappear? For editorial changes: automated link comparison, and real-click tests of navigation menus at common desktop widths, with focus and obstruction verified by actual interaction rather than geometry alone.
7. **Authorization:** did the owner approve **this** hash and **this** destination?
8. **Read-back:** after publishing, do I confirm at the real destination that the approved content is there **and** that removed content no longer responds, instead of trusting the command's "ok"? Confirmed by two independent verifiers.
