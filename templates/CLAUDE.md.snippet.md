<!--
Add a block like this to your ~/.claude/CLAUDE.md (global instructions) so the
assistant knows the memory system exists and loads the index every session.
Paths are examples — match them to your Config in commands/recap.md.
-->

## Memory

I keep a persistent, file-based memory at `~/.claude/memory/`. Each memory is one
fact in one file, with frontmatter (`name`, `description`, `metadata.type`).

`MEMORY.md` in that folder is the index (one line per memory) and is loaded each
session. Read the full memory file on demand when its description is relevant.

7 types: identity / preference / feedback / rule / workflow / project / context / reference.

Before saving a new memory, check for an existing file that already covers it and
update that instead of duplicating. Don't save what the repo/docs already record.

Run `/recap` at the end of a session to journal the day and fold any corrections
into memory.
