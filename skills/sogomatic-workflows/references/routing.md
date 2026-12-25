# Next-step rules

Rules belong to a step and decide what happens after it is sent. They are
checked in order, and the first one whose conditions all hold is used. When none
does, the next step in order follows, and after the last step the flow ends.

## Destinations

| `kind` | What happens | Use for |
|---|---|---|
| `step` | The same person continues to a chosen step | Branches |
| `email` | A link to the step is emailed | Handing over to someone else |
| `sms_only` | A link to the step is sent by SMS | People in the field, customers |
| `decline` | The flow ends as declined, and a notice is emailed | Refusal |
| `redirect` | The flow ends and a web page opens | Going on to another site or flow |

Recipients can be addresses, or names of fields that hold one, such as
`["manager_email"]`. A `CSVValue` field that finds the manager's email in a list
works well. Phone numbers work the same way.

For what to write in messages, see [messages.md](messages.md).

## Conditions

```json
{ "key": "amount", "operation": "Greater Than", "value": "5000" }
```

- Operations: `Equal`, `Less Than`, `Greater Than`, `Less Than Or Equal To`,
  `Greater Than Or Equal To`. All but `Equal` are for numbers, not dates.
- `key` can be a field of any step so far.
- If `value` is the name of a field, that field's answer is used.
- All the conditions of a rule must hold. For "or", add a rule for each case.
- There is no "not equal". Put a rule for the special case first, then a rule
  without conditions for everything else.
- An empty answer matches nothing, so make the fields you route by required.

**Order:** specific rules first, the rule without conditions last. Anything
after a rule without conditions is never reached. Rules are added at the end, so
to insert one in the middle, delete and add again those that follow it.

## Branches

Steps have one order, and a branch is only a jump inside it:

```
1 Request  ->  2 Equipment details  |  3 Travel details  ->  4 Approval
```

Step 1 needs a rule to 2 and a rule to 3. Step 2 needs a **rule to 4**: without
it, the person continues to step 3, the other branch. Step 3 continues to 4 by
itself.

For every step ask: "if no rule matches, is the next step in order the right
one?" If not, add a rule without conditions.

A flow ends after the last step in order, or by `decline` or `redirect`. When
only some cases need another stage, put the optional stage last and end the
others with a `redirect`, or bring all the branches to one short closing step.

## Approval

The most common pattern:

1. **Request.** A rule without conditions, `kind: "email"`, to the approval
   step, with the manager as recipient.
2. **Approval.** A Content field with a summary, a required `Radio` named
   `decision` (`approved` / `rejected`), and a required `Textarea` for the reason
   with `dependOn` `decision eq rejected`.
3. **Rules of the approval step:**
   - `decision Equal rejected`: `decline`, to the requester's email.
   - No conditions: on to the next step, or no rule if it is the last.

More than one level: add a rule before the general one, such as "`amount`
Greater Than 5000: email to the finance manager's step". Put the finance step
right after the manager's, and remember that smaller amounts must jump over it
or end.

A decline ends the submission for good. To let the requester **fix** a request,
use an `email` rule back to a step they can fill in again.

## Redirect

`redirect` needs a full address with https. `redirectParameters` adds the
answers of the named fields to it, which can fill fields in advance in another
Sogomatic flow. Addresses are kept in browser histories, so don't add ID numbers
or other personal details.
