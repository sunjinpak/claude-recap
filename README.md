# claude-recap

A simple end-of-session **retrospective + learning loop** for [Claude Code](https://claude.com/claude-code).

Run `/recap` at the end of a working session. It does four things:

1. **Journals** what you did into a dated daily note.
2. **Distills knowledge** into topic pages (a personal wiki).
3. **Learns from mistakes** — turns your corrections into durable "memories" so the assistant stops repeating them.
4. **Keeps score** — an optional signal ledger counts praise and corrections per rule/skill/agent, so over weeks you get *evidence* of which lessons are proven (protect them), which keep failing (enforce them harder), and which went cold (prune them).

The point: instead of re-explaining your preferences every session, you teach the assistant *once*, it writes the lesson down, and it loads that lesson automatically next time.

---

## Why this exists

LLM assistants forget everything between sessions. You correct the same mistake on Monday, and it reappears on Tuesday. `/recap` closes that loop:

```
you correct the assistant  ->  /recap writes the lesson to a memory file
                                       |
   next session  <-  the memory index is loaded into context automatically
```

Over weeks, the assistant accumulates a written model of how *you* like things done.

---

## The memory model (7 types)

Memories live as small Markdown files — **one fact per file** — under a `memory/` directory. Each has frontmatter and a body:

```markdown
---
name: rule-no-force-push
description: Never force-push shared branches  # used to judge relevance at recall time
metadata:
  type: rule        # one of the 7 types below
---

Never `git push --force` on `main` or any shared branch.

**Why:** it rewrites history other people depend on.
**How to apply:** use `--force-with-lease` on your own feature branches only.
```

The 7 types:

| Type | What it captures |
|------|------------------|
| `identity` | who you are (role, context) |
| `preference` | how you like things done (style, format) |
| `feedback` | a correction you gave + the reason why |
| `rule` | a hard must / must-never |
| `workflow` | a repeatable procedure |
| `project` | ongoing work, goals, constraints |
| `context` | environment/setup facts |
| `reference` | pointers to external resources |

A single index file — `MEMORY.md` — holds **one line per memory** and is the thing loaded into context every session. The full memory files are read on demand when relevant.

See [`memory/`](memory/) for a working example index plus three example memories.

---

## Install

1. Copy the slash command:
   ```bash
   mkdir -p ~/.claude/commands
   cp commands/recap.md ~/.claude/commands/recap.md
   ```
2. Pick where things live and set them in the **Config** block at the top of `recap.md`:
   - `VAULT` — your daily-notes folder (works great with an [Obsidian](https://obsidian.md) vault, but any folder of Markdown files is fine)
   - `MEMORY_DIR` — where memory files live (e.g. `~/.claude/memory`)
   - `INSTRUCTIONS` — your global instructions file (`~/.claude/CLAUDE.md`)
3. Seed your memory index and instructions (see [`templates/`](templates/)).
4. Run it:
   ```
   /recap
   ```

That's it. No dependencies, no services. It's a prompt the assistant follows.

---

## How a session feels

```
> /recap

Daily note: ~/notes/2026-06-05.md  (appended "## Recap (16:40)")
Wiki updated: Wiki/Systems/Build Pipeline.md
Mistakes (1):
  - assumed the test runner was pytest -> it was unittest -> fixed in workflow_run_tests
Fixes applied (1):
  - new workflow memory `workflow_run_tests` + indexed in MEMORY.md
Memory health: MEMORY.md = 41 lines, CLAUDE.md = 88 lines, new memories: 1
```

Next session, `workflow_run_tests` is in context and the assistant runs the right test command without being told.

---

## The signal ledger (optional evaluation loop)

Learning *new* lessons is only half the loop — the other half is evaluating the lessons you already have. `/recap` sweeps each session for **explicit** feedback in both directions (praise and corrections; silence doesn't count) and tallies it in a single ledger file, one line per rule/skill/agent:

```
rule_no_force_push    +1 -5  v2026-06-18  !esc  "force-pushed a shared branch again"
skill:reply-draft     +6 -0  ^2026-06-20  ★     "thread reply flow praised"
```

Crossing a threshold triggers action:

- **5 praises** -> the lesson is *proven*: its index entry gets a `★` and survives any future memory trim.
- **3 violations** -> the lesson isn't sticking as prose: `/recap` proposes escalating it into a hard enforcement (a Claude Code hook or validator script) instead of hoping the model remembers.
- **6 months with no signal** -> prune candidate (reported, never auto-deleted).

The ledger itself is never loaded into context — it costs nothing per session. See [`templates/signals.md`](templates/signals.md) for the format.

---

## Design notes

- **Hub-first.** New lessons get folded into an existing related memory ("hub") when possible, instead of spawning near-duplicate files. A new file is created only when the lesson is genuinely new, stable, reusable, and specific to you. This keeps the memory set small and high-signal.
- **Honest mistakes.** If nothing went wrong, `/recap` says so instead of inventing a "lesson." Same for praise — no signal is no signal.
- **Evidence over vibes.** The signal ledger turns "I feel like this rule keeps failing" into a counter with dates, and memory-pruning decisions into something you can audit.
- **Size budget.** The always-loaded index has a line budget; `/recap` warns you (and asks before trimming) when it grows too large.
- **Your instructions are protected.** `/recap` won't silently rewrite your global instructions file beyond a designated section; other changes are proposed for your approval.
- **Clean exit.** `/recap` ends with an explicit ✅ / ⏸️ marker: safe to close the session, or something still needs your call.

---

## Customize for a class / team

This was built for a research group, but it generalizes:

- Swap the Wiki folders (`Courses/`, `Research/`, …) for whatever topics your students/teammates work on.
- Adjust the 7 memory types if you need fewer.
- Lower the size thresholds for smaller setups.

---

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, teach with it.
