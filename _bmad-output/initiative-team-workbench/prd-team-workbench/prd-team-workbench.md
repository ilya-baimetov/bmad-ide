---
title: "Team Workbench (working title)"
template: prd
version: 1.5.0
status: draft
created: "2026-12-28"
updated: "2026-12-30"
sources:
  - ../../research-bmad-agent-workspace/research-bmad-agent-workspace.md
  - ../../brainstorm-bmad-agent-workspace/ideas.md
  - ../../forge-team-workbench-a/forge-team-workbench-a.md
  - ../../forge-team-workbench-b/forge-team-workbench-b.md
---

# Team Workbench (working title)

## Table of Contents

## Problem and users

*For the people and agents who design, build and test this product. It builds on the [research](../../research-bmad-agent-workspace/research-bmad-agent-workspace.md) and on earlier planning sessions, whose records are kept outside this repository.*

**Problem.** People who build with BMad must remind their agent to use it and set up its files by hand. Even then, they cannot tell whether the agent really used BMad's skills and personas. In a terminal or a chat app they also lose the overview. Documents and work items sit in folders, and nothing warns them when an earlier document has changed. BMad's own check reports an added or removed requirement, but [not a reworded one](../../research-bmad-agent-workspace/change-detection-test.md).

**What hurts most.** The first problem: nobody can trust that BMad is really being used. In this project, skipped BMad steps forced a redo of the planning from the PRD onward.

**Who has it.** First, a builder PM or dev lead who tries the product alone. They may be new to BMad, or may have dropped it because it took too much effort to keep track. Later, their whole team: product managers, developers, designers and analysts.

**What this is.** An independent, open-source workbench that runs the whole BMad workflow. It shows the project as a map of documents and outcomes, not as a list of chats.

**Who it is not for.** People who do not want a full process, for example for a quick script. Companies that need access control.

## OKRs

**Objective:** Ilya builds with BMad in the app and has no reason to go back. Ilya alone judges it.

| ID | Measure | Today | Passable | Good | Excellent | How it is measured and when | Epics |
|---|---|---|---|---|---|---|---|
| OKR-1 **Stays in the app** | Epics finished without going back to plain Claude or Codex | 0 | All three: Epic sign-off, Change marks, Epic overview | Also the next project, from idea to its first finished epic | A team finishes an epic in it | Every return is written down when it happens, with the reason. Read at each epic's sign-off | 1, 2, 7 |
| OKR-2 **No reminders** | Times Ilya has to tell the agent to use BMad, per epic | At least 3 in the first 73 minutes of this project | 2 at most | 0 | 0 in a whole project | Counted from the saved conversations in each epic's retrospective | 2 |

**Counter-metrics**

- **BMad steps skipped**, counted at sign-off. Keeps OKR-2 honest, because reminders also drop when nobody checks.
- **Epics reopened after sign-off.** Keeps OKR-1 honest, because an epic can be called finished too early.
- **Time and tokens per epic.** Keeps OKR-1 honest, because staying in the app can cost more than it saves.

**What counts as going back:** any BMad work done in plain Claude or Codex. Repairing the app from outside when it does not start is written down, but does not count.

## Scope and non-goals

**In the first release, in this order**

1. Project map (1) and Persona conversations (2). After these two, work moves into the app.
2. Epic sign-off (7), Change marks (4) and Epic overview (5), built inside the app.

It is a desktop app for the Mac. It works with Claude and with Codex, each on the person's own plan.

**Later, and what brings each one in**

| What | Comes in when |
|---|---|
| Hand editing (3) | The first release has passed |
| Build runs (6) | Building story by story in a conversation is too slow |
| Repair plan (8), with Rollback (10) | People trust the change marks |
| Approval (9), Team (13) | A second person joins |
| Sample project (11), Import a code base (12) | Someone other than Ilya wants to try it |
| Other methods | A second method has a working engine |
| A browser version, also for Linux and Windows | Someone who wants it does not use a Mac |
| A server of its own | Teamwork or the browser version cannot work without one |
| API keys | Someone wants to use another model, such as Qwen or DeepSeek |

**Never**

- A replacement for a company's Jira or Linear, or a copy kept in step with it.
- Just a code editor. Editing code in the app is the request to expect first, and to turn down.

## Invariants

- **INV-1 — Approval first:** IF a change may affect another document or a finished story, THEN the app shall mark it and leave it unchanged until a person approves.
- **INV-2 — Every change kept:** The app shall keep every change to a document in git.
- **INV-3 — Git stays invisible:** The app shall not require a person to know or use git.
- **INV-4 — Hand edits count:** IF a person edits a document by hand, inside or outside the app, THEN the app shall notice the edit and pass it on to the responsible persona.
- **INV-5 — One persona writes:** IF a role is not responsible for a document, THEN the app shall let that role suggest a change and not make it.
- **INV-6 — Map first:** The app shall open every project on the project map.
- **INV-7 — Own tools:** The app shall run every conversation in the person's own installed tool.
- **INV-8 — Honest about BMad:** IF the app cannot tell which BMad skill ran, or none ran, THEN the app shall say so.
- **INV-9 — Plain files:** The app shall keep every document and work item as an ordinary file in the project folder.

## Shared nouns and seams

| Noun | What it is | States | Where its record lives |
|---|---|---|---|
| Project | One folder that BMad works in | | The folder |
| Stage | A phase of BMad's workflow. Analyze and Plan run once for the project, then each epic is planned, built and checked | Not started, in progress, done | Worked out from the files |
| Document | Anything a stage produces for people to read, such as a PRD or a design | Draft, final | Its file |
| Epic | One capability a person can see working by itself | To refine, ready, in progress, done, dropped | BMad's ticket files |
| Story | One piece of an epic that a person can check in one sitting | To refine, ready, in progress, built, done, blocked, dropped | BMad's ticket files |
| Persona | A BMad role, such as John or Winston. One persona is responsible for each document | | BMad's skills |
| Conversation | A chat with one persona about one document, epic, story or the project | Open, closed | Claude's or Codex's own history. The app keeps what it is about |
| Skill run | One use of a BMad skill inside a conversation, with its time and tokens | Running, ended, unknown | The app |
| Change mark | A note that a document or story may be out of date, and why | Open, settled | The app, in the project folder |
| Next step | The one thing to do next | | Worked out by BMad, not stored |

```mermaid
erDiagram
    direction LR
    PROJECT ||--|{ STAGE : "goes through"
    STAGE ||--o{ DOCUMENT : produces
    STAGE ||--o{ EPIC : contains
    EPIC ||--o{ STORY : "splits into"
    PERSONA ||--o{ DOCUMENT : "is responsible for"
    DOCUMENT ||--o{ CONVERSATION : "is discussed in"
    EPIC ||--o{ CONVERSATION : "is discussed in"
    STORY ||--o{ CONVERSATION : "is discussed in"
    PERSONA ||--o{ CONVERSATION : holds
    CONVERSATION ||--o{ "SKILL RUN" : contains
    DOCUMENT ||--o{ "CHANGE MARK" : "may carry"
    STORY ||--o{ "CHANGE MARK" : "may carry"
    DOCUMENT }o--o{ DOCUMENT : feeds
```

*How the nouns relate.*

**Seams**

| Outside system | What crosses | Who owns the other side |
|---|---|---|
| BMad | Its skills, stages, work items and next step. The app reads them and starts skills | The BMad project |
| Claude Code and Codex | The app starts a conversation and gets back what ran, the time and the tokens | Anthropic and OpenAI. The person owns the account |
| Git | Every change to a document. GitHub is optional | The person |

```mermaid
flowchart LR
    P([Person]) <-->|reads, edits, approves| A[The app]
    A -->|starts a persona with a BMad skill| C[Claude Code or Codex]
    C -->|which skill ran, time, tokens| A
    B[BMad: skills, templates, ticket script] -->|stages, work items, next step| A
    C -->|follows| B
    C -->|writes documents and code| F[(Project folder in git)]
    F <-->|documents, marks, history| A
```

*What moves between the app and the systems around it.*

## Journeys

Epic numbers follow the provisional list in the Epic map.

**UJ-1: From an idea to a finished epic.** Ilya, a builder PM.

| Step | What happens | Epic |
|---|---|---|
| 1 | Opens the app in place of plain Claude. The app takes care of BMad | 2 |
| 2 | Sees the stages of the project, with the documents, work items and progress of each, and one next step | 1 |
| 3 | Starts the next step with one click. The right persona opens in their own Claude or Codex with the documents loaded, and the app shows which BMad skill ran | 2 |
| 4 | Works through every phase this way, from brainstorming to code, and can switch to another role. Each document shows what fed it, what it fed and whether a person approved it | 1, 2, 9 |
| 5 | Edits or comments in a document. The persona rereads it and reacts | 3 |
| 6 | Changes something upstream. The app marks what is affected and shows a plan, and rewrites nothing before approval. An approved change that turns out wrong can be taken back | 4, 8, 10 |
| 7 | Starts a build. Agents stop after each story until the pattern is set, then run the rest of the epic. Every epic shows its spec, its agent and its test results | 5, 6 |
| 8 | Checks the results against the epic's "Done when" list, tries the result and confirms that the epic is finished | 7 |
| 9 | Brings the team. Each person works on a different part and sees the whole project | 13 |

The journeys of a newcomer (11, 12) and of a teammate (13) are written when those epics come up.

## Capabilities Matrix
<!-- open -->

## Epic map
<!-- open -->

Provisional. Confirmed when this section settles, and the numbers are not final ids.

1. **Project map:** the stages, what each one produced, how far it is, and one next step.
2. **Persona conversations:** one click opens the responsible persona in the person's own Claude or Codex, and the person changes a document by talking to it. The app starts the right BMad skill and shows what ran, with its time and tokens.
3. **Hand editing:** the person edits or comments in the document itself, and the persona rereads it and reacts.
4. **Change marks:** a change upstream marks every document and story it may affect.
5. **Epic overview:** every epic with its spec, the agent that runs it, and its test results.
6. **Build runs:** the person starts a build that stops after each story, or runs the rest of the epic.
7. **Epic sign-off:** the evidence beside the "Done when" list. The person tries the result and confirms. Moves into Epic overview if it turns out to be one story.
8. **Repair plan:** a plan for the affected documents, which the person approves and walks through.
9. **Approval:** whether a person reviewed and approved a document.
10. **Rollback:** a way back to an earlier version.
11. **Sample project:** a newcomer starts a small app from scratch.
12. **Import a code base:** a newcomer starts from existing code.
13. **Team:** several people work on different parts and see the whole project. Still needs one concrete thing a person would see working.

Saved for these epics:

- Project map: a view suited to each artifact type.
- Project map: the app works out from the files when a stage is done.
- Approval: a spec review that warns about specific numbers.
- Epic overview: requirement IDs that can be followed to the code.

## Deferred decisions and risks
<!-- open -->
