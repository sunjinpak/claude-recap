# 2026-06-05

<!--
Example daily note. /recap appends a "## Recap (HH:MM)" section here.
Keep it journal-style: what you did, decisions made, conversations had.
One file per day, named YYYY-MM-DD.md, in your VAULT.
-->

## Recap (16:40)

### What I did
- Refactored the data loader to stream large files instead of reading them whole.
- Debugged a flaky test; root cause was a non-deterministic dict ordering.

### Decisions
- Chose streaming over a memory cap because input files keep growing.

### Mistakes / learnings
- Assumed the test runner was pytest; it was unittest. -> saved as `workflow_run_tests`.
