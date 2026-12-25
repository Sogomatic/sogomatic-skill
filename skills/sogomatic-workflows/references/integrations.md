# Integrations

An integration is a webhook on a step: when the step is sent, its data goes to an
https address, such as Make, n8n, or the customer's own system. Use it to open a
CRM record, add a row to a spreadsheet, or start another automation.

Look for a built-in way first. Emails, SMS, reminders and PDFs don't need one.

## Setup

`create_webhook` with `stepId`, `name`, `url` and `sendPdf`. **Confirm the address
with the user**: personal answers leave Sogomatic.

| Property | Advice |
|---|---|
| `name` | What it does: "New lead to CRM" |
| `fieldsToInclude` | Send only what the other system needs. Left out, **every** answer so far is sent |
| `filesToInclude` | Names of `File` fields |
| `headers` | For a secret key that the receiver checks. Don't repeat its value in the chat |
| `method` | `post` (default), `put`, `patch` |
| `maxRetries` | 1-5, default 3 |

## What is sent

- **JSON**, with the field names as keys, and `submissionId`:

```json
{ "submissionId": "665f1c2ab7e4d3a1f0c9b812", "employee_name": "Dana Levi", "total": "12500.5" }
```

- **`multipart/form-data`** instead, when a PDF or files are included. The PDF is
  in `pdf`, and each file is under its field's name.

All values are text. Numbers aren't formatted, and a `Checkbox` with several
choices is `a,b`. Repeated fields arrive as `item`, `item_2`, `item_3`.

## Good practice

- Put it on the step where the data is final. For approvals, that is the approval
  step, not the request.
- It runs on **every** way out of the step, including a decline. Send the
  `decision` field too, and let the receiver check it.
- Every step with data to send needs its own webhook.
- The receiver may get the same submission twice. Use `submissionId` to recognize
  it.
- `filesToInclude` matches names that **contain** the text: `invoice` also sends
  `invoice_old`. Give File fields names that aren't part of each other.
- Renaming a field changes the key that the other system expects.
- Avoid a field named `submissionId` or `pdf`.
- The receiver should answer quickly and do long work afterwards.
