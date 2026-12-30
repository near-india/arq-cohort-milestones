# Milestone Plan: <Team name>

<!--
How to use this template
1. Copy this file to plans/<team-slug>.md
2. Fill in every section. Delete these comments and the example rows.
3. Open a pull request titled "Plan: <team name>" that adds only this file.
AI can help you write this. Make sure it is accurate and every member can explain it.
Be specific: every deliverable needs a way to check it.
-->

## Team

| | |
|---|---|
| **Team name** | |
| **Track** | <!-- Safe & Controlled AI / Private & Verifiable AI / Research & Code Assistants / Campus & Industrial Operations / Open Innovation --> |
| **Team lead** | <!-- name and GitHub handle --> |
| **Team repository** | <!-- link --> |
| **Ideathon presentation** | <!-- link to the slides your team presented at the ideathon. Anyone with the link must be able to view them. --> |

| Member | GitHub handle |
|---|---|
| | |
| | |

## Overview

<!-- 3 short parts. -->

**The problem:**

**Who the users are:**

**Why it matters:**

## Project details

**Tech stack:**

**Architecture:** <!-- How the parts fit together. A diagram or sketch is welcome. -->

**Data and tools:** <!-- What data the agent uses, and what tools it can call. Say whether any personal data is involved. -->

**Mockups (optional):**

## Out of scope

<!-- What the project will NOT do. This keeps expectations realistic. -->

-
-

## Standard deliverables

<!--
These apply to every monthly delivery from month 2 to month 6. Write them ONCE, here:
say what each one means for YOUR project and how a mentor can check it.
The italic examples are a starting point; replace them with your own.
0a (licence) is checked once, in month 2. 0b to 0e are checked every month:
each delivery links to what changed that month.
-->

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 0a | Licence | MIT or Apache 2.0, added in month 2 | Licence file present (checked once, in month 2) |
| 0b | Documentation | *Example: a README with setup steps and how to run the agent, kept up to date as features are added* | *Example: mentor follows the README on a fresh machine and the agent runs* |
| 0c | Testing guide | *Example: tests for the core functions, with instructions for running them; new features get new tests* | *Example: mentor runs the tests and they pass* |
| 0d | Short write-up | *Example: a short post each month on what was built, usable for the ArQ and ISTE showcase* | *Example: post linked in the delivery report* |
| 0e | Decision notes | *Example: a note for each significant design choice made that month: what was chosen, what was rejected, why, and the tradeoff* | *Example: notes present in the repository* |

## Deliverables by month

<!--
Month 1's hand-in is this plan, as a pull request (Gate 1). Milestone deliveries start in month 2.
Months 2 to 5: your own features only, as many rows as you need, numbered 1, 2, 3...
The standard deliverables above apply every month, so don't repeat them here.
Month 6 has no new features: it is the final evaluation package.
"How to verify" must be something a mentor can actually do and see the result of.

The month names below are a suggested path, not a rule. Rename, reorder, merge or replace
them. Your mentor approves your choice when approving this plan (Gate 1).

Delete the two italic example rows once you have added your own.
-->

### Month 2: Core agent

<!-- Your agent does its main job, start to finish, for one simple case. -->

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | *Example (research assistant): Paper summary* | *Given a link to a research paper, the agent returns a summary of its key claims, each pointing to the section it came from* | *Run it on 3 papers; every claim matches the section it cites* |
| 2 | *Example (code review assistant): Pull request review* | *The agent reviews a pull request and comments on bugs it finds, with a suggested fix for each* | *Run it on a pull request with 3 planted bugs; it flags at least 2 with a sensible fix* |

### Month 3: Safe and private

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | | | |

### Month 4: Real-world testing

<!-- Real users or real data, as your project allows. Before any real-user pilot, go through the Gate 2 safety check with your mentor. -->

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | | | |

### Month 5: Improve and deploy

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | | | |

### Month 6: Final package and pitch (Gate 3)

<!-- No new features this month. Keep the standard deliverables up to date and complete the final evaluation package below. -->

### Final evaluation package (month 6)

| Deliverable | What it must show |
|---|---|
| Working agent | Solves the problem in this plan, end to end |
| Public GitHub repository | Clean code, a licence, setup instructions anyone can follow, no secrets, every change merged through a reviewed pull request |
| Decision notes | One short note per significant design choice, written by the team |
| Safety and privacy note | What the agent can and cannot do, loop limits, sandboxing, how personal data is handled, how a human stops it |
| Testing report | What it was tested with (real users or real data), what worked, what failed, cost per task |
| Technical report (4 to 6 pages) | Architecture, models and tools used, evaluation results, next steps |
| Demo video (3 minutes) | The agent solving a real task, start to finish |
| Final pitch | 5-minute live demo and pitch, plus Q&A |

## Gates

These apply to every team and are not up for change:

- **Gate 1:** this plan is approved by the mentor, at the end of month 1.
- **Gate 2:** a flexible safety check with your mentor before real people use your agent, at any Build Day or office hours. It covers loop limits, secret handling, human approval for risky actions, a way to switch the agent off, and sandboxing where the tools need it. It is guidance, not pass or fail; only real personal data and exposed keys must be fixed before a pilot.
- **Gate 3:** final evaluation in month 6 by the mentor panel. ISTE publishes the results.

## Changes to this plan

<!-- Leave empty. Any later change is a new pull request that the mentor approves. -->
