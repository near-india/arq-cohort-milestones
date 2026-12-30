# Milestone Plan: Code Mil Gaya (CMG)

## Meta

| Field | Value |
| :--- | :--- |
| **Team name** | Code Mil Gaya (CMG) |
| **Track** | Campus & Industrial Operations |
| **Team lead** | Manish Sharma (@manishhshrma) |
| **Team repository** | https://github.com/manishhshrma/campuscare-ai |
| **Ideathon presentation** | TBD (anyone-with-link view deck to be added) |

| Member | GitHub handle |
| :--- | :--- |
| Manish Sharma | @manishhshrma |
| Amruta Lokare | TBD |
| Gargi Dhabale | TBD |
| Ayush Patil | TBD |

## Overview

* **The problem:** Reporting campus issues (such as uncleared classrooms or faulty equipment) currently requires hunting down staff in person, leading to high physical effort, zero request tracking, and response delays.
* **Who the users are:** Students, faculty members, and maintenance/support staff at Terna Engineering College.
* **Why it matters:** A guided agentic intake and routing workflow cuts manual coordination, tracks tickets clearly, and speeds up resolution.

## Project details

* **Tech stack:** Python, MCP / FastMCP starter agent, IronClaw sandbox policies, local Ollama models (`llama3.1:8b`, `qwen2.5-coder:7b`), and NEAR AI / TEE-hosted models for demo or production where applicable.
* **Architecture:** Input intake (chat/form) -> validation & category routing -> sandboxed tool execution with human-in-the-loop approval for write/escalation actions -> ticket ID & status tracking.
* **Data and tools:** Campus issue taxonomy, room/asset reference data, ticketing/routing connector (behind network allowlists), and `.env`-backed configuration.
* **Rollbacks (optional):** Disable automated write/escalation connectors, fall back to manual queue logging, and revert to the last tagged `main` commit.
* **Out of scope:** Direct unauthenticated database mutations, autonomous high-risk approvals without human sign-off, and full campus ERP replacement in Month 1.

## Security & guardrails

* **Autonomous approval boundaries:** Read/classification actions can run automatically; ticket creation, reassignment, or external notifications require explicit confirmation/approval rules.
* **Prompt injection / untrusted input:** Treat all student/user issue text as untrusted; enforce schema validation, allowlisted domains, loop/iteration caps, and no secrets in prompts or logs.

## Standard deliverables

| Deliverable | Specification | How to verify |
| :--- | :--- | :--- |
| Milestone plan | This `plans/code-mil-gaya.md` file submitted via PR #3 | PR open and linked in `near-india/arq-cohort-milestones` |
| Team repository | Public template-based repo at `https://github.com/manishhshrma/campuscare-ai` | Repo accessible with starter folders (`01-mcp-starter`, `02-ironclaw-sandbox`, `04-local-first`) |
| Presentation deck | Shareable overview deck for Build Day | Anyone-with-link view URL added in follow-up commit |
| Mockups (optional) | Intake & ticket status flow visuals | Added in follow-up commit if finalized |
