# Case study 2: regression plus an unapproved file

**Project:** a public information portal, October 9, 2026.

## What happened
A single deploy:
1. regressed two already-approved pages to an older version;
2. published a file that was not part of the approved package;
3. left supposedly removed content still reachable.

There was no independent, hashed inventory check of the package against the approved commit.

## The three lessons
1. **Do not regress** what was already approved.
2. **Do not publish** what is not in the approved package.
3. **Do not consider removed** what is still reachable online.

## What changed
Cross-verification became mandatory (executor ≠ reviewer), packages are built from a clean export of the approved commit with a hashed inventory, and the postflight checks both presence of approved content and absence of removed content.
