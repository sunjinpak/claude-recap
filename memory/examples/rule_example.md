---
name: rule_no_force_push
description: Never force-push shared branches
metadata:
  type: rule
---

Never `git push --force` on `main` or any branch other people work on.

**Why:** force-push rewrites history that teammates have already pulled, which loses or duplicates their work.
**How to apply:** on your own feature branch only, prefer `git push --force-with-lease`. On shared branches, never force-push — open a new commit or a PR instead.
