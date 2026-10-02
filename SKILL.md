---
name: ai-agent-skill-customer-support
description: Triage customer requests, troubleshoot reported problems, explain product and policy decisions, draft replies, and prepare escalations or follow-ups from the available case evidence.
---

# Customer support

Identify the customer's desired outcome, current impact, and previous attempts before choosing a response. Use their words for what they observed. Match events, product behavior, and policy to the relevant account, plan, product version, and time.

## Route the case

- **Usage question.** Identify the feature and starting state. Give the shortest procedure that reaches the requested outcome. Include what success looks like and any prerequisite that explains why a control might be missing.
- **Unexpected behavior.** Establish the last successful step, expected result, and observed result. Prefer a low-effort check that separates plausible causes. If internal logs contain the answer, direct the check to the team that owns them.
- **Account or policy request.** Look up the applicable rule and verify eligibility against the facts available. Explain the concrete effect and timing. A request to draft a response provides no evidence that a credit, cancellation, or other change has already occurred.
- **Potential incident or escalation.** Check the extent of impact, correlate timestamps when available, and apply the team's existing priority criteria. Prepare a [handoff](references/team-handoff.md) with the smallest decision needed to unblock the customer.
- **Follow-up or closure.** Compare the observed outcome to the customer's original goal. Record what worked, outstanding dependencies, and any owner or deadline actually established in the case.

## Communicate the outcome

Use the [ticket-reply guide](references/ticket-replies.md) to turn the investigation into a customer message. Lead with the answer or the next useful action. Give information at the reader's level of product knowledge and limit account details to what the audience needs. Separate a confirmed fix, a workaround, and a pending investigation when those have different implications for the customer.
