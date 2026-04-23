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
