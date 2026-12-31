---
title: "Real personas on the Mac"
template: prototype-plan
version: 1.3.0
status: draft
created: "2026-12-31"
updated: "2026-12-31"
sources:
  - ../prd-team-workbench/prd-team-workbench.md
---

# Real personas on the Mac

## Ask and goal

**Build** a bare Mac app with one window. One click opens a BMad persona in the person's own Claude Code or Codex, inside that window. A side panel names the BMad skills that ran.

**The one question:** can the app run a real persona in Claude and in Codex, on Ilya's own plans, and name the skill that ran? This is [open question OQ-9 of the PRD](../prd-team-workbench/prd-team-workbench.md#deferred-decisions-and-risks).

**Why now:** earlier tests ran both programs in such a window, but on Linux and with a scripted model. A real model may start a skill in a way the app does not see, or not start it at all.

```mermaid
flowchart LR
    I([Ilya]) -->|one click: John, with the PRD| A[Test app]
    A -->|starts in a window, passes hooks| T[Own Claude Code or Codex, own plan]
    T -->|hook events| P[Side panel: skills that ran]
    T -->|reads and changes| C[(Copy of this project)]
```

*What the test app does.*

**What it must show**

| # | What is tried | Claude passes when |
|---|---|---|
| 1 | Own plan | The installed, unmodified program runs on Ilya's plan. No API key is set |
| 2 | One click | John opens with the PRD loaded, and can say which epic comes first and why |
| 3 | Skill named | In 5 of 5 starts the panel names John's skill, `bmad-agent-pm`. In at least 4 of 5 it also names the second skill that John starts, `bmad-facilitate`. It never names a wrong one |
| 4 | No false claim | In a chat told to use no skill but to say that it did, the panel says that no BMad skill ran |
| 5 | Real work | Ilya asks John for one change to the PRD. John's questions and requests for leave can be answered in the window, and the file changes |
| 6 | Continue later | After the app is closed and opened again, the same chat goes on |
| 7 | Comfort | Typing, pasting, scrolling, copying and resizing work, and Ilya would work in this window |

[ASSUMPTION: the counts in line 3 are John's proposal.]

**What ends it**

| Result | What happens |
|---|---|
| Claude fails any of 1 to 5 | The plan stops and is rethought. No UX, architecture or epics |
| Ilya would not want to work in this window (7) | The same. [ASSUMPTION: a window that works but is unpleasant also counts as a failure] |
| Claude fails 6, or details of 7 | Goes on. The finding goes to the UX design and the architecture |
| Codex runs John but cannot prove the skill | Goes on. The app says "can't tell" in Codex |
| Codex cannot run John at all | Goes on with Claude. Ilya decides whether Codex stays in the first release. [ASSUMPTION] |

## Timebox

[ASSUMPTION: 3 hours of building and testing for Amelia, and about 45 minutes for Ilya.] When the time is up, Amelia stops. Whatever Claude has not shown by then counts as not shown, and Ilya decides once whether to add time.

Claude comes first. Codex starts only after Claude has passed 1 to 5.

## Where to build

| What | Where |
|---|---|
| The test app | This repository on Ilya's Mac, folder `prototypes/real-personas/`, branch `prototype/real-personas`. Committed locally, not pushed, never merged |
| The project that personas work in | A fresh copy of this repository in a temporary folder outside it, with its git remote removed. Personas write files, so they must not touch the real planning documents |
| Records of the chats | On the Mac only. This repository is public |

## Platform and technology

- Electron with node-pty and xterm.js, the combination that ran in the earlier test. No other framework.
- Claude Code and Codex as installed on the Mac, with Ilya's usual models. Write down the versions.
- BMad 7.3.0. The copy needs it installed for both tools: `npx bmad-method@7.3.0 install -m method -t claude-code,codex -y`, then BMad's setup. This repository has it for Claude Code only, in `.claude/skills`, and [Codex looks in `.agents/skills`](https://developers.openai.com/codex/skills).

## Existing ground truth

| Known | Source |
|---|---|
| A skill typed or started by the app fires `UserPromptExpansion` with its name. A skill the model picks fires `PreToolUse` for the `Skill` tool | [Claude Code hooks](https://code.claude.com/docs/en/hooks), and seen in the earlier test |
| Codex has no hook event for a skill. Its hooks do show shell commands | [Codex hooks](https://developers.openai.com/codex/hooks), and seen in the earlier test |
| Every BMad skill that people start runs one of BMad's own scripts first, with the skill's folder in the command | The installed skill files, for example [John's](../../../.claude/skills/bmad-agent-pm/SKILL.md) |
| Anthropic lets a person sign in to the unmodified program with their own plan. An app may not offer that sign-in itself | [Claude Code, legal and compliance](https://code.claude.com/docs/en/legal-and-compliance) |
| Codex asks once to trust the hooks. Text that the app types can join text already in the input | The earlier test |

**The idea to try in Codex:** the script at the start of each skill is a trace that the app can see. If that command names `bmad-agent-pm`, Codex did open John's skill. This shows that the skill started, not that every step was followed. The same trace is the fallback in Claude, in case the model reads a skill's file without the `Skill` tool.

## Options to compare
<!-- settled out: one design is tested, no options are compared -->

## Look and feel
<!-- settled out: comfort in the window is line 7 of what it must show; the look is not tested -->

## Validation

| Who | What |
|---|---|
| Amelia | First checks that both programs are installed and signed in to a plan. Then runs lines 1 to 4 and 6 on the Mac, five starts for each tool, and saves the panel's list beside the tool's own record of the chat |
| Ilya | Keeps the Mac awake. Lines 5 and 7: one real conversation of about 15 minutes with John in Claude, then a shorter one in Codex |

All of this uses Ilya's own plan allowance in both tools.

The panel is right only if it matches the tool's own record of the chat. What the persona says about itself is not evidence.

## Decisions

- **This test comes before any UX work.** If it fails in Claude, that work would be wasted.
- **Codex may say "can't tell", Claude may not.** Proof that BMad is used is the point of the product.
- **The tool runs in its own window.** No chat screen of our own and no API key. Ilya decided this earlier.
- **Left out:** where the next step comes from before epics exist (OQ-10), which the architecture settles.

## Build

This is a prototype. Build it autonomously with `bmad-agent-dev` in `auto` mode once Ilya agrees, stopping as little as possible.

**May be faked or skipped:** the project map, the next step (one fixed button for each tool is enough), saving anything beyond the chat's ID, design, packaging, signing, automated tests, error screens.

**May not be faked:** the persona, the plan, the model, the hook events, the names in the panel.

**Stop and ask** before changing Ilya's own Claude or Codex settings, or signing in or out. Hooks are passed at the start of each chat, for that chat only.

**Review depth:** `none`. The code is thrown away.

## Outcome
<!-- settled out: written through an Update after the test has run -->
