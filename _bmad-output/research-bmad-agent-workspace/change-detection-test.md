# Does BMad 7.3.0 notice a changed requirement?

Run 2026-12-25 in a throwaway project: one PRD, one initiative, one epic, one story marked done with a result file. Each step compares the output of `tickets.py trace` and `tickets.py status` on the initiative and the epic with the step before.

| Edit made by hand | Reported by BMad |
|---|---|
| A. "up to 10 items" became "up to 500 items" in the PRD and the epic; IDs unchanged | Nothing. `trace` stayed `clean: true` and the story stayed `done`, while its own text still said 10 |
| B. New requirement ID added to the epic | Yes, listed in `uncovered_ids`; `clean` became `false` |
| C. Requirement ID removed from the epic | Yes, the story was listed in `dangling_covers` |

Limits: one small synthetic project, and only the ticket script was tested. An agent that is told about a change can assess its impact through Sofia's replan procedure (`bmad-agent-po/references/replan.md`). That procedure starts when someone reports the change.

BMad's guide also says: "Never hand-edit generated `prd-*.md` files; update via John so diffs stay consistent." (`bmod-method/help/working-in-an-organization.md`, under "Existing PRD / docs")

## What happens to a hand-edited epic spec (read, not tested)

`bmad-agent-po/references/spec.md` says an update to a container with a `.memlog.md` reads that log as the "authority on decisions and IDs" and rereads every file in `sources:`. When an epic takes its lines only from its parent, they are re-rendered from the parent. So an edit made only in the epic file may be lost at the next update unless the PRD or the log changes too.
