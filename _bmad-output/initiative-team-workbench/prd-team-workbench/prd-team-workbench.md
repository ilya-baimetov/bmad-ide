---
title: "Team Workbench (working title)"
template: prd
version: 1.5.0
status: draft
created: "2026-12-28"
updated: "2026-12-31"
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
| OKR-1 **Stays in the app** | Epics finished without going back to plain Claude or Codex | 0 | All three: Epic sign-off, Change marks, Epic overview | Also the next project, from idea to its first finished epic | A team finishes an epic in it | Every return is written down when it happens, with the reason. Read at each epic's sign-off | E01 to E05 |
| OKR-2 **No reminders** | Times Ilya has to tell the agent to use BMad, per epic | At least 3 in the first 73 minutes of this project | 2 at most | 0 | 0 in a whole project | Counted from the saved conversations in each epic's retrospective | E02 |

**Counter-metrics**

- **BMad steps skipped**, counted at sign-off. Keeps OKR-2 honest, because reminders also drop when nobody checks.
- **Epics reopened after sign-off.** Keeps OKR-1 honest, because an epic can be called finished too early.
- **Time and tokens per epic.** Keeps OKR-1 honest, because staying in the app can cost more than it saves.

**What counts as going back:** any BMad work done in plain Claude or Codex. Repairing the app from outside when it does not start is written down, but does not count.

## Scope and non-goals

**In the first release, in this order**

1. Project map (E01) and Persona conversations (E02). After these two, work moves into the app.
2. Epic sign-off (E03), Change marks (E04) and Epic overview (E05), built inside the app.

It is a desktop app for the Mac. It works with Claude and with Codex, each on the person's own plan.

**Later, and what brings each one in**

| What | Comes in when |
|---|---|
| Hand editing (E06) | The first release has passed |
| Build runs (E07) | Building story by story in a conversation is too slow |
| Repair plan (E08), with Rollback (E09) | People trust the change marks |
| Approval (E10), Team (E11) | A second person joins |
| Sample project (E12), Import a code base (E13) | Someone other than Ilya wants to try it |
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

**UJ-1: From an idea to a finished epic.** Ilya, a builder PM.

| Step | What happens | Epic |
|---|---|---|
| 1 | Opens the app in place of plain Claude. The app takes care of BMad | E02 |
| 2 | Sees the stages of the project, with the documents, work items and progress of each, and one next step | E01 |
| 3 | Starts the next step with one click. The right persona opens in their own Claude or Codex with the documents loaded, and the app shows which BMad skill ran | E02 |
| 4 | Works through every phase this way, from brainstorming to code, and can switch to another role. Each document shows what fed it, what it fed and whether a person approved it | E01, E02, E10 |
| 5 | Edits or comments in a document. The persona rereads it and reacts | E06 |
| 6 | Changes something upstream. The app marks what is affected and shows a plan, and rewrites nothing before approval. An approved change that turns out wrong can be taken back | E04, E08, E09 |
| 7 | Starts a build. Agents stop after each story until the pattern is set, then run the rest of the epic. Every epic shows its spec, its agent and its test results | E05, E07 |
| 8 | Checks the results against the epic's "Done when" list, tries the result and confirms that the epic is finished | E03 |
| 9 | Brings the team. Each person works on a different part and sees the whole project | E11 |

The journeys of a newcomer (E12, E13) and of a teammate (E11) are written when those epics come up.

## Capabilities Matrix

| ID | Capability | Owning Epics | OKRs Moved |
|---|---|---|---|
| CAP-1 | **See the whole project** | E01, E05 | OKR-1 |
| CAP-2 | **Work with personas, with proof that BMad is used** | E02 | OKR-1, OKR-2 |
| CAP-3 | **Edit documents by hand** | E06 | OKR-1 |
| CAP-4 | **Keep documents in line after a change** | E04, E08, E09 | OKR-1 |
| CAP-5 | **Build and finish epics** | E03, E05, E07 | OKR-1 |
| CAP-6 | **Work as a team** | E10, E11 | OKR-1, Excellent band |
| CAP-7 | **Get started** | E12, E13 | None yet. No goal covers newcomers |

## Epic map

The 13 epics and the first release are Ilya's choice. [ASSUMPTION: every **Check** line is John's proposal, to be confirmed by name for E01 to E05, and in each later epic's own PRD for E06 to E13.]

E01 to E05 are the first release, in build order. E06 to E13 follow the conditions under Scope, not their numbers.

[ASSUMPTION] **First epic: E01 Project map,** after a short test (a spike) of E02 in Ilya's own Claude and Codex on the Mac. Running real personas there is the riskiest part, and the map alone is close to boards that already exist.

### E01: Project map

- **Owns** CAP-1. Shows a person every stage of a project, with its documents, work items and progress, and one next step.
- **Check:** Ilya opens this project and finds every stage, document and epic without opening a folder.
- **Moves** OKR-1. **Needs** nothing.

Saved for this epic:

- A view suited to each type of document.
- The app works out from the files when a stage is done.
- Each document shows what fed it and what it fed.

### E02: Persona conversations

- **Owns** CAP-2. Opens the right persona in the person's own Claude or Codex, with the documents loaded. The person changes a document by talking to it.
- **Check:** One click on the next step opens the right persona, and the app shows which BMad skill ran or that it cannot tell.
- **Moves** OKR-1, OKR-2. **Needs** E01.

Saved for this epic:

- Switching to another role.
- Conversations about the project, an epic or a story.
- Time and tokens for each skill run.

### E03: Epic sign-off

- **Owns** CAP-5. Puts the evidence beside each line of an epic's "Done when" list. The person tries the result and confirms.
- **Check:** Ilya finishes this epic itself inside the app.
- **Moves** OKR-1. **Needs** E01, E02.

Saved for this epic:

- The list of returns to plain Claude or Codex, with reasons.
- The count of BMad steps skipped and of epics reopened.

### E04: Change marks

- **Owns** CAP-4. Marks every document and story that a change may affect, and says why.
- **Check:** Ilya rewords one requirement, inside or outside the app. Everything it may affect is marked, and nothing else changes.
- **Moves** OKR-1. **Needs** E01.

### E05: Epic overview

- **Owns** CAP-1, CAP-5. Shows every epic with its spec, the agent that runs it and its test results.
- **Check:** Ilya sees which epics are finished, and the test results of each, without asking an agent.
- **Moves** OKR-1. **Needs** E01, E02.

Saved for this epic:

- Requirement IDs that can be followed to the code.

### E06: Hand editing

- **Owns** CAP-3. Lets a person edit or comment in the document itself.
- **Check:** Ilya changes one line and leaves one comment, and the persona rereads the document and reacts to both.
- **Moves** OKR-1. **Needs** E02.

### E07: Build runs

- **Owns** CAP-5. Starts a build that stops after each story, or runs the rest of the epic.
- **Check:** One epic is built with only the stops that Ilya chose.
- **Moves** OKR-1. **Needs** E05.

### E08: Repair plan

- **Owns** CAP-4. Turns change marks into a plan that a person approves and walks through, one document at a time.
- **Check:** After one change, Ilya approves a plan and every affected document is brought in line.
- **Moves** OKR-1. **Needs** E02, E04.

### E09: Rollback

- **Owns** CAP-4. Brings back an earlier version of a document.
- **Check:** Ilya takes back an approved change, and the document reads as it did before.
- **Moves** OKR-1. **Needs** E01.

### E10: Approval

- **Owns** CAP-6. Shows whether a person reviewed and approved a document.
- **Check:** Each document on the map shows who approved it, or that nobody did.
- **Moves** OKR-1 (Excellent). **Needs** E01.

Saved for this epic:

- A spec review that warns about specific numbers.

### E11: Team

- **Owns** CAP-6. Lets several people work on different parts and see the whole project.
- **Check:** A second person opens the same project on their own computer and sees Ilya's work.
- **Moves** OKR-1 (Excellent). **Needs** E10.

### E12: Sample project

- **Owns** CAP-7. Gives a newcomer a small app to build from scratch.
- **Check:** Someone new to BMad reaches their first finished document without help.
- **Moves** none yet. **Needs** E01, E02.

### E13: Import a code base

- **Owns** CAP-7. Starts from code that already exists.
- **Check:** The map shows a project that has code and no BMad documents, and offers a next step.
- **Moves** none yet. **Needs** E01, E02.

## Deferred decisions and risks
<!-- open -->
