# Equipment approval | Worked report

**Priority 1. The requester can miss a completed approval.** The detail page shows the decision, but the workflow gives a requester who has left the page no reason to return. The approver can finish while the requester still believes the request is pending.

**Missing specification, high confidence within the supplied rules.** [Source B](#source-register) describes an email to the approver only. An existing decision alert or another documented return trigger would overturn the finding. A requester who checks voluntarily can already see the status.

**Recommended decision.** Send the requester a private link after the decision commits. Give an admin responsibility for failed delivery. Keep the stored decision authoritative.

[Try the prompt](README.md#rehearse-a-workflow) | [Inspect the fictional source](skills/spiral-workflow-rehearsal/references/fictional-approval.md)

## Source register

This report expands the short prompt with the packaged example. All events are fictional. The review starts at submission and ends when the requester sees the decision or an admin takes responsibility for recovery.

| ID | Evidence | Boundary |
|---|---|---|
| A | [Permissions](skills/spiral-workflow-rehearsal/references/fictional-approval.md#synthetic-source-a-permissions) | Requester submits and reads their own detail. Only the assigned approver decides. Admin can reassign pending work and inspect failures. Requester cannot see the queue or admin log. |
| B | [Workflow](skills/spiral-workflow-rehearsal/references/fictional-approval.md#synthetic-source-b-workflow) | Submission emails the approver. Approval changes stored status. Detail displays status. Pending requests escalate after two business days. |
| C | [Prompt](README.md#rehearse-a-workflow) and scenario assumptions | Requester leaves. Assume the approver reads the email, approves and sees confirmation. For the counterexample assume no other alert or voluntary return. |

## Actor and event ledger

| Order | Actor | Visible evidence | Action, ownership and wait | Basis |
|---|---|---|---|---|
| 1 | Requester | Pending request | Submits and leaves. Waits for a decision. | A, B, C |
| 2 | Assigned approver | Assignment email and pending request | Owns the decision until deciding or reassignment. | A, B. Reading assumed in C. |
| 3 | Service | Approval commits | Stores approved status. No outgoing requester event specified. | B |
| 3 | Approver | Confirmation assumed | Decision work ends. Requester awareness unknown. | C |
| 3 | Requester | Last seen pending | No new evidence. Can learn the decision by reopening detail. | A, B, C |
| 4 | Admin | May inspect failures | Completed request falls outside pending escalation. No failed notice exists to inspect in this trace. | Inference from A, B, C |

**Counterexample.** Submit, leave, approve, never reopen. The stored status changes while the requester's last known status stays pending. The two-day escalation cannot resolve this case because approval ended the pending state.

**Priority 2. The escalation deadline is ambiguous.** B specifies business days without a calendar. A Friday submission before a Monday holiday can yield different deadlines. This is a missing specification with high confidence in B alone. A governing calendar, time zone and cutoff rule would resolve it. Ask the workflow owner to identify them before implementing the timer.

## Proposed handoff

On commit, the service sends the requester one inbox notice with request ID, decision and a link that checks current permissions. Exclude internal notes. Target delivery within five minutes. Track failures by request and decision version. At fifteen minutes after commit, assign unresolved delivery failures to an admin for retry through the service. Retry authority requires product approval. The admin cannot change the decision through retry.

Delivery alone cannot establish reading. No acknowledgment is proposed because the sources assign no further action to the requester. If a later step depends on receipt, define its owner and deadline first.

## Proposed acceptance checks

These checks have not been executed. Timing targets are proposals.

| Given | When | Then |
|---|---|---|
| Requester has left | Approval commits normally | Within five minutes their inbox shows one notice. Opening it shows the current decision without internal notes. |
| Delivery fails | Fifteen minutes pass without recovery | Admin sees the request ID, recipient and failure. Authorized retry leaves the decision unchanged. |
| The same event arrives twice | Service processes both copies | Only one notice exists for that decision version. |
| Admin reassigns pending work | Former approver submits a late decision | Commit is rejected. The new assignment remains pending and no decision notice is sent. |
| A delayed pending message arrives | Requester follows its link after approval | Detail shows approved status with no obsolete action. |
| Another requester obtains the link | They open it | Access is denied without exposing request details. |
| Monday is an agreed holiday and Friday is day zero | The request remains pending through Wednesday's agreed cutoff | Admin sees the escalation on Wednesday, counting Tuesday and Wednesday. |

**Open decisions for the product owner.** Confirm the business calendar and cutoff, delivery targets, admin retry access, fallback channel, and whether rejection or cancellation needs the same notice.
