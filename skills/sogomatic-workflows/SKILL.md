---
name: sogomatic-workflows
description: Build, improve and review workflows (flows) in Sogomatic - digital forms with steps, approvals, emails, SMS, reminders, lists, PDFs and webhooks. Use whenever the user wants to create or change a Sogomatic flow, form, step, field, rule, reminder, list or webhook, asks for a digital form or approval process while the Sogomatic connector is available, or asks why a flow looks plain or behaves unexpectedly.
---

# Building Sogomatic workflows

Sogomatic turns a paper form or an office process into an online flow. People
open a link, fill in a step, and the flow decides what happens next: another
step, a link sent to a manager, a decline, a filled PDF, a call to another
system.

A flow that only collects answers is half done. Aim for one that explains
itself, looks like the customer's own, asks only what is relevant, and follows
up when somebody doesn't answer.

## The parts

| Part | What it is |
|---|---|
| Account | The customer. Its name is the subdomain: `https://<account>.sogomatic.com` |
| Workspace | A group of flows and lists, often a department |
| Flow | One process, with a public link |
| Step | One page, filled in by one person at one time |
| Field | A question, or something shown or calculated on the page |
| Next-step rule | What happens after a step: continue, email, SMS, decline or redirect |
| Depend on | Shows a field only when other answers match |
| Reminder | Repeats the message to a person who hasn't filled in their step |
| List | A table that feeds dropdowns and automatic values |
| PDF | A document filled from the answers |
| Integration | A webhook that sends a step's answers to another system |
| Submission | One run of the flow, with all its answers |

Answers belong to the submission and are identified by **field name**. The name
connects everything: placeholders, conditions, PDF fields and webhooks.

## Main rules

1. **Brand it first.** Check that the account has its own logo, images and
   button color, and give every step its own button texts. The defaults are
   "Submit" and "Continue", in English. See [branding.md](references/branding.md).
2. **Use HTML in emails.** Style the content of step emails, email reminders and
   the final email. Exceptions, which show tags as text: decline emails and any
   text that is also sent by SMS. See [messages.md](references/messages.md).
3. **Explain with Content fields.** Open each step with a short styled
   introduction, separate long steps into titled sections, and show summaries
   before a decision. See [content-and-html.md](references/content-and-html.md).
4. **Format numbers.** Write `[total|currency]` or `[total|number:2]`, not
   `[total]`, wherever people read an amount.
5. **Ask only what is relevant.** Hide fields with depend on, and skip whole
   steps with rules. See [fields.md](references/fields.md) and
   [routing.md](references/routing.md).
6. **Use the exact field type.** Mobile, Email, PersonalID, Date and Number
   validate the answer; Text doesn't. Use a list for options that change or are
   many. See [lists.md](references/lists.md).
7. **Follow up.** Add reminders whenever a step waits for another person.
8. **Write in the user's language.** For Hebrew, set `style.direction: "rtl"`
   on every field and `dir="rtl"` in all HTML. The default is `ltr`, and the
   first field's direction sets the whole page's.

## Build order

1. **Understand the process.** Who fills in what, in which order, who approves,
   what happens on refusal, who gets the result, and which document or system
   it ends in. Ask only what you can't reasonably decide; propose the rest.
2. **Look around.** `whoami`, `list_workspaces`, `list_flows` (is there one to
   duplicate?), `list_lists`, and `get_site_settings` for the branding.
3. **Settle the workspace.** If the user hasn't said which workspace the flow
   belongs to, show them the names from `list_workspaces` and ask. Don't guess
   from the names or take the first one: the workspace decides which Managers
   can see and edit the flow. If there is only one, use it and say so.
4. **Show a short plan** of the workspace, steps, main fields, routes and
   messages, and get the user's agreement before building anything large.
5. **Create the lists**, because fields refer to their ids.
6. **Create the flow**, then archive it with `archive_flow` while you work: a
   new flow is live immediately.
7. **Create the PDF** if there is one, so that field names can match it.
8. **Create all the steps**, in order, before any rules: rules refer to step ids.
9. **Set each step's texts** with `update_step`: buttons, welcome, ending page.
10. **Create the fields** of each step, in order.
11. **Add rules, reminders and webhooks.**
12. **Check everything** with the list below, then `publish_flow`.
13. **Give the user the links** (see [below](#links-to-give-the-user)) and ask
    them to send a real test through every route. A test sends real messages, so
    use the user's own email and phone.

[example.md](references/example.md) goes through these calls for a purchase
request.

## Links to give the user

Always finish with full, clickable links, each with a few words on what it is
for. `<account>` is the `accountName` from `whoami`.

| Link | Address | Give it |
|---|---|---|
| The form, to share and test | `https://<account>.sogomatic.com/flows/submit/<slug>` | Always |
| The flow's editor | `https://<account>.sogomatic.com/flows/<flowId>` | Always |
| Submissions | `https://<account>.sogomatic.com/flows/<flowId>/reports` | Always |
| A list the flow uses | `https://<account>.sogomatic.com/lists/<listId>` | When you created or used one |
| PDF preview | From `create_flow_pdf` or `get_flow_pdf` | When there is a PDF. Valid for 15 minutes |
| Settings | `https://<account>.sogomatic.com/settings` | When branding is missing |

Take the `slug` and ids from `get_flow`; don't build the slug from the name. Say
that only the form link is public: the others need a login. If the flow is still
archived, say that the form link won't open until it is published. After
changing an existing flow, give the form and editor links again.

## Naming

- **Fields:** short, stable and meaningful, such as `employee_name`. Don't use
  `.` `,` `[` `]` or `|`, which break lists of names, placeholders or PDFs.
  Don't end a name with `_2`, `_3`: repeated fields get those names.
- Keep names unique, except when you repeat an earlier answer on purpose
  (see [fields.md](references/fields.md#using-an-answer-from-an-earlier-step)).
- Rename early. A rename doesn't update the placeholders, conditions, PDF
  fields or webhooks that use the old name.
- **Labels:** what the person reads. A clear question, no internal terms.
- **Steps:** name them after the person or stage, such as "Manager approval".
- **Flows:** the name the flow is created with becomes its public link, in
  lowercase with dashes. Renaming doesn't change the link, so choose well.

## Easy to get wrong

- **A branch doesn't end by itself.** A step without a matching rule continues
  to the next step in order, even one that belongs to another branch.
- **Reminders go on the step before the wait**, the one whose rule sends the
  message, not on the step the person still has to fill in.
- **Depend on and Calc see only the current step.** Conditions of next-step
  rules see all the answers so far.
- **An empty answer leaves its placeholder visible**, as `[notes]`.
- **Welcome and ending pages must be switched on** with `isWelcomePageActive`
  and `isEndingPageActive`, besides having text.
- **The final email is also sent when a flow is declined.**
- **Site settings affect the whole account.** Get approval before changing them.

## What the tools can't do

Tell the user when something needs the app, `https://<account>.sogomatic.com`:

- Steps that several people fill in at the same time (parallel steps). If you
  see `parallelSteps` in an existing rule, don't replace it with
  `update_step_rule`: that would remove it.
- PDFSignBuilder and PDFReviewer settings, and creating a payment gateway.
- Deleting flows and lists.
- Uploading a file from the user's device, in most AI apps.

Tools can be missing from a connection, or need a permission. The tool's own
description says so; pass on what it says and don't guess.

## Before you delete or replace

Say what will be lost and ask. This goes for deleting steps, fields, rules and
webhooks, for replacing a PDF or an image, and for `update_list` with rows,
which replaces the whole table. Be careful with a live flow: people may be in
the middle of it. Work on a copy (`duplicate_flow`) for large changes, and
remember that the copy has no PDF, webhooks or reminders.

## Final checklist

Read the flow back with `get_flow` and `get_step`, and confirm:

**Look**
- [ ] The account has a logo, a thank-you image and its own button color
- [ ] Every step has its own `submitButtonText`, and `welcomePageButtonText` if
      it has a welcome page
- [ ] The first step explains what the form is for and how long it takes
- [ ] Every place where a person's part ends has an ending page
- [ ] Direction is right in every field and every piece of HTML

**Fields**
- [ ] Types validate what they can, and what must be answered is required
- [ ] Optional details appear only when relevant
- [ ] Every `[placeholder]` matches a field name exactly
- [ ] Amounts use `|currency` or `|number`

**Logic**
- [ ] Follow each route from start to end, including refusal
- [ ] The last step of each branch goes where it should
- [ ] The fallback rule, without conditions, is last

**Messages**
- [ ] Emails are HTML; SMS and declines are plain text
- [ ] Every step that waits for someone has reminders
- [ ] Somebody gets the result

**Connections**
- [ ] `check_flow_pdf` finds no PDF field that nothing fills
- [ ] The user confirmed each webhook address
- [ ] The flow is published
- [ ] The user got the links to the form, the editor and the submissions
