# Milestone Plan: Syntax Nova

## Team

| | |
|---|---|
| **Team name** | Syntax Nova |
| **Track** | Open Innovation |
| **Team lead** | Aditya (`@aditya55-tech`) |
| **Team repository** | https://github.com/aditya55-tech/syntax-nova-scheme-navigator |
| **Ideathon presentation** | https://drive.google.com/drive/folders/1uKVdCzdH3nwCcxpkxJXI0_etVoKwh_T1?usp=sharing |

| Member | GitHub handle |
|---|---|
| Aditya (lead) | `@aditya55-tech` |
| Shubhra Bharti | `@shubhrab29` |

## Overview

**The problem:** Families who qualify for government welfare schemes often never claim them. There are thousands of central and state schemes, each with its own eligibility rules, mostly written in English or formal Hindi. Even registering is hard: e-Shram has over 31 crore registrations, but its 20 linked schemes sit across 11 ministries, and over 80% of registrations needed assisted help at common service centres, which often charge ₹20 to ₹30 for a free service. Documents are the most common reason applications stall.

**Who the users are:** Low-income families in Navi Mumbai and nearby Raigad villages who speak Marathi or Hindi and use WhatsApp: small farmers, informal workers, homemakers and first-generation students. A second user is the volunteer (NSS student or NGO worker) who reviews and approves what the agent prepares.

**Why it matters:** Portals like myScheme list schemes, and chatbots like Jugalbandi answer questions, but nobody does the last mile. Our agent asks a few questions by voice, finds every scheme the family qualifies for with the exact rule and source, collects documents, pre-fills the forms and follows up, with a human approving every outbound action.

## Project details

**Tech stack:** Python; the ArQ Builder Kit's MCP starter (LangGraph agent plus a FastMCP tool server); Ollama (`llama3.1:8b`) for development; a NEAR AI Cloud TEE-hosted model with tool calling for demos and the pilot (our candidate is `z-ai/glm-5.3-flash`; the final choice must pass the attestation check in month 3); Docker containers as the sandbox for our Python tools, with a small egress proxy that only lets approved sites through; [NEAR AI's verifier](https://github.com/nearai/nearai-cloud-verifier) (`py/model_verifier.py`) for the attestation check; WhatsApp Cloud API (Meta test number in development, our own registered number for the pilot; Telegram as the backup channel); Bhashini for speech-to-text, text-to-speech and translation (Sarvam as fallback); SQLite for scheme rules, masked profiles and the audit log; API Setu DigiLocker sandbox; Tesseract OCR; pypdf for form filling; Streamlit for the volunteer dashboard.

**Architecture:**

```
Citizen (WhatsApp voice/text)
   │
   ▼
Channel layer: WhatsApp webhook (Telegram as backup) + Bhashini speech/translation
   │  nothing goes to Bhashini or the model until the user consents; Aadhaar numbers are masked here
   │
   ▼
Agent (LangGraph, max 15 steps, 3 retries per tool)
LLM: Ollama in dev / NEAR AI TEE model for demos and pilot
   │  tool calls (MCP; network access is set per tool, see the sandbox table below)
   ├──► check_eligibility   rules engine over scheme JSON rules (deterministic, not the LLM)
   ├──► fill_form           pre-filled PDF forms + submission pack (Docker, no network)
   ├──► read_document_photo photo OCR + mismatch checks (Docker, no network)
   ├──► pull_digilocker     DigiLocker sandbox pull (Docker, approved domains only)
   └──► schedule_reminder   deadlines, renewals, grievance drafts
   │
   ├──► Data store: masked profiles, consent records, scheme rules + sources, audit log
   └──► Volunteer dashboard (Streamlit): every reminder and submission pack waits for approval; /pause off switch
```

The LLM only asks questions and explains results. Eligibility is decided by tested rules code, and every result cites the official source.

**Sandbox:** Each tool below runs in its own Docker container and gets only the network access it needs. The bot talks to a container through its standard input and output, so a tool with no network can still do its job.

| Tool | Added in | Network access |
|---|---|---|
| Test tool that opens a web page | Month 3 | Approved sites only, through the egress proxy |
| `fill_form` | Month 4 | None (`--network none`) |
| `read_document_photo` (OCR) | Month 5 | None (`--network none`) |
| `pull_digilocker` | Month 5 | Approved API Setu / DigiLocker sandbox domains only, through the egress proxy |

A container with network access has no direct route to the internet; its only way out is the proxy, which refuses any site that is not on the list. When a site is blocked, the tool returns a `blocked` result and our code ends that turn with a fixed message naming the site. The LLM is not called again for that turn, so it cannot make up an answer.

**Hosting:** The hosted bot runs on a small Linux virtual machine that we control, not on an app platform that may not let an app start containers. The bot starts the same containers there as on our laptops, using rootless Docker so that the bot does not need root access to the machine. The pilot bot runs on it too, so we pick the provider and prove that a tool container starts on it before the pilot in month 4. In month 5 we open it to the mentor and rerun the sandbox tests there.

**Data and tools:** Scheme rules come from official guideline PDFs and myScheme pages, stored with source URL and last-verified date. For each scheme we record two separate things: **who can get it** (the eligibility rules) and **what they need before the money arrives**. PM-KISAN is an example: it is for farmer families who own cultivable land, but the money goes to an Aadhaar-linked bank account. A missing Aadhaar link never makes a family "not eligible"; it appears as a step to finish first. Tools: `check_eligibility`, `fill_form`, `read_document_photo`, `pull_digilocker`, `schedule_reminder`.

**Questions we ask:** Up to 8 questions to find schemes. If a matched scheme needs it, we also ask "Do you have an Aadhaar card?" and "Is your bank account linked to Aadhaar?"; these do not count towards the 8. Once the user picks a scheme with a form, we ask for the other details that form needs, such as father's or husband's name, address and nominee; these do not count either. A box on a form is left blank only if it is private (Aadhaar number, bank account number, PAN) or the user does not know the answer. Every blank box is clearly marked with the reason, "fill in yourself" or "not known". The Aadhaar box is always left blank and marked.

**Personal data is involved** (age, income band, caste category, and the details a form needs, such as name, address and nominee). Until the month 4 pilot we use only synthetic profiles and dummy or sandbox documents. In the pilot, the only LLM that sees personal data is a local model or a NEAR AI TEE-hosted one. **But the LLM is not the only service the data passes through**, and we tell families this before they share anything:

| Who receives data | What they receive | What we do about it |
|---|---|---|
| WhatsApp (Meta) | The user's phone number and everything sent in the chat, both ways: voice notes, text, photos, our replies and any filled form we send | Named in the consent message; we ask users not to send Aadhaar numbers |
| Telegram, only if we use the backup | The same as WhatsApp, with the Telegram account in place of the phone number | The consent message names Telegram instead of WhatsApp |
| Bhashini | The audio of each voice note, any text we need translated, and the text of replies we turn into speech, including a form summary read back by voice | Used only after consent; we do not send the phone number |
| Sarvam, only if Bhashini is down or not accurate enough | The same as Bhashini | Named in the consent message; we opt out of training on our data before using it, because its [privacy policy](https://www.sarvam.ai/privacy-policy) allows training unless you opt out |
| NEAR AI Cloud (TEE) | The text of the conversation and the profile, with Aadhaar numbers masked | Used only while the attestation check passes |
| Our server and its hosting provider | Masked profiles, consent records, filled forms and the audit log | Filled forms and documents are deleted 30 days after use |
| Our volunteers | The reminders and submission packs they approve | Only volunteers approved for the pilot can open the dashboard |

We will check how long Bhashini keeps audio and text before Gate 2 and add the answer here and to the consent message. If we cannot find out, the message will say so.

**Aadhaar:** We never ask for an Aadhaar number. By the time our code can mask one, it has already passed through WhatsApp and, for a voice note, Bhashini. So the first message tells people not to say or type it. If someone does anyway, we mask it to the last 4 digits before it reaches the LLM, our database or our logs. During the pilot we do not accept document photos from families: the bot does not open or save them and asks the user not to send them. Real families can send photos of Aadhaar cards only after we have agreed with our mentor how to protect them.

**Consent message:** This is the first thing the bot sends, in Hindi or Marathi, as text and as a pre-recorded voice clip, with YES and NO buttons. Until the user agrees, nothing they send goes to Bhashini or the LLM. The English draft is:

> Hello! I am an independent AI helper, not a government service. **Please do not say or type your Aadhaar number, bank account number, PIN or OTP here. I will never ask for them.**
>
> To find schemes for you, I will ask about things like your age, income and work. If you want help with a form, I will ask for the details it needs. This is where your information goes:
> - **WhatsApp** (owned by Meta) carries this chat, so it receives everything you send and everything I reply.
> - **Bhashini**, a Government of India language service, receives your voice notes to turn them into text, and my replies to turn them into speech. If it is not working, a company called **Sarvam** does this instead.
> - **NEAR AI** runs the AI model. It receives the text of our chat, inside protected hardware.
> - **Our team's server**, rented from a hosting company, stores your answers and forms. Our **volunteers** see what they need to check before it is sent.
>
> Send "delete my data" at any time and we will delete what we have stored. We cannot delete the copies held by WhatsApp, Bhashini or Sarvam. Do you agree? Tap YES or NO.

**Mockups (optional):** A WhatsApp chat: the user sends a voice note, sees the consent message and agrees, answers up to 8 short questions, and receives a ranked family plan with amounts and sources and a document checklist. They pick a scheme, answer the extra questions its form needs, and hear a summary of the pre-filled form read back by voice, including which boxes are left for them to fill in.

## Out of scope

- Submitting applications to live government portals on the user's behalf. We prepare a submission pack; a human submits.
- Asking for Aadhaar numbers, bank account numbers, OTPs, PINs, passwords or bank credentials, or handling any money.
- Accepting photos of real Aadhaar cards before we have agreed with our mentor how to protect them.
- Production DigiLocker access (sandbox only during the cohort).
- States other than Maharashtra (central schemes are covered) and languages beyond Marathi, Hindi and English.
- Legal advice or guaranteeing that a benefit will be approved.
- Presenting itself as an official government service. The bot always says it is an independent AI helper.

## Standard deliverables

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 0a | Licence | MIT, added in month 2 | `LICENSE` file present |
| 0b | Documentation | README with setup and run steps for Windows and macOS, including Ollama, Docker, `.env.example` and the WhatsApp test number, kept up to date as features are added | A mentor follows the README on a fresh laptop and chats with the agent |
| 0c | Testing guide | `pytest` tests for every MCP tool, the eligibility engine, the step limit and the sandbox, plus `TESTING.md`; new features get new tests | A mentor runs `pytest` and every test passes |
| 0d | Short write-up | A short monthly post in `docs/updates/` (also shared on LinkedIn): what we built and one thing we learned | Post linked in the delivery report |
| 0e | Decision notes | One note per significant choice in `docs/decisions/`, written by the team: what we chose, what we rejected, why, and the trade-off | Notes present in the repository |

## Deliverables by month

### Month 2: Core agent

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Eligibility interview | On the WhatsApp test number, a user answers by Hindi or Marathi voice note or text; the agent builds a profile in 8 questions or fewer. The first message says not to share an Aadhaar number. The two Aadhaar yes/no questions are asked only if a matched scheme needs them and do not count towards the 8 | Mentor sends a voice note; the profile is complete in 8 questions or fewer and shown in the log; the agent never asks for an Aadhaar number |
| 2 | Rules engine | 15 schemes encoded as JSON rules with source URL and last-verified date, with who can get it kept separate from what they need before the money arrives; matching is deterministic code, not the LLM. For each scheme, one of us writes the rule and the other works out the expected test answers from the official document, without seeing each other's work (or AI output based on it). If they differ, we go back to the document together and fix whichever is wrong. We swap roles between schemes | `pytest` on 50 synthetic profiles: at least 95% match the expected answers. A table in the repository shows, for each scheme, who wrote the rule, who wrote the expected answers, and any mismatch and how we resolved it |
| 3 | Family plan | A ranked list of matched schemes with benefit amount, the rule that matched, the source link, a document checklist and anything needed before the money arrives | Run on 3 personas the mentor gives; every scheme shows its rule and source; a landowning farmer without an Aadhaar-linked account still matches PM-KISAN, with the link shown as a step to finish |

### Month 3: Safe and private

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Private model | `LLM_BACKEND=nearai` switches to a NEAR AI TEE-hosted model with no code change. We check attestation with NEAR AI's verifier (`py/model_verifier.py`, pinned to a commit), run for the exact model we use. That script prints its results and can finish normally even when a check fails, so our code reads each result. The dashboard shows "verified" only if a model attestation came back and its nonce, signing key, Intel TDX quote, NVIDIA GPU and compose hash checks all pass. Otherwise it shows "not verified" and no user data is sent to the model | Run with the flag; the logs show the model name and each check's result. Tests show "not verified" when any one check fails and when no model attestation is returned |
| 2 | Consent and data minimising | The consent message above comes before any data is collected, and names WhatsApp, Bhashini (or Sarvam) and NEAR AI and what each one receives; it tells people not to share an Aadhaar number, and any number sent anyway is masked to the last 4 digits; "delete my data" works by voice or text | Before agreeing, send a message: a test shows nothing goes to Bhashini or the model. Send a made-up 12-digit Aadhaar number by text and by voice: logs, database and model input show it masked. Send "delete my data": the record is gone (a test proves it) |
| 3 | Loop limits and off switch | Max 15 steps and 3 retries per tool; on repeated failure the agent stops and alerts a volunteer; `/pause` stops all outbound actions | A planted failing tool stops within the limits and raises an alert; after `/pause` no message is sent |
| 4 | Sandboxed tools | Docker working with a small test tool that opens a web page, with a list of approved sites enforced by the egress proxy. When a site is blocked, our code stops the agent and says so | An approved site opens; any other site, including one reached by a redirect, is refused. A test with a fake model that tries to answer anyway proves that the user sees only the "site blocked" message |
| 5 | Human approval queue | Streamlit dashboard; no reminder or submission pack is sent without volunteer approval; every action is in the audit log | Trigger a reminder: it waits in the queue until approved, and the log records who approved it |

**Pilot preparation, started by month 3** (this depends on Meta, so we start early):

- **Real WhatsApp number:** Meta's test number can only message 5 phones, so we register our own number and submit its display name for review.
- **Meta's rules on AI chatbots:** Since 15 January 2026 the [WhatsApp Business Solution Terms](https://www.whatsapp.com/legal/business-solution-terms) bar AI providers from offering a general-purpose AI assistant on the platform. We think our bot fits, because it only helps with government schemes and refuses other topics, but Meta decides. We read the current terms, write down why we think we fit in a decision note, and go through it with our mentor before Gate 2.
- **Backup channel:** If the number or the rules are not settled by the Gate 2 check, we run the pilot on Telegram, which also supports voice notes, and the consent message names Telegram.

### Month 4: Real-world testing

<!-- Gate 2 safety check with our mentor before the pilot. -->

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Family pilot | After the Gate 2 safety check and with written consent, at least 10 families (we aim for 20 to 30) in Navi Mumbai or Raigad use the agent with NSS or NGO volunteers, on our own WhatsApp number or the Telegram backup. Families can fill in a form as part of the test | Testing report covering every session, with at least 10 families: what worked, what failed, and cost per task |
| 2 | Form pre-fill | A pre-filled PDF for 1 scheme and a submission pack, ready before the pilot starts and read back to the user by voice before volunteer approval. We plan to start with the PMSBY (accident insurance) enrolment form, because most adults with a bank account can use it. After the user picks the scheme, the agent asks for the other details the form needs. The form tool runs in Docker with no network access | Mentor runs a persona end to end and gets a correct PDF. Every box is either filled correctly or, if it is private or the user did not know the answer, left blank and clearly marked; the Aadhaar box is always blank and marked. A test shows the form tool cannot open any website |
| 3 | Top 3 fixes | Fix the three biggest problems the pilot found | Each fix is linked to its pilot finding; the original failing case now passes a test |

### Month 5: Improve and deploy

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Document agent | DigiLocker sandbox pull plus photo OCR for Aadhaar, income certificate and bank passbook, with name and date mismatch checks, on sandbox and dummy documents only. OCR and the DigiLocker pull are separate Docker tools: OCR has no network access, and the pull can reach approved domains only | Run on 5 sample document sets (sandbox and dummy); every planted mismatch is flagged. Tests show that the OCR tool cannot open any website and that the DigiLocker tool is refused any site not on its list |
| 2 | Follow-up agent | Deadline and renewal reminders, and a CPGRAMS grievance draft for a stalled application, all through the approval queue | With a fast-forwarded test clock, the reminder appears in the queue and a grievance draft is generated for a stalled case |
| 3 | More coverage | 30 schemes, with rules and expected answers still written by different people; pre-filled PDFs for 2 more schemes (3 in total); English added as a third language | `pytest` on 150 profiles at 97% or better; demo in English; a persona for each new form gives a correct PDF, where the only blank boxes are private or not known, and each one is clearly marked |
| 4 | Deployed | Hosted bot running on the TEE model, on a Linux virtual machine where it can start its Docker tools; the mentor can message it from their own phone | Mentor sends a message, completes the interview and gets a pre-filled form; the sandbox tests also pass on the hosted machine |

### Month 6: Final package and pitch (Gate 3)

No new features. We keep the standard deliverables up to date and complete the final evaluation package below.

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
