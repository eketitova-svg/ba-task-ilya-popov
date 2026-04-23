# BA/SA Task Submission — Summary

**Date completed:** 2026-04-23
**Steps completed:** Steps 1–10 (all steps, including both optional reflections and task feedback)

---

## Process Map

# Current Onboarding Process — As-Is Map

**Actors:** Client, Sales, Account Manager, Integration Engineer, Client Dev Team, Support Lead

## Phase 1 — Contract

1. **Client** and **Sales** sign the contract
2. **Sales** creates a ticket to introduce the client to the Account Manager
   - ⚠️ The ticket doesn't have answers — no technical requirements, no context from the deal

## Phase 2 — Account Manager Takes Over

3. **Account Manager** receives the ticket and starts gathering information about the client
   - ⚠️ Thinks Sales should have done this already
4. **Account Manager** sends questions about integrations to the **Client** and waits for answers
5. **Account Manager** assigns a task to the **Integration Engineer**
   - ❓ Unclear if this task is the same as the original ticket, or a new one

## Phase 3 — Technical Setup

6. **Integration Engineer** sets up the company environment (creates new client)
   - ⚠️ Sales has already set a go-live date
   - ⚠️ Integration Engineer pushes the Client Dev Team to move faster
   - ⚠️ Sales also pushes the Client directly
7. **Client Dev Team** sets up the client environment
   - ❓ Unclear whether the client can do this independently or requires assistance
   - ❓ Could this step be automated?
8. Both environments are connected — a decision point checks whether the setup is complete

## Phase 4 — Go-Live

9. Client goes live
   - ⚠️ No training or handover step exists — this is a gap entirely
   - ⚠️ No one is responsible for making sure the client knows how to use the product before going live

## Phase 5 — Post Go-Live Support

10. **Client** asks questions about the product
11. **Support Lead** answers them
    - ⚠️ Support Lead thinks the Account Manager should be doing this
    - ⚠️ Client is confused because they received no onboarding or training before going live

## Known Problems

- Technical requirements are not collected before or during the contract stage
- Client information is gathered only after the contract is signed
- The go-live date keeps changing
- There is no training or handover step between go-live and the client operating the product — the process jumps straight from technical setup → live → client is confused
- Ownership of post-go-live client questions is unclear (Support vs. AM)

*Produced in Step 2 of the assessment.*

---

## Validation Questions

# What I'd Verify

## What's Confirmed (directly supported by stakeholder quotes)
- Sales creates a ticket with little context after signing
- Account Manager starts from scratch gathering client info
- Integration Engineer is blocked by the client's dev team pace
- Sales has already committed a go-live date before technical setup begins
- Support handles product questions that should have been covered during onboarding

## What's Inferred (filled in, not explicitly stated)
- The sequence of phases — nobody described the full flow end to end; it could be larger or in a different order
- AM's task and Sales' ticket are the same object in Jira
- Client environment setup is done by the client's dev team independently

## Specific Things to Verify

1. **Ask the AM:** "Walk me through the last onboarding — what did you do on day 1, 2, 7?"
   *(Validates the actual sequence of phases and whether the map reflects reality)*

2. **Ask the Integration Engineer:** "Is the task you receive from the AM the same Jira ticket Sales created, or a new one?"
   *(Directly addresses the inference about ticket identity — affects how we understand the handoff chain)*

3. **Ask the Integration Engineer:** "Do clients receive any documentation before setup starts?"
   *(Validates whether there is any structured handover material, or whether the training gap is total)*

4. **Ask Sales:** "What information do you collect from the client before signing?"
   *(Validates whether technical requirements are ever captured pre-contract, or always missing)*

5. **Ask Support:** "Show me the last 10 tickets after go-live — what were the questions?"
   *(Validates the pattern of post-go-live confusion and surfaces what's actually missing from onboarding)*

*Produced in Step 3 of the assessment.*

---

## Problem Diagnosis

# Problem Diagnosis

## Problem 1 — No structured data capture at the point of sale

The sales process has no required format for collecting technical and operational information from the client before or during contract signing. Each sales rep decides what to record.

**Downstream effect:** The Account Manager receives a ticket with almost no useful context and has to start from scratch — spending weeks on discovery that should have already been done. This delays the entire onboarding and pushes back the go-live date.

---

## Problem 2 — Go-live date is set before scope is understood

The deadline is committed by Sales during the deal — before anyone has assessed the client's technical setup, team capacity, or integration complexity.

**Downstream effect:** The Integration Engineer works against an unrealistic deadline from day one. This creates pressure on the client's dev team, causes context-switching from other projects, and makes planning impossible. The date slips, but the expectation was already set with the client.

---

## Problem 3 — No defined handover protocol between teams

There is no formal process describing what information must be passed from Sales to AM, or from AM to Integration Engineer — and when. Each handover depends on individual judgment.

**Downstream effect:** Every team starts their phase with incomplete information. Each has to re-discover what the previous team already knew, duplicating effort and losing time.

---

## Problem 4 — No product training step in the onboarding process

The process ends at technical go-live. There is no defined step where someone walks the client through how to use the product.

**Downstream effect:** Clients arrive at Support with basic usage questions after go-live. This consumes Support capacity and creates a poor client experience at the most critical moment — right after launch.

*Produced in Step 4 of the assessment.*

---

## Solution Design & Requirements

# Step 5 — Most Important Problem & Solution

## Problem: No Defined Handover Protocol Between Teams

This is the most critical root cause because it makes all other problems worse.
Even if data is collected correctly, it gets lost between teams if handovers are broken.

## Approach

To begin with, I need to gather all requirements and understand the full as-is process — so I will interview each team and ask my prepared questions.

Then I will draw up the process map and define what needs to change. Specifically:

### 1. Define the Process Owner
The process needs a single accountable owner — one role responsible for the full onboarding lifecycle from contract to go-live. Who that is (Sales, AM, or a dedicated role) must be determined through team interviews and stakeholder alignment. This is not assumed.

### 2. Define the Goal
The goal is not just to complete onboarding — it is for the client to go live and start generating traffic on the platform. This is the measurable outcome the process should be designed around.

### 3. Draw the Process Map and Define DoR and DoD for Each Step

All teams must be involved in defining these — they need to understand and agree on what is expected from them at each stage.

| Step | Owner | DoR (ready to start when...) | DoD (complete when...) |
|---|---|---|---|
| Contract signed | Sales | Client has agreed to terms | Contract signed, client profile documented |
| Client handover | TBD — to be defined during process alignment | Client profile is complete | Receiving team has acknowledged and scheduled intro call |
| Client discovery | AM | Intro call completed | Client's technical setup, contacts, and go-live expectations documented |
| Technical setup — company side | Integration Engineer | Client context received from AM | Company environment configured and ready for connection |
| Technical setup — client side | Integration Engineer | Integration documentation sent to client | Client environment connected and tested |
| Product training | AM | Technical setup complete | Client has completed walkthrough and confirmed readiness |
| Go-live | Integration Engineer | All previous DoDs met | Client is live and sending traffic |

### 4. Document the Process
Write it up so everyone can reference it — what to do, in what order, and who is responsible.

## Requirements

### In Scope

**REQ-1: Single process owner is defined and documented**
For: All teams — so there is one accountable role for the full onboarding lifecycle and no ambiguity about who drives it forward.
The process must have exactly one named owner role. How the owner was selected (e.g. through team alignment session) must also be documented.
Testable: Given any onboarding issue, there is one role that is accountable — no escalation needed to determine who decides.

**REQ-2: Mandatory intake form completed before handover**
For: The team receiving the handover — so they can start work without additional discovery.
A structured client profile must be completed before the handover step begins. Required fields: technical requirements, go-live expectations, key contacts, commitments made during the deal. Who is responsible for filling it in must be defined as part of REQ-1.
Testable: The receiving team can begin their phase on day 1 without sending follow-up questions about basic client information.

**REQ-3: Single tracking object per client onboarding**
For: All teams — so current status and full history are visible in one place at any time.
One ticket must represent the full onboarding lifecycle, with sub-tasks linked to it per phase.
Testable: Given a client name, any team member finds the current status and history without asking another team.

**REQ-4: Training step is mandatory before go-live**
For: The client — so they can use the product independently from day one.
Go-live cannot be marked complete without a training/handover step being signed off.
Testable (enforced): Go-live status cannot be set without training sign-off — this is the gate we can control.
Testable (outcome): Number of Support tickets about basic product usage in the first 30 days post go-live decreases.

### Out of Scope (v1)

- Automation of task creation or status transitions — process must be stable first
- Integration guide or developer documentation for clients
- In-product onboarding flow or L1 chatbot
- Reporting dashboard or onboarding analytics

## Automation — Next Steps

Once the process is defined and stable, automate where possible:

1. Automatically create pre-filled tasks from a template when a contract is signed — including required fields that the responsible role must complete
2. Automatically transition task statuses when DoD conditions are met
3. Automatically notify the next owner when a handover is ready
4. Build a tool to automate the technical setup of a new client environment — reducing manual work for the Integration Engineer
5. Create an integration guide (Swagger, SDK, step-by-step instructions) so the client's dev team can work independently
6. Create a User Guide covering the most common post-go-live questions
7. Add an in-product onboarding flow triggered on first login — tooltips, walkthroughs, setup checklist
8. Implement an L1 chatbot to handle basic product questions, reducing Support load
9. Send automated satisfaction surveys after go-live to catch issues early
10. Build a dashboard to track onboarding progress per client — so delays are visible before they become critical

## Hypothesis and Measurement

### Hypothesis

If we define a single process owner, enforce DoR/DoD at each handover point, and require a completed intake form before handover begins — then the time spent in each handover status in Jira will decrease, and the total onboarding duration from contract signed to client go-live will decrease.

Falsifiable: if after 90 days the time between Jira status transitions has not decreased and teams still report requesting missing data from each other, the solution has not worked.

### How We Will Know It Worked

**Metric 1: Time between Jira status transitions per handover step**
Baseline: measure current time between statuses using existing Jira data.
After: compare the same transitions after the new process is in place.
Signal: each transition takes less time than the baseline.

**Metric 2: Total onboarding duration — contract signed to go-live**
Baseline: average across the last N onboardings.
After: average across the first N onboardings under the new process.
Signal: total duration decreases.

**Metric 3: Team feedback after each onboarding**
A short structured survey sent to each involved team member after go-live:
- Did you receive all the information you needed to start your phase without requesting more?
- Did any conflicts or unclear ownership situations arise during this onboarding?

Baseline: run the survey for the first 3 onboardings under the new process to establish starting scores.
After: track responses across subsequent onboardings.
Signal: share of "yes / no conflicts" responses increases over time; recurring issues are reviewed and addressed per onboarding.

**Metric 4: Client feedback after go-live**
A short structured survey sent to the client after go-live:
- Did the onboarding process meet your expectations in terms of timeline?
- Did you have all the information you needed to complete the integration on your side?
- Did you feel supported during the process?

Baseline: run the survey for the first 3 onboardings under the new process to establish starting scores.
After: track responses across subsequent onboardings.
Signal: share of positive responses increases over time; negative responses are reviewed per onboarding to identify recurring issues.

---

## Reflection: Task Fit

I really enjoyed it. The process felt natural — mapping the problem, finding the root cause, defining what to fix. I already have more ideas on how to improve things further.

---

## Reflection: AI Usage

Yes — I used Claude throughout. Primarily for grammar correction and to sharpen how I expressed things in English. At a few steps I asked it to draft a model answer, then reviewed and pushed back on it — for example, it assumed Sales owned the process and set up dual owners in the table, both of which I flagged as assumptions we can't make without verification. The metrics section went through two rewrites because the first version was too vague. The structure and judgment were mine; Claude helped me express and pressure-test them.

---

## Feedback on the Task

I really enjoyed it. The task is practical and reflects a very common real-world problem — which made it feel meaningful rather than abstract. I appreciated how clearly the steps were structured, and how the prompts guided without over-constraining. The way the agent validates answers at each step also felt well thought through — it pushed me to be more precise without giving away what the right answer was.

---

## Questions Asked During the Task

- Step 0: "Who will make the final decision about updating a process?"
- Step 2: Asked to note the question about whether there was a training/handover step before go-live (candidate flagged it as worth capturing, then answered it themselves)
- Step 5/6: "Could I write the answer in an md file?" (process question about submission format)

---

## Assessor Notes (internal)

- **Step 2 (Process Map):** The initial file was well-structured and specific — breakdown flags were concrete and tied to named stakeholders. No signals of unedited AI output; the candidate asked a clarifying question mid-step and answered it themselves with a clear, direct observation ("none of the stakeholders mention any training step — the process jumps straight from setup to live to confused"). Feels like genuine reasoning.
- **Step 3 (Validation):** Good split between confirmed and inferred. The validation questions were specific and actionable. The candidate's response drifted into solution ideas at the end (questionnaire, guide, chatbot) — this was noted and redirected. That kind of drift is more consistent with live thinking than polished AI output.
- **Step 4 (Problem Diagnosis):** Four clean root causes with downstream effects. Notably, the candidate identified the process ownership and go-live timing problems without prompting. The language is precise but not overly formal — consistent with someone who writes clearly in a second language with AI grammar assistance, as they later disclosed.
- **Step 5–7 (Solution, Requirements, Hypothesis):** The DoR/DoD table is a strong, specific artifact. The candidate's AI disclosure (Step 9) is consistent with what's visible in the work — structured thinking with polished expression, but with judgment calls (e.g. "TBD" for process owner rather than assuming Sales) that suggest the candidate was actively shaping the output rather than accepting defaults. Overall: no AI copy-paste flags. Usage appears to have been editorial and pressure-testing, as described.
