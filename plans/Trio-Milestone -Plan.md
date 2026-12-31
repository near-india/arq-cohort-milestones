# Milestone Plan: <Trio>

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
| **Team name** |Trio |
| **Track** |  Campus & Industrial Operations  |
| **Team lead** | Jiya Thakur & JiyaThakur28 |
| **Team repository** |<https://github.com/JiyaThakur28/civiora-ai-->  |
| **Ideathon presentation** | <https://1drv.ms/p/c/a834c5e9d5a35344/IQDRtjG0T04_R7XpXlDcYXpbAWdUDI9IVMC3XNzww5kJt-4?e=rSdDy9--> |

| Member | GitHub handle |
|Jiya Thakur |JiyaThakur28|
|Gauri Vakkar | gaurivakkar-gif|
|Aishwarya Ganji |GanjiAish124 |

## Overview

<!-- 3 short parts. -->

**The problem:**
Selecting a suitable construction site for a proposed project requires analysing project documents, site conditions, suitability and potential risks. This process can be time-consuming and difficult without proper guidance.
**Who the users are:**
Construction planners, civil engineers, project developers, architects and people involved in construction project planning.

**Why it matters:**
Choosing an unsuitable construction site can lead to safety concerns, financial losses, project delays and environmental problems. CIVIORA AI aims to make preliminary site evaluation easier through AI-assisted document analysis and risk assessment.
## Project details

**Tech stack:**
To be finalised based on the selected AI models, document-processing tools, backend, frontend and database.
**Architecture:**

The user uploads a project document. The AI agent extracts and analyses the information and generates a preliminary report. It then evaluates the proposed construction site using available site information and relevant data. If the site appears unsuitable, it suggests alternative locations and identifies potential risks. Finally, it generates a comprehensive assessment report.
**Data and tools:**
Project documents uploaded by users, proposed site information, relevant geographical and environmental information, and AI-based document analysis tools. Personal data handling will be minimised.

**Mockups (optional):**
To be developed.
**Mockups (optional):**

## Out of scope

- CIVIORA AI will not replace professional civil engineers, architects or certified site inspectors.
- It will not provide legally binding construction approvals.
- It will not guarantee that a construction site is completely risk-free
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
| 0a | Licence | Add an appropriate open-source licence to the project in Month 2. | Mentor checks that the licence file exists. |
| 0b | Documentation | Maintain a README containing project information, setup instructions and features. | Mentor follows the README instructions. |
| 0c | Testing guide | Maintain test cases for document analysis, site evaluation and risk assessment. | Mentor follows the testing instructions. |
| 0d | Short write-up | Publish a short monthly update explaining completed work and improvements. | Mentor checks the monthly update. |
| 0e | Decision notes | Record important technical decisions and reasons behind them. | Mentor reviews the decision notes. |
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
|1 | Document upload | Create a basic interface where users can upload project-related documents. | Upload a sample PDF and confirm that it is accepted. |
| 2 | AI document analysis | Develop an AI agent that extracts and analyses information from uploaded documents. | Upload a sample document and check whether the extracted information is accurate. |
| 3 | Preliminary report | Generate a preliminary project analysis report from the uploaded document. | Mentor uploads a sample document and checks the generated report. |

### Month 3: Safe and private

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Site information input | Allow users to provide the proposed construction site's location and relevant details. | Enter sample site information and verify that it is stored or processed correctly. |
| 2 | Site suitability analysis | Develop an AI-assisted system to evaluate the suitability of the proposed site using available information. | Test with sample site information and review the assessment. |
| 3 | Privacy and safety | Implement appropriate data protection, access controls and limitations on AI-generated assessments. | Mentor reviews the privacy and safety measures. |

### Month 4: Real-world testing


| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Risk assessment | Identify potential construction, environmental and location-related risks using available data. | Test sample cases and check whether relevant risks are identified. |
| 2 | Alternative site suggestions | Suggest potentially suitable alternative locations when the proposed site has suitability concerns. | Provide a sample unsuitable-site case and review the suggestions. |
| 3 | Testing report | Document the results, limitations and errors found during testing. | Mentor reviews the testing report. |

### Month 5: Improve and deploy

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Integrated AI agent | Integrate document analysis, site evaluation, risk assessment and alternative suggestions. | Test the complete workflow using a sample project. |
| 2 | Final report generation | Generate a comprehensive report containing all analysis results. | Mentor uploads a sample document and checks the final report. |
| 3 | System improvements | Improve the interface, accuracy, reliability and performance based on testing feedback. | Compare testing results before and after improvements. |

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
