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

- [Problem and users](#problem-and-users): what hurts, who has it, who it is not for
- [OKRs](#okrs): one goal, two measures in three bands, and what keeps them honest
- [Scope and non-goals](#scope-and-non-goals): the first release, what waits and for what, what never comes
- [Invariants](#invariants): nine rules that every epic obeys
- [Shared nouns and seams](#shared-nouns-and-seams): the words all epics share, and the systems outside
- [Journeys](#journeys): from an idea to a finished epic
- [Capabilities Matrix](#capabilities-matrix): which epic owns what
- [Epic map](#epic-map): 13 epics, one check each, and the first one
- [Deferred decisions and risks](#deferred-decisions-and-risks): what is open, who settles it and when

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
| OKR-1 **Stays in the app** | Epics finished without going back to plain Claude or Codex | 0 | All three: Epic sign-off, Change marks, Epic overview | Also the next project, from idea to its first finished epic | A team finishes an epic in it | Every return is written down when it happens, with the reason. Read at each epic's sign-off | E01 to E05 for Passable. Later epics as in the Epic map |
| OKR-2 **No reminders** | Times Ilya has to tell the agent to use BMad, per epic | At least 3 in the first 73 minutes of this project. Not yet counted per epic | 2 at most | 0 | 0 in a whole project | Counted from the saved conversations in each epic's retrospective | E02 |

**Counter-metrics**

- **BMad steps skipped**, counted at sign-off against the steps BMad expects for the epic. An unknown skill run counts as unknown, not as done. Keeps OKR-2 honest, because reminders also drop when nobody checks.
- **Epics reopened after sign-off.** Keeps OKR-1 honest, because an epic can be called finished too early.
- **Time and tokens per epic.** Keeps OKR-1 honest, because staying in the app can cost more than it saves. E01 and E02, built outside the app, are the baseline. [ASSUMPTION: the baseline is a proposal.]

[ASSUMPTION] **When an epic fails:** if Ilya goes back to plain Claude or Codex during one of the three epics, the next epic counts in its place.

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
| A third tool beside Claude and Codex, such as agy | Ilya asks for it after the first release |

**Never**

- A replacement for a company's Jira or Linear, or a copy kept in step with it.
- Just a code editor. Editing code in the app is the request to expect first, and to turn down.

## Invariants

[ASSUMPTION] Each rule binds an epic from the start, except that INV-1 and INV-4 hold from E04, which brings the marks.

- **INV-1 — Approval first:** IF a change may affect another document or a finished story, THEN the app shall mark the affected document or story and leave it unchanged until a person approves.
- **INV-2 — Every change kept:** The app shall keep every change to a document in git. [ASSUMPTION] Files that a person keeps out of git on purpose are the exception.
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
| Stage | A phase of BMad's workflow. The project has Analyze and Plan, once. Each epic then has its own plan, implement and validate | Not started, in progress, done | Worked out from the files |
| Document | Anything a stage produces for people to read, such as a PRD or a design | Draft, final | Its file |
| Epic | One capability a person can see working by itself | To refine, ready, in progress, done, dropped | BMad's ticket files |
| Story | One piece of an epic that a person can check in one sitting | To refine, ready, in progress, built, done, blocked, dropped | BMad's ticket files |
| Persona | A BMad role, such as John or Winston. One persona is responsible for each document. [ASSUMPTION] Mary, the analyst, is responsible for documents that BMad gives to nobody, such as research and brainstorms | | BMad's skills |
| Conversation | A chat with one persona about one document, epic, story or the project | Open, closed | Claude's or Codex's own history. The app keeps what it is about |
| Skill run | One use of a BMad skill inside a conversation, with its time and tokens | Running, ended, unknown | The app |
| Change mark | A note that a document or story may be out of date, and why | Open, settled | The app, in the project folder |
| Next step | The one thing to do next | | Worked out by BMad, not stored |

```mermaid
erDiagram
    direction LR
    PROJECT ||--|{ STAGE : "goes through"
    STAGE ||--o{ DOCUMENT : produces
    PROJECT ||--o{ EPIC : contains
    EPIC ||--|{ STAGE : "goes through"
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
| BMad | Its skills and their phases, work items and next step. The app reads them and starts skills | The BMad project |
| Claude Code and Codex | The app runs the person's installed, unmodified program in a window of the app, and gets back what ran, the time and the tokens | Anthropic and OpenAI. The person owns the account |
| Git | Every change to a document. GitHub is optional | The person |

```mermaid
flowchart LR
    P([Person]) <-->|reads, edits, approves| A[The app]
    A -->|starts a persona with a BMad skill| C[Claude Code or Codex]
    C -->|which skill ran, time, tokens| A
    B[BMad: skills, templates, ticket script] -->|skill phases, work items, next step| A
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
| 7 | Starts a build. Agents stop after each story until the pattern is set, then run the rest of the epic. Every epic shows its spec, its agent and its test results | E02, E05, E07 |
| 8 | Checks the results against the epic's "Done when" list, tries the result and confirms that the epic is finished | E03 |
| 9 | Brings the team. Each person works on a different part and sees the whole project | E11 |

The first release covers steps 1 to 4 without approval, the marks in step 6, building story by story and the overview in step 7, and step 8. The rest comes later, as listed under Scope.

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

The 13 epics and the first release are Ilya's choice. The **Check** lines of E01 to E05 are confirmed. [ASSUMPTION: the **Check** lines of E06 to E13 are proposals, settled in each epic's own PRD.]

E01 to E05 are the first release, in build order. E06 to E13 follow the conditions under Scope, not their numbers.

**First epic: E01 Project map,** after a short test (a spike) of E02 in Ilya's own Claude and Codex on the Mac. Running real personas there is the riskiest part, and the map alone is close to boards that already exist.

### E01: Project map

- **Owns** CAP-1. Shows a person every stage of a project, with its documents, work items and progress, and one next step.
- **Check:** Ilya opens this project and finds every stage, document and epic without opening a folder.
- **Moves** OKR-1. **Needs** nothing.

Saved for this epic:

- A view suited to each type of document.
- The app works out from the files when a stage is done.
- Each document shows what fed it and what it fed.

### E02: Persona conversations

- **Owns** CAP-2. Opens the right persona in the person's own Claude or Codex, with the documents loaded. The person changes a document, or builds a story with the developer persona, by talking to it.
- **Check:** One click on the next step opens the right persona, and the app names the BMad skill that ran. [ASSUMPTION] In Codex it may say that it cannot tell, if the spike shows that it cannot be known.
- **Moves** OKR-1, OKR-2. **Needs** E01.

Saved for this epic:

- The app sets BMad up in a new project, so that nobody does it by hand.
- Switching to another role.
- Conversations about the project, an epic or a story.
- Time and tokens for each skill run.
- Keeping each change in git, and holding other roles to suggestions.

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
- [ASSUMPTION] **Also in this epic:** a person settles a mark as "still fine" or "needs work", and an edit made by hand reaches the responsible persona when its conversation next opens.
- **Moves** OKR-1. **Needs** E01, E02.

Saved for this epic:

- Counting the marks that turn out to be wrong, because false marks teach people to ignore them.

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

- **Owns** CAP-4. Turns change marks into a repair plan that a person approves before anything changes.
- **Check:** After one change, Ilya approves a plan and every affected document is brought in line.
- **Moves** OKR-1. **Needs** E02, E04.

### E09: Rollback

- **Owns** CAP-4. Brings back an earlier version of a document.
- **Check:** Ilya takes back an approved change, and the document reads as it did before.
- **Moves** OKR-1. **Needs** E02.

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

**Deliberately not decided here**

| ID | Question | Who settles it | Needed by |
|---|---|---|---|
| OQ-1 | Which BMad versions does the app support? | The architecture | Before E01 is built |
| OQ-2 | May a person talk to another persona while a story is being built? | E02 | When E02 is detailed |
| OQ-3 | Is a repair approved one document at a time, or as a whole plan? | E08 | When E08 is detailed |
| OQ-4 | How does a second person join, and do they need a GitHub account? | E11 | When a second person joins |
| OQ-5 | What does a newcomer go through first, and what does the map show for code without BMad documents? | E12, E13 | When someone else wants to try it |
| OQ-6 | What is the product called? BMad's trademark policy does not allow "BMad" in the name | Ilya | Before the first public release |
| OQ-7 | Which open-source licence does it get? | Ilya | Before the first public release |
| OQ-8 | Do Anthropic's and OpenAI's terms allow others to use an app that runs their tools? | Ilya, with the architecture | Before anyone else uses it |
| OQ-9 | Can the app run a real persona in Claude and in Codex on the person's own plan, and name the skill that ran? [ASSUMPTION] If it fails in Claude, the plan stops there and is rethought | The spike, decided by Ilya | Before E01 is built |
| OQ-10 | Before epics exist, does the app work out the next step from BMad's routing files, or ask BMad in a conversation? BMad's ticket script covers tickets only | The architecture | Before E01 is built |
| OQ-11 | Does a final document count as approved by a person, and where is an approval kept? | E10 | When E10 is detailed |

**Risks to the whole**

| Risk | What is being done |
|---|---|
| Real personas have never run in the app's window on a Mac with a real plan | A spike before E01 |
| Codex could not prove which BMad skill ran in an earlier test with a scripted model, and that proof matters most | The spike tests it again. INV-8 makes the app say when it cannot tell |
| BMad changes fast: six releases in 23 days | The architecture decides which versions to support (OQ-1) |
| Others may already do this. SignalsAI describes updating documents after a changed decision, and nobody here has tried it | Try it before E04 is detailed |
| Only one person wants this so far, and that person is also the judge | Accepted. Nothing is built for newcomers until someone asks. Why others dropped BMad is also a belief and not measured |
| The app is built inside itself, so one bad build can stop the work | Repairs from outside are allowed and written down, and git keeps every version |
