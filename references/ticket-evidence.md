# Read the evidence behind the ticket

Build a short timeline when the customer and the account record appear to disagree. Compare the event, object, account, and observation time before drawing a conclusion.

| Record | What it establishes | What still needs evidence |
|---|---|---|
| An email service accepted a message | A particular outbound message reached the service | Delivery to the inbox or access by the recipient |
| A job finished | A run reached its final state | Whether its output covers the requested inputs |
| A renewal was canceled | The recorded subscription will follow its cancellation terms | Whether an already issued charge was refunded |

Use the customer's own report for what they saw. A click followed by an error is sufficient evidence of a failed experience. The error code, request timestamp, or matching account event can help locate the cause.

Before asking for more information, look for it in the existing thread. Ask only for a detail that separates two plausible next actions. When the deciding evidence lives in internal logs, put that check in the team's handoff.
