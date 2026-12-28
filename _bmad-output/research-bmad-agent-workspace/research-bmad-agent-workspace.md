---
title: 'Recon: Agent workspaces for BMad projects'
topic: 'Agent workspaces for BMad projects'
ask: 'What exists, what is allowed, and what is unserved for an agent workspace built around BMad?'
status: complete
sources: [codebase, web]
validation: normal
claims:
  unverified: 10
  verified: 53
created: '2026-12-25'
updated: '2026-12-25'
---

# Recon: Agent workspaces for BMad projects

## Questions

1. Which user interfaces for BMad projects exist, which support v7, and how long do they stay active?
2. What do general agent workspaces and spec-driven IDEs already provide?
3. On what terms can an independent client run Claude Code and Codex?
4. What does BMad 7.3 expose that an outside client can read or drive?
5. What evidence exists about the problems users have with spec-driven agent work?

6. Which products cover the path from idea to tested code for a whole product team, and what do they show of plans, requirements, work breakdown and test results?
7. Which products detect what a changed requirement affects downstream, and do any have agents propose or make the downstream changes?
8. Which products record what went into a planning artifact, what came out, and what used it next?
9. How do existing products let people who do not use git read, edit or comment on files kept in a git repository?
10. What evidence is there that teams are moving planning or tracking work out of Jira, Linear or similar tools, or keeping it there?

Added on 2026-12-25 after the first findings were read:

11. Which products are shared development environments where a product team and its agents work together, and how close do they come to the full path?
12. How established are the companies behind the closest products?

Method limits for questions 1 to 5: one researcher worked inline, and the same researcher checked the key claims, so that check was not independent.

Method for questions 6 to 10: three researchers worked in separate contexts, and two other checkers tested the key claims against the original pages. A final checker compared sections 6 to 10 with their sources, and the errors it found are corrected here. Most product claims have only the vendor as a source. Two hands-on trials ran in a throwaway project.

Method for questions 11 and 12: the lead searched and read vendor pages, and one separate checker tested the claims against the live pages. No product was installed or tried.

## Cross-question findings

- A status board for BMad v7 already exists in the terminal, in Orca and in Nimbalyst.
- Parallel agent execution is available free from Orca and, for BMad stories, from bmad-loop.
- No interface found lets a person check BMad's per-requirement proof against commands the interface ran itself. bmad-loop runs the user's verify commands per story, not per requirement [4].
- Shared environments where a whole product team works with coding agents already exist: SignalsAI, Cursor Projects, Chorus and Nimbalyst Teams. SignalsAI covers the longest path, from idea to tests, and says a changed decision updates the PRD, specification and test cases, with approval by people [63][64].
- None of those four documents BMad's initiative, epic and story structure, a flag on finished stories after a change, or an open-source licence for the whole product.
- No interface found hosts BMad's planning conversations (brainstorm, PRD, UX, architecture) as a visual, multi-person experience. The search covered names and descriptions plus a handful of READMEs, so this absence is weakly supported.
- Requirement IDs, change flags and AI-suggested repair already exist together in Entalpa, between stories, answers and requirements. An agent can also record code locations and test names there. No flag on code or tests, and no initiative or epic level, was found.
- No tool read detects a reworded BMad requirement and follows it to a finished story and its proof.
- VibeLoom's design describes separating a change of meaning from a typo or formatting change. This is a design and not evidence that the problem is solved.
- Tracker vendors report growth, while evidence of teams leaving is anecdotal.

## 1. Existing BMad interfaces

A GitHub search on 2026-12-25 found 77 public repositories whose name or description marks them as an interface for BMad projects [1]. The list was picked by hand from search results, so it misses private and unusually named projects.

| Measure | Value [1] |
| --- | --- |
| Interfaces found | 77 |
| With zero stars | 56 |
| Highest star count | 66 (BMAD-METHOD itself has 57,317) |
| Older than 90 days | 55 |
| Of those, no push in the last 90 days | 45 (82%) |
| Of those, active for 7 days or less from creation to last push | 28 (51%); median 6 days |
| Created in the last 90 days | 22 |

BMad's own organization hosts a VS Code extension and web dashboard, `bmad-method-ui`. BMad's changelog called it a "community-alpha" in May 2026 [2]. Its last push was 2026-05-23 [1], and its README describes BMad v6 projects [3].

v7 support exists already, mainly as plugins inside larger tools:

| Interface | Host | v7 | Can start agents | Source |
| --- | --- | --- | --- | --- |
| bmad-loop TUI | Terminal, official BMad organization | Yes, experimental ticket-tree mode | Yes, six coding CLIs | [4] |
| BMAD Board | Nimbalyst extension | Yes | Yes, dragging a card starts the matching command | [5] |
| BMAD Orca UI | Orca plugin | Yes, writes through BMad's ticket script | Not described | [6] |
| BMAD Viewer | VS Code | Not stated | Not described | [7] |
| BMAD Dash | VS Code | No, v6 | No | [8] |

The two VS Code extensions showed 976 and 134 installs in copies of their pages from October 2026 [7][8].

## 2. General agent workspaces and spec-driven IDEs

| Product | Core job | Licence | Method support | Source |
| --- | --- | --- | --- | --- |
| Orca | Many CLI agents in parallel git worktrees, desktop and mobile | MIT | Plugins (alpha API) with panels and custom editors | [9][10] |
| Nimbalyst | Agent sessions on a kanban board, plans, trackers, visual editors | MIT for individual features | Extension platform | [11] |
| Claude Code | Agent plus UI "mods" in terminal, desktop and VS Code | Proprietary | Mods draw panes with buttons and can hold, rewrite or answer tool calls | [12] |
| Kiro | Requirements, design, then traced tasks | Proprietary | Own spec format; teams can write workflow recipes with approval steps | [13][14] |
| bmad-loop | Unattended BMad implementation | MIT | BMad only; story selection, retries and gates are plain Python | [4] |

Orca had 211,400 stars on 2026-12-25 [9], up from 202,586 on December 22 [15]. The same article reports that its bottleneck is review: worktrees isolate writing and do not address who reads the result [15].

Conductor, an early product in this category, joined Meta in November 2026 and is described by a competitor as winding down [16].

## 3. Terms for running Claude Code and Codex

**Claude Code.** Anthropic does not permit third-party developers "to offer Claude.ai login into their own applications, or to route requests through Free, Pro, Max, or Ultra plan credentials on behalf of their users" [17]. The same page says this does not prevent "an end user from signing in to the unmodified Claude Code binary with their own Claude subscription" [17]. Products that preinstall or run Claude Code must accept the Commercial Terms, leave the binary unmodified and not resell usage [17]. Products built on the Agent SDK should use API keys [17].

**Codex.** OpenAI documents `app-server` as the interface for "a deep integration inside your own product", and its implementation is open source [18]. WebSocket transport and some methods are marked experimental [18].

**Common protocol.** The Agent Client Protocol directory lists both, each through an adapter: the Claude Agent SDK and Codex CLI [19]. The Claude adapter is therefore on the SDK path that Anthropic's page ties to API keys. Whether a subscriber may use it in a third-party client is not settled by the pages read.

**BMad's name.** The software is MIT licensed, but the policy bars "BMad" in a product or domain name. It names "BMad Studio" as not permitted and "compatible with BMad Method" as permitted. Commercial products are allowed under their own name [20].

## 4. What BMad 7.3 exposes

- **A machine-readable ticket tree.** `tickets.py` returns one JSON object per call for `next`, `status`, `trace` and `find`, with defined exit codes. `mark`, `add` and `move` write [21].
- **Traceability checks.** `trace` reports requirement, OKR, context and plan coverage [21].
- **Per-story proof.** Build result files carry a table of ID, implementation location, executed command and observed result, with one row per requirement. Checks that did not run are recorded as `NOT VERIFIED` [22]. The building agent writes this table itself [22].
- **Concurrency limits.** Commands serialize on one machine and account. BMad's guide says this does not cover direct editor writes or atomic work assignment, and advises one dispatcher per shared store [23].
- **A moving format.** v7.0.0 shipped 2026-11-29 and v7.3.0 on 2026-12-22, six releases in 23 days [2].

## 5. Evidence of user problems

- **Partial reading.** A study by Carnegie Mellon and Google researchers (21 interviews, 266 repositories, Reddit threads) found most tool users read specs only partially or delegate review to other agents [24].
- **Unverified output.** Participants verified code mainly through agent-written tests; one called the result "verification debt" [24].
- **Solo authorship.** 98.3% of spec files with recorded history have a single author [24]. The authors say this shows limited recorded human participation, not how closely people read.
- **Heavy customization.** Almost no participant used a spec tool as published [24].
- **Checks that pass while the whole fails.** On DeepSWE-Pro, the best of nine models solved 49.78% of tasks on the first attempt. The authors found patches that pass individual behaviour checks yet break shared constraints [25].
- **BMad-specific state problems.** One BMad issue reports a resumed story using about 9.97M input tokens and 17:54 minutes in its first turn, and lack of ownership between concurrent runs [26]. It concerns the earlier build skill, which 7.3 replaced.

No survey or usage data specific to BMad users was found. The study above includes one BMad user among its 21 interviewees [24].

## 6. Products covering idea to tested code for a team

No product whose public documentation was read combines an initiative, epic and story breakdown, requirement IDs traced to test results, automatic flags after a requirement edit, and agent-proposed downstream repair with human approval. On traced requirements, Entalpa and 8090 come close. As shared team environments, the products in section 11 are closer, SignalsAI above all. Neither Entalpa nor 8090 documents an initiative or epic level. Entalpa stores test names that the agent reports, not run output [60]. 8090's test cases link to work orders, not to requirement IDs [28].

This covers the products read, not the whole market. Requirements tools built on Azure DevOps were not fully checked.

| Product | Users named | Requirements | Breakdown | Test results | Coding agents | Hosting and price | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 8090 Software Factory | Product managers, designers, engineers, QA | `REQ-` naming convention | Features, phases, work orders; no epics found | Test cases and runs; the roadmap still lists the module as in development | Connects over MCP | Hosted; $200 per full seat per month plus tokens | [28][29] |
| Entalpa | Solo founders, small teams, product people | Generated IDs such as `Req-001`, acceptance criteria | User stories and subsystems; no epics found | Test names and code locations recorded per requirement by the agent; a "Verified" state; no test-run output found | Connects over MCP | Hosted; $0, $9 or $49 per month | [30][32][60][61] |
| Linear | Product teams | Specs as documents; no requirement IDs found | Initiatives, projects, issues | None found | Runs Claude Code and Codex in the cloud | Hosted; price not checked | [33][34] |
| Aha! Builder | Product builders | Features | Epics and features | None found | Own assistant | Hosted; $59, $99 or $149 per user per month, billed annually | [35] |
| BrainGrid | Not stated on the page cited | IDs such as `REQ-1`, acceptance criteria | Requirements and tasks | Pull requests checked against acceptance criteria | Connects over MCP | Vendor service with a command-line client; price not found | [36] |
| Nimbalyst | Developers and teammates | None found | Trackers and tasks | None found | Runs Claude Code and Codex | Local, MIT for the apps | [11][37] |

Linear added documents for "proposals, specs, and technical decisions" on 2026-12-03, with automations that run when a document's content changes [34]. No built-in link from a specification to the issues it affects was found.

**Hands-on: BMAD Orca UI.** Its v7 reader was run outside Orca on a BMad 7.3.0 sample [38]:

- It listed epics and stories with their states, and returned the full text of an epic and a story.
- It returned a finished story's proof table. Its README does not mention this.
- It did not return the PRD or a research folder placed in the same initiative, or the requirement IDs as linked data.
- After a requirement was reworded in the PRD and epic, only the epic's displayed text changed. The story stayed `done` with no flag.

## 7. Change impact and downstream repair

Flagging is established practice. Agent repair exists for part of the chain.

| Product | What triggers it | Automatic | What it covers | Who repairs | Source |
| --- | --- | --- | --- | --- | --- |
| Jama Connect | A change to chosen fields of an upstream item | Yes | Linked items | A person, who then clears the flag | [39] |
| Doorstop | A parent item's fingerprint changes | When the check runs | Requirement and test items | A person, who then clears the flag | [40] |
| Entalpa | A user story or stakeholder answer changes | The flag, yes; the repair starts on request | Flag: linked requirements. Repair: also related and subsystem requirements | AI suggests keep, rewrite or drop; a person accepts | [31] |
| 8090 | A requirement or blueprint is edited, or code is pushed | Only if switched on | Comments on blueprints, and on requirements after a code push | A person, or the agent through suggestions a person accepts; work orders "don't update themselves" | [28] |
| Kiro | None documented | No | Design and tasks | The agent, when a person asks or selects Sync Files | [41] |
| Spec Kit `converge` | A person runs it | No | Code compared with spec, plan and tasks | The agent adds tasks only | [42] |
| Spec Kit sync extension | A person runs it | No | Specs compared with code | The agent edits approved specs and writes tasks for code; last commit 2026-03-02 | [43] |
| BMad 7.3 replan | A person reports a change | No | Epics and stories; PRD, UX and architecture changes go to other BMad agents | The agent re-slices after the person decides scope | [44] |

Entalpa states a limit: "Only a story's or an answer's change marks a requirement" [31]. Its documentation describes no flag on code or tests. If the requirement is already built, the suggestion says that the code may need a change too [31].

**Hands-on: BMad.** A reworded requirement was not reported. Added and removed IDs were reported [27].

**VibeLoom, as a design.** Its public method document describes the intended behaviour [45]:

- Every governed item has a stable ID and names the items it derives from.
- Changes mark items as `stale`, `drifted`, `uncovered` or `dangling`, among other states.
- Typos and formatting count as harmless only if a check of meaning confirms it. Unclear cases go to a person.
- A `reconcile` step offers a choice per case: keep the upstream contract and regenerate, or amend the contract to match later work.
- It prefers false alarms to missed changes.

The 0.3 code in the repository was run. It raised the same flags for a harmless rewording as for a real change, so the check of meaning is not in that code. The result describes that code, not the design.

**False alarms.** No published study was found that measures false alarms or neglected flags in these tools. IEEE Xplore, the ACM library and Scopus were not searched. An interview study of 14 engineers at one safety-critical company found motivation the most-mentioned general challenge in manual change impact analysis, followed by information overload [46].

## 8. Trail between planning artifacts

No product read documents the full chain from research and decisions, through each planning document, to every later artifact.

- **8090** links work orders to requirements and blueprints, and feedback to work orders [28].
- **Entalpa** links a stakeholder's answer to the requirement that states it, and names the person who gave it [32].
- **Nimbalyst** links tasks to a spec, mockup and session, and lists the files each session read and wrote. This comes from a marketing page [37].
- **BMad 7.3** epic tickets have `sources`, `companions` and `covers` fields that name inputs, related documents and parent IDs [47]. They are filled in by the agent.

## 9. Access for people who do not use git

Several hosted editors write back to git. Mintlify documents that comments are never committed. The other pages read do not say where comments are stored.

| Product | How edits reach git | Comments | Simultaneous editing | Source |
| --- | --- | --- | --- | --- |
| GitBook | Two-way sync | Not covered on the pages read | Live editing is unavailable on synced sections | [48][62] |
| Mintlify | Branches and pull requests | Never committed; a summary goes in the pull request | Merged automatically | [49] |
| TinaCMS | New branch and pull request for protected branches | Not covered on the page | Not covered on the page | [50] |
| CloudCannon | Not covered on the page | Not covered on the page | One editor per file | [51] |
| Nimbalyst | Vendor sync service; git write-back not described | Yes, in the browser | Live | [52] |

None of the pages read documents all three of live co-editing, comments stored in the repository, and write-back to git. Notion, Confluence and GitHub's own editor were not checked.

## 10. Movement out of Jira and Linear

The measured data points to trackers being kept, with agents writing into them. Apart from the Stack Overflow survey, it comes from the vendors, covers their own customers, and cannot show teams that left.

- Atlassian reported more than 350,000 customers in November 2026 [53].
- Atlassian said customers using AI coding tools expand Jira seats at a rate about 5% higher than others [54]. It gave no cohort size in that passage, and the figure is a correlation.
- In Linear, agents and MCP clients created about 2.44 million issues in the week of 2026-08-03. People and integrations created about 2.48 million, up from 1.17 million a year earlier [55].
- Linear's chief executive wrote "Issue tracking is dead" in March 2026 [56]. This is a product-direction statement.
- In Stack Overflow's 2025 survey, 46.4% of 30,065 respondents used Jira, 34.8% Markdown files and 3.7% Linear [57]. No equivalent 2026 figures were found.

One product manager at a consultancy describes moving a pilot's stories into the repository to stop syncing a board. The account says the team then worked without a tracker. It gives no measurements [58]. No independent survey of teams moving tracking into repositories was found.

BMad 7.3 supports either repository files or an external tracker as the ticket store. With repository files, its publication setting does not apply [59]. No setting was found that keeps work in files and reports only a summary to a tracker.

## 11. Shared development environments for a team and its agents

Several products now describe themselves this way. Most launched or added team features in 2026.

| Product | What the team shares | From idea to tests | When something upstream changes | Work breakdown | Licence and price | Source |
| --- | --- | --- | --- | --- | --- | --- |
| SignalsAI | One room per piece of work, for product, design, engineering, QA and agents | Decisions, brief or PRD, design, plan, build, review, test | A changed decision updates the PRD, specification and test cases; people approve | Stories and tasks named; no epics or requirement IDs found | Proprietary (inferred from its terms; no source repository found); no public prices; self-hosting on request | [63][64][65] |
| Cursor Projects | Task board, plans, requirement documents, designs, tasks; each person keeps their own agents | Not a fixed process | Agents share plans and flag conflicting work; no requirement change flags described | Tasks and pull requests | Proprietary; team account; beta | [66][67] |
| Chorus | Agent sessions and change requests holding problem, evidence, prototype, specification and actions | Per change request | A change request shows when an artifact it refers to has changed | Optional story maps, stages and goals | Proprietary; $49 per seat per month; open to a few teams at a time | [68][69] |
| Nimbalyst Teams | Live co-editing of documents, mockups and diagrams by people and agents; trackers | Not a fixed process; has a BMad board extension [5] | None found | Trackers and tasks | Apps MIT; sync server separate; team beta is free, then paid | [52][70] |
| Superconductor | Live agent sessions, tickets, previews and review | Starts from a coding task | None found | Tickets | Proprietary; price not checked | [71] |
| Slack Code | Channels where people and several vendors' agents write and review code | Starts from a request | None found | None found | Part of Slack; availability depends on plan | [72] |

SignalsAI's documentation says every answer to an agent's question is stored "as a decision with an owner and a reason", and "when a decision changes, the documents that depend on it are kept up to date" [63]. One of its articles describes a chain of "decision, requirement, story, unit, code, test" [65]. The checker found no page that describes what happens to finished stories or merged code after a change. All of this is the vendor's own description.

## 12. Standing of the companies

| Company | Founded | Money | Size and use | Source |
| --- | --- | --- | --- | --- |
| Cursor (Anysphere) | 2022 | Bought by SpaceX for $60 billion, closed in August 2026; annual revenue rate of $3 billion reported in May 2026 | Product now being renamed Grok Build | [66][73][74] |
| 8090 Solutions | 2024 | $135M Series A in June 2026, led by Salesforce; Dealroom lists a $540M valuation; revenue not published | 53 employees per Dealroom | [75][76] |
| Nimbalyst | 2025 | Not disclosed; the founders' last company, Evergage, was bought by Salesforce in 2020 | 795 GitHub stars in June 2026 | [77][78] |
| SignalsAI | 2025 | None found | Three founders; claims 4,300 daily users across its products, not independently confirmed | [64][79] |
| Chorus | 2026 | None found | 11 to 50 employees per its LinkedIn page | [69] |
| Entalpa | 2026 | None found | 2 to 10 employees per its LinkedIn page; web address registered 2026-03-24; no customers named | [61] |

8090's home page now presents the company as "the agentic modernization partner to the Fortune 500, government, and regulated industries" [80]. Software Factory is still sold by the seat from a separate site, and its documents can be edited by several people at once [28].

## Open questions

- How many people use BMad v7 weekly, and how many run more than one story at a time?
- Does Anthropic consider a third-party client that launches the user's own signed-in Claude Code CLI to be "ordinary use" of a subscription?
- Will BMad treat the `tickets.py` JSON output as a stable interface?
- Why did the 45 inactive interfaces stop?
- How many change flags per week would a real BMad project produce, and what share would matter?
- Do requirements tools built on Azure DevOps already combine epics, tests, flags and AI repair?
- How many teams use BMad with product managers, designers and analysts working in the same repository?
- Does SignalsAI's update of PRD, specification and tests work as described on a real project, and what does it do to finished work?
- How many customers do SignalsAI, Chorus and Entalpa have, and will any add BMad import?
- Would teams that must report to Jira accept a summary instead of synced tickets?

## Source appendix

| Ref | Supports | Publisher | Pub date | Accessed | Confidence |
| --- | --- | --- | --- | --- | --- |
| [1] | Interface count and activity | [GitHub search, live query](https://github.com/search?q=bmad+ui&type=repositories) | 2026-12-25 | 2026-12-25 | medium |
| [2] | Release dates, community-alpha label | [BMad changelog](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/CHANGELOG.md) | 2026-12-22 | 2026-12-25 | high |
| [3] | bmad-method-ui scope | [bmad-method-ui](https://github.com/bmad-code-org/bmad-method-ui) | unknown | 2026-12-25, copy of 2026-10-11 | medium |
| [4] | bmad-loop behaviour | [bmad-loop README](https://github.com/bmad-code-org/bmad-loop/blob/main/README.md) | unknown | 2026-12-25 | high |
| [5] | BMAD Board | [nimbalyst-ext-bmad-board](https://github.com/Knase/nimbalyst-ext-bmad-board) | 2026-12-17 | 2026-12-25 | medium |
| [6] | BMAD Orca UI | [bmad-orca-ui](https://github.com/steveharman/bmad-orca-ui) | 2026-12-18 | 2026-12-25 | medium |
| [7] | BMAD Viewer | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=rdudiver.bmad-viewer-vscode) | unknown | 2026-12-25, copy of 2026-10-19 | medium |
| [8] | BMAD Dash | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=whisker-studio.bmad-dash) | unknown | 2026-12-25, copy of 2026-10-19 | medium |
| [9] | Orca features, licence, stars | [stablyai/orca](https://github.com/stablyai/orca/blob/main/README.md) | 2026-12-25 | 2026-12-25 | high |
| [10] | Orca plugin limits | [Orca plugin authoring](https://github.com/stablyai/orca/blob/main/docs/reference/plugin-authoring.md) | unknown | 2026-12-25, copy of 2026-10-30 | medium |
| [11] | Nimbalyst features | [Nimbalyst comparison page](https://nimbalyst.com/compare/cursor/) | unknown | 2026-12-25 | medium |
| [12] | Claude Code mods | [Claude Code docs](https://code.claude.com/docs/en/plugins/mods/overview) | unknown | 2026-12-25 | high |
| [13] | Kiro workflows | [Kiro docs](https://kiro.dev/docs/workflows/) | unknown | 2026-12-25, copy of 2026-12-24 | high |
| [14] | Kiro specs | [Kiro blog](https://kiro.dev/blog/kiro-for-vs-code/) | 2026-11-20 | 2026-12-25, copy of 2026-12-23 | high |
| [15] | Orca growth and review bottleneck | [redreamality](https://redreamality.com/blog/orca-stablyai-parallel-coding-agent-ade/) | 2026-12-22 | 2026-12-25 | medium |
| [16] | Conductor status | [Nimbalyst blog, a competitor](https://nimbalyst.com/blog/best-claude-code-gui-tools-2026/) | 2026-12-07 | 2026-12-25, copy of 2026-12-24 | medium |
| [17] | Claude Code terms | [Claude Code legal page](https://code.claude.com/docs/en/legal-and-compliance) | unknown | 2026-12-25 | high |
| [18] | Codex app-server | [OpenAI docs](https://learn.chatgpt.com/docs/app-server) | unknown | 2026-12-25, copy of 2026-12-23 | medium |
| [19] | ACP adapters | [Agent Client Protocol](https://agentclientprotocol.com/get-started/agents) | unknown | 2026-12-25 | high |
| [20] | BMad name policy | [BMad trademark notice](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/TRADEMARK.md) | unknown | 2026-12-25 | high |
| [21] | Ticket script interface | [tickets.py, installed 7.3.0](https://github.com/ilya-baimetov/bmad-ide/blob/64c7d06/_bmad/method/scripts/tickets.py) | 2026-12-22 | 2026-12-25 | high |
| [22] | Proof table | [bmad-agent-dev finalize.md, installed 7.3.0](https://github.com/ilya-baimetov/bmad-ide/blob/64c7d06/.claude/skills/bmad-agent-dev/references/finalize.md) | 2026-12-22 | 2026-12-25 | high |
| [23] | Concurrency limits | [ticketing guide, installed 7.3.0](https://github.com/ilya-baimetov/bmad-ide/blob/64c7d06/.claude/skills/bmod-method/help/ticketing-and-epics.md) | 2026-12-22 | 2026-12-25 | high |
| [24] | Spec-driven practice study | [arXiv 2608.25202, preprint](https://arxiv.org/pdf/2608.25202) | 2026-11-16 | 2026-12-25 | high |
| [25] | DeepSWE-Pro | [arXiv 2612.37611, preprint](https://arxiv.org/pdf/2612.37611) | 2026-12-22 | 2026-12-25 | high |
| [26] | Resume and ownership problems | [BMAD-METHOD issue 2849](https://github.com/bmad-code-org/BMAD-METHOD/issues/2849) | 2026-09 | 2026-12-25, copy of 2026-09-27 | medium |
| [27] | Reworded requirement test, hands-on | [tickets.py, installed 7.3.0](https://github.com/ilya-baimetov/bmad-ide/blob/64c7d06/_bmad/method/scripts/tickets.py) | 2026-12-22 | 2026-12-25 | high for the sample; see change-detection-test.md |
| [28] | 8090 scope, drift checks, price, work orders | [8090 documentation](https://docs.8090.ai/llms-full.txt) | 2026-12-07 | 2026-12-25 | high |
| [29] | 8090 price, second publisher | [Ry Walker Research](https://rywalker.com/research/8090-software-factory) | 2026-09-15 | 2026-12-25 | medium |
| [30] | Entalpa prices | [Entalpa pricing](https://entalpa.com/en/pricing) | unknown | 2026-12-25 | medium |
| [31] | Entalpa change flags and suggestions | [Entalpa docs, suspect links](https://entalpa.com/en/docs/suspect-links) | unknown | 2026-12-25 | medium |
| [32] | Entalpa requirement IDs, states and named answers | [Entalpa docs, requirements](https://entalpa.com/en/docs/requirements) | unknown | 2026-12-25 | medium |
| [33] | Linear coding sessions | [Linear changelog](https://linear.app/changelog/2026-06-11-coding-sessions) | 2026-06-11 | 2026-12-25 | high |
| [34] | Linear documents and automations | [Linear changelog](https://linear.app/changelog/2026-12-03-linear-documents) | 2026-12-03 | 2026-12-25 | high |
| [35] | Aha! Builder price and features | [Aha!](https://www.aha.io/builder/pricing) | unknown | 2026-12-25 | high for price |
| [36] | BrainGrid requirements and review | [BrainGrid README](https://github.com/BrainGridAI/braingrid/blob/main/README.md) | unknown | 2026-12-25 | medium |
| [37] | Nimbalyst licence, task links, session files | [Nimbalyst product page](https://nimbalyst.com/product/) | unknown | 2026-12-25 | medium |
| [38] | Plugin data model, hands-on | [bmad-orca-ui protocol, commit add901a](https://github.com/steveharman/bmad-orca-ui/blob/add901af6762bde309864a6fb312ceba4ba33f6e/src/protocol.ts) | 2026-12-18 | 2026-12-25 | high for the sample |
| [39] | Jama suspect links | [Jama help](https://help.jamasoftware.com/ah/en/manage-content/coverage-and-traceability/relationships/clear-suspect-links.html) | unknown | 2026-12-25 | high |
| [40] | Doorstop suspect links | [Doorstop docs](https://github.com/doorstop-dev/doorstop/blob/develop/docs/cli/validation.md) | unknown | 2026-12-25 | high |
| [41] | Kiro Sync Files | [Kiro docs](https://kiro.dev/docs/specs/best-practices/) | 2026-09-25 | 2026-12-25 | high |
| [42] | Spec Kit converge | [GitHub Spec Kit](https://github.com/github/spec-kit/blob/main/templates/commands/converge.md) | unknown | 2026-12-25 | high |
| [43] | Spec Kit sync extension | [spec-kit-sync repository](https://github.com/bgervin/spec-kit-sync) | 2026-03-02 | 2026-12-25 | high |
| [44] | BMad replan steps | [replan.md, installed 7.3.0](https://github.com/ilya-baimetov/bmad-ide/blob/64c7d06/.claude/skills/bmad-agent-po/references/replan.md) | 2026-12-22 | 2026-12-25 | high |
| [45] | VibeLoom's intended design | [VibeLoom methodology, commit 0082f14](https://github.com/ilya-baimetov/vibeloom/blob/0082f1494bd0c8f0fdb596bb21ff698952ecfa2d/v03/vibeloom-methodology.md) | 2026-12-11 | 2026-12-25 | high for the design; not evidence of working software |
| [46] | Change impact analysis interviews | [arXiv 1605.07105](https://arxiv.org/pdf/1605.07105) | 2016-05 | 2026-12-25 | medium |
| [47] | BMad ticket fields | [epic template, installed 7.3.0](https://github.com/ilya-baimetov/bmad-ide/blob/64c7d06/.claude/skills/bmad-agent-po/assets/epic-template.md) | 2026-12-22 | 2026-12-25 | high |
| [48] | GitBook sync | [GitBook docs](https://gitbook.com/docs/docs-as-code/git-sync) | unknown | 2026-12-25 | medium |
| [49] | Mintlify comments and merging | [Mintlify docs](https://www.mintlify.com/docs/editor/collaborate) | unknown | 2026-12-25 | high |
| [50] | TinaCMS editorial workflow | [TinaCMS docs](https://tina.io/docs/tinacloud/editorial-workflow) | unknown | 2026-12-25 | high |
| [51] | CloudCannon editing sessions | [CloudCannon docs](https://cloudcannon.com/documentation/user-guides/editing-in-cloudcannon/editing-sessions-and-collaboration/) | unknown | 2026-12-25 | medium |
| [52] | Nimbalyst shared documents | [Nimbalyst docs](https://nimbalyst.com/docs/team-collaboration/documents.md) | unknown | 2026-12-25 | medium |
| [53] | Atlassian customers | [Atlassian Q1 FY27 letter](https://s206.q4cdn.com/270053503/files/doc_financials/2027/q1/TEAM-Q1-2027-Shareholder-Letter.pdf) | 2026-11-05 | 2026-12-25 | medium |
| [54] | Jira seats and AI coding tools | [Atlassian Q1 FY26 letter](https://s206.q4cdn.com/270053503/files/doc_financials/2026/q1/TEAM-Q1-2026-Shareholder-Letter.pdf) | 2025-10-30 | 2026-12-25 | medium |
| [55] | Linear issue creation | [Linear data](https://linear.app/data) | 2026-08 | 2026-12-25 | medium |
| [56] | "Issue tracking is dead" | [Linear](https://linear.app/next) | 2026-03-24 | 2026-12-25 | high that it was said |
| [57] | Tool use in 2025 | [Stack Overflow survey](https://survey.stackoverflow.co/2025/technology) | 2025 | 2026-12-25 | high |
| [58] | Repository-native pilot | [Robots & Pencils](https://robotsandpencils.com/repo-native-delivery/) | 2026-08-04 | 2026-12-25 | low |
| [59] | BMad ticket store and publication | [board.md, installed 7.3.0](https://github.com/ilya-baimetov/bmad-ide/blob/64c7d06/.claude/skills/bmad-agent-po/references/board.md) | 2026-12-22 | 2026-12-25 | high |
| [60] | Tests and code locations on Entalpa requirements | [Entalpa for product teams](https://entalpa.com/en/for-product-teams) | unknown | 2026-12-25 | medium |
| [61] | Entalpa users | [About Entalpa](https://entalpa.com/en/about) | unknown | 2026-12-25 | medium |
| [62] | GitBook live editing limits | [GitBook docs](https://gitbook.com/docs/collaborate/live-edits) | unknown | 2026-12-25 | medium |
| [63] | SignalsAI workflow, decisions, licence model | [SignalsAI docs](https://orgsignals.com/docs) | unknown | 2026-12-25 | medium |
| [64] | SignalsAI change flow for product managers, daily users | [SignalsAI for product managers](https://orgsignals.com/ai-dlc/for-product-managers) | unknown | 2026-12-25 | medium |
| [65] | SignalsAI traceability chain; its pricing page states no public price list | [SignalsAI article](https://orgsignals.com/blog/requirement-code-traceability-living-prd-tools) | 2026-11-28 | 2026-12-25 | low |
| [66] | Cursor Projects for teams | [Cursor blog](https://cursor.com/blog/projects-multiplayer) | 2026-11-10 | 2026-12-25 | high |
| [67] | Cursor Projects behaviour and plans | [Grok Build docs](https://docs.grok.com/build/agents-window/agent/projects) | unknown | 2026-12-25 | high |
| [68] | Chorus product | [Chorus](https://buildwithchorus.com/docs/atlas/) | unknown | 2026-12-25 | medium |
| [69] | Chorus price and access | [Chorus pricing](https://buildwithchorus.com/pricing) | unknown | 2026-12-25 | medium |
| [70] | Nimbalyst Teams beta terms | [Nimbalyst docs](https://nimbalyst.com/docs/team-collaboration/overview/) | unknown | 2026-12-25 | medium |
| [71] | Superconductor | [Superconductor](https://www.superconductor.com/docs) | unknown | 2026-12-25 | low |
| [72] | Slack Code | [Perigeon article](https://perigeon.com/blog/slack-code-agentic-coding-for-teams/) | unknown | 2026-12-25 | low |
| [73] | SpaceX purchase of Cursor completed | [Bloomberg Law](https://news.bloomberglaw.com/banking-law/spacex-completes-its-60-billion-cursor-acquisition) | 2026-08 | 2026-12-25 | high |
| [74] | Cursor annual revenue rate | [Bloomberg](https://www.bloomberg.com/news/articles/2026-05-21/cursor-hits-3-billion-annual-sales-rate-ahead-of-spacex-deal), read through Wikipedia's citation only | 2026-05-21 | 2026-12-25 | medium |
| [75] | 8090 funding | [8090 blog](https://www.8090.ai/blog/series-a) | 2026-06-29 | 2026-12-25 | high |
| [76] | 8090 valuation and size | [Dealroom](https://dealroom.co/companies/8090-solutions/) | unknown | 2026-12-25 | medium |
| [77] | Nimbalyst founders | [About Nimbalyst](https://nimbalyst.com/about/) | unknown | 2026-12-25 | medium |
| [78] | Nimbalyst stars, funding undisclosed | [Ry Walker profile](https://rywalker.com/research/nimbalyst) | 2026-06 | 2026-12-25 | medium |
| [79] | SignalsAI founding and founders | [What is OrgSignals](https://orgsignals.com/what-is-orgsignals) | unknown | 2026-12-25 | medium |
| [80] | 8090 positioning | [8090 solutions](https://www.8090.ai/solutions) | unknown | 2026-12-25 | high |

## Staleness map

Product features, versions and terms (refs 4 to 23, 27 to 52, and 59 to 80) need rechecking by 2027-03-01. Orca, Claude Code, Kiro and BMad all shipped releases in December 2026.

## Addendum, 2026-12-25 06:20 UTC: stage view, persona chat and generation from specs

Added after the user described the intended screen: stages and artifacts in place of a file tree, the agent running each epic, a conversation with the persona responsible for each artifact, and edits that trigger downstream changes. The lead screened the readable READMEs of the 77 interfaces in section 1 by keyword, then read the closest ones. Nothing was installed, and no second checker reviewed this addendum.

| Product | Stages and artifacts as navigation | Persona chat | Specs start generation | An edited artifact triggers later ones | Source |
| --- | --- | --- | --- | --- | --- |
| BMAD Studio (`fwalid08`) | Yes: roadmap left, editor in the middle, agent right | Yes, five BMad personas in one session per project | Yes, each artifact drafted from earlier ones, then code | Not described | [README](https://github.com/fwalid08/bmad_studio) |
| MadChamber | Board by stage | Drafts a prompt for the persona; the user sends it | Drafts prompts only | Not described | [README](https://github.com/pennytir/MadChamber) |
| BMAD Board for Nimbalyst | Epics, stories, specs and PRD tabs | No | Yes, dragging a story starts its agent | Not described | [README](https://github.com/Knase/nimbalyst-ext-bmad-board) |
| SignalsAI | Seven stages, not BMad's | Agents ask questions in a shared room | Yes, a build can start on the team's server once a person approves the plan | Yes, from a changed decision to PRD, specification and tests | [Build page](https://orgsignals.com/ai-dlc/where-the-build-runs) |
| 8090 Software Factory | Modules | One agent | Yes, work orders on request | Comments only | [Docs](https://docs.8090.ai/llms-full.txt) |
| Kiro | No | One agent | Yes, requirements to design to tasks to code | On request | [Docs](https://kiro.dev/docs/specs/) |

BMAD Studio by `fwalid08` has zero stars. Its 23 commits all come from one account, between 2026-10-14 and 2026-10-16. It has about 15,800 lines of TypeScript, no licence file and no multi-user support. Artifacts live in the browser and can be written to the project folder. The code was read, not run. Saving an edited artifact changes only that artifact; no code was found that marks or updates later ones. Interface labels and code comments are partly in Indonesian.
