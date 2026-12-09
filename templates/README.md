# Workflow templates

## Approve requests on WhatsApp with auto-approval, one reminder and a safe default

File: [`whatsapp-approval-gate.json`](whatsapp-approval-gate.json)

Another system sends a request to the workflow's webhook. A small amount is approved at
once and you get an FYI on WhatsApp. A larger amount comes to your WhatsApp as a question
with **Approve** and **Reject** buttons. With no answer you get one reminder. With still no
answer the request is rejected. The webhook always replies with the same JSON shape.

Tested with `n8n-nodes-pingwa` 0.1.8 on n8n 3.5.5.

### Import

1. Install `n8n-nodes-pingwa` from the nodes panel.
2. In n8n, open a new workflow, open the **...** menu and pick **Import from File**. Select
   `whatsapp-approval-gate.json`.
3. Create a **Pingwa API** credential and select it in the four Pingwa nodes. To get a
   key, open <https://pingwa.dev/join/n8n> on your phone and send the prefilled
   `join n8n` message.
4. Change the values in the **Settings** node:
   - `autoApproveBelow`: amounts below this are approved by rule. 0 asks about every request.
   - `askTimeoutSeconds`: how long the question waits (at most 90).
   - `reminderTimeoutSeconds`: how long the reminder waits (at most 90).
   - `currency`: shown in the messages.
5. Activate the workflow.

### Request

`POST` to the production URL of the **Receive approval request** node:

```json
{"id": "R-1001", "title": "Refund order 1001", "amount": 250, "requester": "Ana"}
```

`id` and `title` are required. `amount` must be a number or a numeric string.
`requester` is optional.

### Response

Status 200, on every path:

```json
{"id": "R-1001", "decision": "approved", "decidedBy": "approver", "answeredAfterReminder": false}
```

Status 400 for a bad request. No WhatsApp message is sent:

```json
{"error": "invalid_request", "message": "Missing or invalid fields: id, amount", "fields": ["id", "amount"]}
```

### Branches

| Case | WhatsApp messages | `decision` | `decidedBy` | `answeredAfterReminder` |
|---|---|---|---|---|
| Missing `id` or `title`, or `amount` not a number | none (400 reply) | | | |
| `amount` below `autoApproveBelow` | one FYI | `approved` | `rule` | `false` |
| Approve tapped | the question | `approved` | `approver` | `false` |
| Reject tapped, or any other reply | the question | `rejected` | `approver` | `false` |
| No answer, then an answer to the reminder | the question and the reminder | as tapped | `approver` | `true` |
| No answer to both | the question, the reminder and an expiry notice | `rejected` | `timeout` | `false` |

A typed `Approve`, `Reject`, `1` or `2` counts the same as a tap.

### Limits

- pingwa messages only the account owner and members who joined the owner's pingwa team.
  It cannot message any other number.
- pingwa waits at most 90 seconds for each answer. The caller must keep the request open
  for both questions.
- The Ask operation has no idempotency key. If the same `id` arrives twice, the question
  goes out twice. The FYI and the expiry notice use the `id` as idempotency key, so a
  repeat of the same request does not send them again for 24 hours. A repeat with the same
  `id` but other content fails on the FYI.
