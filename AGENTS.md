# Agent instructions

The operating manual for this repository is [CLAUDE.md](CLAUDE.md). Read it first and follow it, whichever agent you are. Folder conventions and file types are in [_system/INSTRUCTIONS.md](_system/INSTRUCTIONS.md).

The step-by-step procedures are in `.claude/skills/`. If your agent doesn't load skills by itself, open the matching file and follow it:

- A call transcript arrives: `.claude/skills/call-review/SKILL.md`
- A new lead arrives: `.claude/skills/new-lead/SKILL.md`
- The user asks how the pipeline stands: `.claude/skills/pipeline-review/SKILL.md`
- The user prepares a call, a price or a proposal: `.claude/skills/sales-coach/SKILL.md`
