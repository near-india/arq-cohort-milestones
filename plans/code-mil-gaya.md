# Milestone Plan: Code Mil Gaya (CMG)

## Team

| | |
|---|---|
| **Team name** | Code Mil Gaya (CMG) |
| **Track** | Campus & Industrial Operations |
| **Team lead** | Manish Sharma (@manishhshrma) |
| **Team repository** | TBD (to be updated in a follow-up commit) |
| **Ideathon presentation** | TBD (anyone-with-link view deck to be added) |

| Member | GitHub handle |
|---|---|
| Manish Sharma | @manishhshrma |
| Amruta Lokare | TBD |
| Gargi Dhabale | TBD |
| Ayush Patil | TBD |

## Overview

**The problem:** Reporting campus issues (such as uncleaned classrooms or faulty equipment) currently requires hunting down staff in person, leading to high physical effort, zero request tracking, and response delays.

**Who the users are:** Students, faculty members, and maintenance/support staff at Terna Engineering College.

**Why it matters:** A guided agentic intake and routing workflow cuts manual coordination, tracks tickets end-to-end, and escalates high-cost or sensitive actions to humans.

## Project details

**Tech stack:** Python 3, messaging/web intake adapter (WhatsApp/Web/Mobile mock), LLM/extraction layer, ticket API backend, `.env` secrets management, automated tests.

**Architecture:** Input (text/voice/photo) -> Extract (category, room, urgency) -> Decide (priority, technician) -> Tool/Action (create ticket, notify) -> Observe & Verify (auto re-route if unacknowledged in 3 min) -> Human Approval (high-cost/risky) -> Confirmation & tracking link.

**Data and tools:** Campus location/room map, maintenance category rules, ticket creation/status APIs, and notification hooks. No unconsented personal data, medical records, passwords, or raw API keys stored in repo or logs.

**Mockups (optional):** TBD (chat/WhatsApp intake flow showing ticket ID, 3-minute re-route status, and admin approval prompt).

## Out of scope

- Autonomous approval of high-cost purchases, payments, or irreversible administrative changes without human sign-off.
- Direct unauthenticated writes to private ERP, payroll, or student record databases.

## Standard deliverables

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 0a | Licence | MIT licence file added in Month 2 | `LICENSE` exists in the team repository root |
| 0b | Documentation | `README.md` with setup steps, `.env.example`, and run instructions | Mentor clones repo and runs the agent following `README.md` |
| 0c | Testing guide | Unit/integration tests for extraction, routing, and guardrails | Mentor runs test suite and all checks pass |
| 0d | Short write-up | Monthly summary post covering features, limits, and AI usage | Link included in the monthly delivery PR |
| 0e | Decision notes | Short notes in `docs/decisions/` on choices, rejections, and tradeoffs | Mentor reviews notes matching that month's PR changes |

## Deliverables by month

### Month 2: Core agent

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Issue intake & ticket creation | Parses text/voice/photo reports into category, room, and urgency, then creates a ticket with tracking ID | Run 5 sample campus reports; each produces valid fields and a ticket ID |
| 2 | Re-route guard & loop limit | Auto re-routes if unacknowledged within configured timeout and halts on retry/loop limits | Simulate unacknowledged ticket and failed call; verify re-route and clean stop |

### Month 3: Safe and private

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Secret/PII redaction & kill switch | Strips keys/tokens/PII before logging; env kill switch stops agent runs | Run mock fixtures and toggle kill switch; zero leakage and immediate halt |
| 2 | Human approval gate | Blocks high-cost or external actions until explicit human approval | Trigger simulated high-cost ticket; stays pending until approved |

### Month 4: Real-world testing

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Pilot & failure log | After Gate 2 check, test with consenting students/staff and log accuracy + cost/task | Review report with prompts, pass/fail counts, and cost metrics |

### Month 5: Improve and deploy

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Hardened deployment | Fix top Month 4 failures, pin dependencies, publish reproducible run setup | Mentor pulls tagged commit and runs end-to-end demo cleanly |

### Month 6: Final package and pitch (Gate 3)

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
