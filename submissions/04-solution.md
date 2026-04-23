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
