# Signal Ledger (template)

> Copy to `MEMORY_DIR/_signals.md`. Swept by `/recap` step 3b (its **sole writer**).
> Do NOT index this file in `MEMORY.md` — it costs zero context per session; only recap reads/writes it.

One line per item, only items that ever received explicit feedback. Machine-parseable, whitespace-separated:

```
<name>  +P -V  ^|vYYYY-MM-DD  [flags]  "note"
```

- `<name>` namespaces: memory slug as-is (`rule_no_force_push`), skills = `skill:<name>`, agents = `agent:<name>`
- `+P` = praise count, `-V` = violation/correction count (counters only go up)
- `^` = last event positive, `v` = last event negative, followed by the date
- `[flags]` (optional): `★` = proven (index entry badged, or ledger-only for non-indexed targets), `!esc` = escalation already reported
- `"note"` = latest event only, <=8 words, replaced each event (no accumulation). No double quotes inside.

Example lines:

```
rule_no_force_push    +1 -5  v2026-06-18  !esc  "force-pushed a shared branch again"
skill:reply-draft     +6 -0  ^2026-06-20  ★     "thread reply flow praised"
agent:researcher      +3 -0  ^2026-06-10        "lit review handled end-to-end"
```

## Anti-double-count rules (recap MUST follow)

1. Same-session repeat `/recap`: only sweep conversation AFTER the previous recap's step-5 report. Never rescan already-swept turns.
2. Update `last-swept` below after every sweep (audit trail).
3. Thresholds are EDGE-triggered, not level-triggered: act only on the crossing event (`-` 2→3, `+` 4→5). If flag `!esc` or `★` is already present, do NOT re-report / re-badge.

## Thresholds

- `-` reaches 3 → escalation candidate: propose converting the failing rule into a hook/validator (user approval required), then flag `!esc`.
- `+` reaches 5 → proven: badge the memory's index entry with `★` (protected from pruning), or ledger-only `★` for skills/agents.
- No event for 6+ months and no `★` → report as a prune candidate (never auto-delete).

## Ledger

last-swept: (never)

```
(no entries yet)
```
