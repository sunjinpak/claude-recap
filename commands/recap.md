# Recap (end-of-session retrospective + learning loop)

Reflect on the current session and feed mistakes back into a persistent learning system, so the assistant gets better at *your* preferences over time.

> This is a Claude Code **slash command**. Drop it at `~/.claude/commands/recap.md`
> (or your project's `.claude/commands/`) and run `/recap`.
> Set the paths in the **Config** block below to your own setup.

## Config (edit these)

- `VAULT` = your notes/daily-notes directory (this template assumes Markdown daily notes, e.g. an Obsidian vault). Example: `~/notes`
- `MEMORY_DIR` = where durable memories live (one fact per file). Example: `~/.claude/memory`
- `MEMORY_INDEX` = `MEMORY_DIR/MEMORY.md` (a one-line-per-memory index loaded each session)
- `INSTRUCTIONS` = your global instructions file. Example: `~/.claude/CLAUDE.md`
- `SIGNALS` = `MEMORY_DIR/_signals.md` (optional: the feedback-signal ledger, see step 3b and `templates/signals.md`)
- `DRAFT_LEARN` = (optional) directory of your draft-snapshot system, if you run one (see step 1.5). Example: `~/draft-learn`

## Workflow

### 1. Record what you did today (dual record)

**(a) Daily note — journal style**
- File: `VAULT/{YYYY-MM-DD}.md`
- Briefly list what you did this session, by time/topic (bullets).
- If the file exists, append a `## Recap ({HH:MM})` section.
- Journal tone: what you did, what decisions/conversations happened.

**(b) Wiki / knowledge base — by topic**
- Incrementally update topic pages (create if missing). Suggested folders:
  - `Wiki/Courses/` — coursework
  - `Wiki/Research/` — research projects
  - `Wiki/Concepts/` — concepts/knowledge
  - `Wiki/Systems/` — tools/infrastructure you built
- Reinforce existing pages; filename is topic-based (e.g. `Wiki/Research/Thesis.md`).

### 1.5 Draft-learn sweep (optional: auto preference learning)

If you run a snapshot system that records the **assistant-authored** version of tracked drafts (so any later divergence is provably *your* edit), recap can learn from your edits automatically, with no need to say "learn from this" each time. Skip this step if you don't use one.

Such a system has three pieces: a `snapshots/` store, a `ledger.jsonl` listing each tracked `source` path, and a `draft_diff` helper returning `no_baseline | no_divergence | diverged` for a file.

**⚠️ Order**: run this sweep **before** writing the daily note or overwriting any tracked draft, so your edits aren't absorbed into a fresh assistant snapshot (baseline contamination).

**(a) Auto-detect diverged files**: walk the ledger's `source` entries; find the ones you edited (diverged from the latest assistant snapshot):
```bash
python3 - <<'PY'
import json, subprocess, os
DL=os.path.expanduser(os.environ.get("DRAFT_LEARN","~/draft-learn"))
diff=os.path.join(DL,"draft_diff.py"); led=os.path.join(DL,"ledger.jsonl")
if not os.path.exists(led): raise SystemExit("draft-learn: no ledger yet")
seen=set()
for line in open(led, encoding="utf-8"):
    try: seen.add(json.loads(line)["source"])
    except: pass
for src in sorted(seen):
    if not os.path.exists(src): continue
    out=subprocess.run(["python3",diff,src,"--json"],capture_output=True,text=True).stdout
    try: d=json.loads(out)
    except: continue
    if d.get("status")=="diverged": print("DIVERGED", src)
PY
```

**(b)** For each DIVERGED file, classify the edits (tone / wording / structure / fact / addition / deletion / typo). Promote only **recurring (>=2x)** patterns to the matching memory hub; record one-offs as candidates. Skip typos (your own slips); report only.

**(c) Non-file / external deliverables** (e.g. sent email): if you staged the assistant's first draft in a tracked folder and then edited and sent it yourself, fetch the final from your Sent mailbox and compare it against the staged snapshot.

**(d)** After learning, treat your version as the new baseline for the next round.

Report one line in step 5: `draft-learn: N diverged, M learned (K promoted / L candidate)`. If 0 diverged, "no edits today".

### 2. Identify mistakes AND wins (brief, bidirectional)

Extract **both directions** of signal from the session conversation:

**Negative signals (mistakes / corrections)**:
- Explicit user corrections ("no", "redo that", "why did you X")
- Anything that needed a retry / rework
- Detours caused by a wrong assumption
- Tool/skill selection mistakes

**Positive signals (praise / approval)**:
- Explicit praise ("nice", "this works well", "keep doing this")
- The user explicitly adopting/approving a suggested approach
- **Silence or simply moving on is NOT a signal** — don't manufacture wins.

Each mistake on **one line**: `[mistake] -> [root cause] -> [where it gets fixed]`
Each win on **one line**: `[what worked] -> [related rule/skill/memory slug]`

### 3. Decide where each fix lives

| Mistake type | Where it goes |
|--------------|---------------|
| Behavioral pattern / preference (recurring) | a **feedback** memory in `MEMORY_DIR` |
| Hard rule (must-never-do) | a **rule** memory in `MEMORY_DIR` |
| Procedure (how to do something) | a **workflow** memory in `MEMORY_DIR` |
| Tool/skill selection error | edit the relevant section of `INSTRUCTIONS` |
| Automatable behavior | consider a Claude Code **hook** (needs user approval) |
| Slash-command / skill defect | edit that command/skill file directly |

#### 3a. Hub-first gate (required before creating a NEW memory)

Before making a new memory file, decide in this order:

1. **Search** existing memories (glob/grep by prefix, e.g. `rule_*`, `workflow_*`).
2. **If a hub already covers the same durable rule/workflow/preference** -> add a concise structured entry to that hub (do NOT create a new file).
3. **Useful but not yet durable** -> leave it in the daily note only (do not promote to memory).
4. **Create a new memory file ONLY when all hold:** not covered by an existing hub, **stable** (not one-off), **reusable** (applies to future sessions), **user-specific** (not derivable from code/docs) — or it is a **repeat-failure correction**.
5. **If the best hub is growing too broad / bloated** -> report it as a split/merge candidate instead of stuffing it.

**Hub scope check**: before reinforcing a hub, confirm the new entry matches the hub's stated scope. If not, report it as a separate hub candidate (prevents semantic drift).

#### 3b. Signal ledger sweep (optional: praise/violation counters)

Fold the bidirectional signals from step 2 into a lightweight counter ledger at `SIGNALS` (format + a working example: `templates/signals.md`). One line per item, counting `+` praise and `-` corrections per memory slug / `skill:<name>` / `agent:<name>`. **The ledger file's own header is canonical for format and thresholds — Read it first and follow it.** Summary:

1. **Anti-double-count (required)**: on a repeat `/recap` in the same session, only sweep conversation **after** the previous recap's step-5 report. Update the ledger's `last-swept` stamp after every sweep.
2. Map each signal to a slug (memory slug as-is / `skill:<name>` / `agent:<name>`; skip unmappable one-offs).
3. Increment the counter + update last-event date + one-line note (add the line if missing).
4. **Thresholds are edge-triggered** (act only on the crossing event, e.g. `-` 2→3, `+` 4→5; skip if the line already carries the `!esc` / `★` flag):
   - `-` reaches 3 -> **escalation candidate** (convert the failing rule into a hook/validator, or rewrite it). Report in step 5 only; execute after user approval; then flag `!esc`.
   - `+` reaches 5 -> **proven**: mark the memory's index entry with `★` (diet-protected). Targets without an index entry (skills/agents) get a ledger-only `★`.
5. Items with no event for 6+ months (and no `★`) -> report as diet candidates in step 5 (never auto-delete).
6. The ledger is **not** indexed in `MEMORY_INDEX` (zero per-session load cost; only recap reads/writes it).

Why bother: over weeks this gives you *evidence* — which rules actually get violated (candidates for hard enforcement), which are proven and must survive any memory diet, and which were never referenced again (safe to prune).

### 4. Apply fixes (automatically, no confirmation)
- Memory / instructions(tool-map section only) / skill edits: apply directly.
- New memory files must pass the **Hub-first gate (3a)** (else daily note only).
- After creating a new memory, add one line to `MEMORY_INDEX`.
- Edit only the tool/skill-map section of `INSTRUCTIONS` automatically; other sections -> report as "suggested edits" for the user to approve.
- **Exception**: adding a hook needs user approval (it changes harness behavior).

### 5. Final report (concise)
- Daily note path
- Wiki pages updated (N, with paths)
- Mistakes (N, one line each)
- Fixes applied (N, one line each: where + what)
- **Draft-learn sweep** (if used): `N diverged, M learned (K promoted / L candidate)`, or "no edits today"
- **Signal sweep** (if used, one line): `signals: +N / -M, escalation candidates: [...], new ★: [...], 6mo diet candidates: [...]` — or "no explicit signals today"
- **Memory health** (one line): `MEMORY_INDEX = N lines`, `INSTRUCTIONS = N lines`, `hubs updated: [...]`, `new memories: N`, `merge candidates: [...]`, `oversized hubs: [...]`, `review candidates: [...]` (old + unlinked + duplicate + contradictory — call them "review candidates", not "stale")
- **Suggested edits to INSTRUCTIONS** (changes not auto-applied — for user approval): section + proposed change (only if any)

### 5a. Size trigger check (optional but recommended)

Keep the always-loaded files from bloating:
```bash
wc -l MEMORY_INDEX INSTRUCTIONS
```
Pick your own thresholds. Example: warn at 175 lines, act at 185 (for a ~200-line budget). When over threshold, **tell the user** and ask before trimming — never auto-trim. If the user says it feels "slow," surface the size even under threshold.

### 6. Session-end signal (always the very last output)

After the step-5 report (and the 5a size check), print one of these markers at the **very bottom** of the output, separated by a horizontal rule, so it can't be confused with body text.

**(a) Everything done, nothing awaiting a user decision** -> OK to close:
```
────────────────────────────
✅ RECAP done — safe to end the session.
────────────────────────────
```

**(b) Something still needs a user response before closing** (size-trigger fired / hook approval pending / suggested edits unapproved) -> hold:
```
────────────────────────────
⏸️ RECAP done — but needs your call before closing: [one-line summary of what's pending]
────────────────────────────
```

**Rule**: if only auto-applied fixes remain, use (a). If *anything* waits on the user (trim GO/NO-GO, hook approval, suggested INSTRUCTIONS edits), prefer (b) — don't reflexively stamp "all clear".

## Rules
- Daily note = journal tone; Wiki = durable topic knowledge. Write both.
- If there were no mistakes, say so honestly ("no major mistakes today") — don't invent them. Same for praise: no signal is no signal.
- Every memory file includes a **Why:** and a **How to apply:** line.
- **Hub-first default**: pass gate 3a before any new memory; otherwise daily note only. (memory != raw capture; memory = durable rules only)
- **Protect INSTRUCTIONS**: don't auto-edit non-tool-map sections; report as suggested edits and let the user approve.
- **Preserve hub scope**: when a new entry doesn't fit a hub's scope, report a separate hub candidate (prevents drift).
- Apply automatically — don't ask "should I add this?"; just do it (hooks and non-tool-map INSTRUCTIONS edits are the exceptions).
- **The session-end signal (step 6) is always the last thing printed** — ✅ if truly clear, ⏸️ if anything awaits the user.
