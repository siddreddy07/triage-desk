# Tarnfield Triage Desk: Build Plan

> **Instructions to the coding agent (read first)**
> - You are helping one developer build this in 3 days. Deadline: about 2:25 pm IST on 2 Jan 2027 (clock started 30 Dec 2026, 2:25 pm IST). Aim to submit by noon on 2 Jan.
> - Work step by step. Finish and check one step before the next.
> - **Do not pick any technology yourself.** This plan names none on purpose. Before you use any language, framework, database, AI model or provider, hosting, library, login method, file-reading tool, or anything similar, ask the developer which one they want. Ask one small question at a time and wait for the answer. Offer 2 or 3 options with one line on the trade-off, and put your recommendation first.
> - Ask before anything that costs money, needs an API key, or creates an account.
> - Everything shipped must be something the developer can explain in the video. Keep it simple and explain what you did in plain words after each step.
> - Never invent facts about the client. Where the brief is silent, write it as an assumption (see Section 9).
> - The developer will paste test results and screenshots back to you. Keep a running `README.md` as you go.

---

## 1. What this is

A hiring challenge from the company Lyzr. The developer gets a client brief, builds a working product for that client in 3 days, and presents it. The work belongs to the developer.

**The client (fictional):** Tarnfield Commercial Insurance. It sells property and general liability insurance to mid-sized US businesses through independent brokers.

**Who we present to:** the Chief Underwriting Officer, the Compliance lead, and two Underwriters. The client contact is Dana Whitfield, Head of Underwriting Operations.

**How they will judge it:**
1. How well we understood the users.
2. What the agents actually do.
3. Quality of the build.
4. The presentation.
5. What we chose to finish (finishing less, well, beats finishing more, badly).

## 2. The client's problem, in plain words

- Brokers email about **1,200 new submissions a month** to a shared inbox.
- A submission is usually an application form, a schedule of locations and values, claims history and a covering note, sent as PDFs and spreadsheets.
- **Nine underwriting assistants** read each one, type the details into the policy system, check it against the appetite guide (the rulebook of what the company will insure), and email the broker for anything missing.
- **One of 14 underwriters** then decides: quote (give a price), decline, or refer (pass to someone with higher authority).
- The first response takes **3 working days on average**. Brokers send the same business to several insurers, so being slow loses deals.

## 3. What we must build

1. **Agents that prepare each submission for an underwriter's decision.** They do the first read. They never decide.
2. **A product that the assistants and underwriters would use every day**, working alongside the existing policy system (not replacing it).
3. **A person makes every decision** to quote, decline or refer. The system recommends and the person decides.
4. **A record for any submission** of: the information used, the recommendation, who decided, and why. Regulators and internal audit ask for this.

## 4. What we must hand in

1. A **live link** the client can open and use.
2. The **code in a GitHub repository**, with a README that lists all assumptions.
3. A **video of up to 10 minutes**, presenting to the client.

Rules from the brief:
- We create our own sample submissions and stand-ins for the client's systems.
- **The agents must be real** (real AI processing of real documents, not hard-coded fake outputs).
- Any tools are allowed, but the developer must be able to explain everything shipped.

## 5. Users and what each needs

| User | What they do today | What they need from us |
|---|---|---|
| Underwriting assistant (9) | Read documents, key data in, check the rulebook, chase brokers | A ready-filled, checked file; a draft broker email for missing items; a clear queue |
| Underwriter (14) | Decide quote, decline or refer | A short summary, the recommendation with evidence, and one-click access to the source documents |
| Compliance lead | Answers to regulators and audit | A complete, tamper-evident record of any case |
| Chief Underwriting Officer | Runs the function | Faster first response, workload visibility, proof that humans stay in control |

## 6. The product: "Triage Desk"

### 6.1 The agents (each must do real work)
1. **Intake agent:** reads the broker email and its attachments and sorts them (application, location schedule, claims history, covering note).
2. **Extraction agent:** pulls structured details (the insured business, type of business, locations and values, claims). Each field shows where it came from (document and page or cell) and a confidence level.
3. **Completeness agent:** compares the file with a required-documents checklist and drafts the broker's "missing items" email. A person approves it before anything is sent.
4. **Appetite agent:** checks the file against the appetite guide and cites the exact rule used. Hard numeric limits are checked by ordinary fixed rules, and the AI only interprets the written wording.
5. **Recommendation agent:** suggests quote, decline or refer with reasons, sets a priority, and suggests the right underwriter based on the authority matrix and workload.

Rules for all agents:
- Low confidence or conflicting information is **flagged for a person**, never guessed.
- Nothing is ever auto-declined, auto-quoted or auto-sent.
- Every agent output is saved with what it was given.

### 6.2 The screens
1. **Assistant inbox:** a queue of submissions with a timer showing how long each has waited, plus status.
2. **Submission view:** documents on one side, extracted details on the other, agent flags, missing items, and the draft broker email.
3. **Underwriter decision screen:** the recommendation and evidence, with buttons for quote, decline, refer. A typed reason is required. Overriding the agent also requires a reason.
4. **Audit view:** a timeline for any submission showing everything used, every recommendation, every human action and when, with an export for a regulator.
5. **Overview for managers:** waiting times, the number of cases per underwriter, how often humans agree or override the agents.

### 6.3 The audit record (important to Compliance)
For every submission, keep an append-only log. Each entry records: what happened, who or which agent did it, when, the inputs used (or a fingerprint of them), the output, and the version of the agent settings. Entries must never be edited after the fact. Show the Compliance lead how to answer "what was known, what was recommended, who decided, and why" in under a minute.

### 6.4 Stand-ins we create (fictional, clearly labelled)
- A fake shared inbox that holds the incoming broker emails.
- A fake policy system the product reads from and writes decisions to.
- An appetite guide (the rulebook), written by us.
- An authority matrix (who can approve what size of risk).
- About 20 sample submissions, mixed in quality: some complete and clean, some missing items, some outside appetite, some conflicting or messy, some in awkward formats. We know the correct answers for each one.

### 6.5 Proof it works (the test set)
Using the sample submissions with known correct answers, measure and show: how accurately details are extracted, how often missing items are caught, how often the appetite check matches the correct answer, and where it fails. Be honest about failures. Underwriters trust numbers more than demos.

### 6.6 Business case
A small calculator showing time saved and faster first response. Every number is an assumption and must be labelled as one. Make the inputs adjustable.

## 7. Build steps (do in order; confirm each with the developer)

Every step begins with: ask the developer about any choice involved, wait for an answer, then do the work, then show how to check it.

**Step 0: Decisions with the developer (no code yet)**
Ask, one at a time, about everything needed to start: the language and tools they prefer, which AI model and provider to use, where it will be hosted, how data will be stored, how users sign in, how files will be read, and the repository name. Record every answer in the README under "Decisions".

**Step 1: Write the fictional company material**
Appetite guide, authority matrix, required-documents checklist, and the role list. Keep them realistic but short. Save them as clearly labelled sample files.

**Step 2: Create the sample submissions and answer key**
About 20 submissions with covering emails and attachments in the mixed formats described. Write an answer key for each (the correct details, missing items, appetite result, and expected recommendation). Show the developer a few for approval.

**Step 3: Skeleton and live link**
Project set up, a basic page live on the internet, and the repository connected. Prove the deployment path works early.

**Step 4: The pipeline for one submission**
Make the five agents work end to end on one sample submission, saving every output. Show the developer the result and fix problems before scaling.

**Step 5: Run all samples and score them**
Run all sample submissions through the pipeline and compare with the answer key. Show the scores and the worst failures. Improve the weakest agent.

**Step 6: Assistant inbox and submission view**
The queue, the side-by-side view, flags, and the broker email draft with an approve button (no real sending unless the developer decides otherwise).

**Step 7: Underwriter decision screen and routing**
Recommendation display, required reasons, override handling, and suggested underwriter.

**Step 8: Audit trail and audit view**
Append-only log across every step above, a timeline view, and an export.

**Step 9: Manager overview and business case calculator**
Keep these simple. Cut first if time is short.

**Step 10: Roles and access**
Different views for assistant, underwriter and compliance. Ask the developer how sign-in should work.

**Step 11: Polish and honesty pass**
Handle errors and empty states, check the live link from a clean browser, write the README (what it does, how to run it, decisions, **assumptions**, what was left out and why).

**Step 12: Video script and recording checklist**
See Section 8.

## 8. The 10-minute video outline

1. **(1 min)** The client's problem in their own numbers: 1,200 a month, 3 days, brokers shop around.
2. **(4 min)** One live submission: email arrives, agents read it, missing items found, appetite checked, recommendation shown, an underwriter decides with a reason.
3. **(2 min)** The audit trail for the Compliance lead: "what was known, what was recommended, who decided, why".
4. **(2 min)** The test results, honest failures, and how a person stays in control.
5. **(1 min)** What was deliberately left out and what comes next.

## 9. Assumptions to write in the README

Mark each of these clearly as an assumption, and let the developer adjust them:
- Size and format of typical submissions.
- Minutes of assistant and underwriter time per submission.
- Appetite rules, limits and authority levels (all invented for the demo).
- Which documents count as required.
- How the product connects to the policy system (a stand-in is used).
- Working hours and what counts as the first response.

## 10. Priorities if time runs short

**Must finish:** the five agents working for real, the human decision screen with required reasons, the audit trail, the test results, the live link, the repository with README, the video.

**Cut first, in this order:** the manager overview, the business case calculator, polish on roles and access, extra document types, real email sending.

## 11. Checklist before submitting

- [ ] Live link opens from a clean browser and a first-time user can try it.
- [ ] Repository is up to date and the README lists the decisions and assumptions.
- [ ] No secret keys or private data in the repository.
- [ ] At least a few sample submissions can be run live without errors.
- [ ] Every decision in the product needs a person and a typed reason.
- [ ] The audit view works for at least one full case.
- [ ] Test results are shown honestly, including failures.
- [ ] Video is under 10 minutes and has been watched once through.
- [ ] Submitted before the deadline (target: noon on 2 Jan 2027 IST).