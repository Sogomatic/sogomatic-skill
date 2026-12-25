# Emails, SMS and reminders

## Which messages take HTML

| Message | Set in | HTML |
|---|---|---|
| Email with a link to a step | Rule, `kind: "email"` | **Yes** |
| Final email | `flowEndingEmailsConfig` of the flow | **Yes** |
| Reminder of an emailed step | `add_step_reminder` | **Yes** |
| Decline email | Rule, `kind: "decline"` | No, tags are shown as text |
| SMS | Rule, `kind: "sms_only"` | No |
| Reminder of an SMS step | `add_step_reminder` | No |
| `email` rule with `phoneNumbers` | Rule | **No**: the same text goes to both |

So don't add `phoneNumbers` to an `email` rule with styled content: the person
gets an SMS full of tags. Choose email with HTML, or SMS with short text. If the
user insists on both, write plain text without tags.

## What Sogomatic adds

- **Step email and its reminders:** a button to the step and a footer. Don't add
  your own link or button. The button's text is always Hebrew ("לשלב הבא"), also
  in English flows, so tell the user if their recipients don't read Hebrew.
- **Final email:** a footer, the filled PDF, and all uploaded files. No button.
- **SMS:** the link, at the end. Write `[link-next-step]` to put it elsewhere.
- The sender's name is the account's name in emails, and the account's
  `smsSenderName` in SMS.

## Writing an email

The content is centered unless you say otherwise, so set the direction and
alignment in a wrapper.

```html
<div dir="rtl" style="text-align:right;max-width:560px;margin:0 auto;font-family:Arial,sans-serif;font-size:15px;line-height:1.7;color:#333;">
  <h2 style="margin:0 0 12px;font-size:20px;color:#1a4f8b;">בקשת רכש ממתינה לאישורך</h2>
  <p style="margin:0 0 16px;">שלום, [employee_name] הגיש/ה בקשת רכש חדשה:</p>
  <table style="width:100%;border-collapse:collapse;margin-bottom:16px;">
    <tr>
      <td style="padding:8px;border:1px solid #e5e5e5;background:#f7f9fc;">פריט</td>
      <td style="padding:8px;border:1px solid #e5e5e5;">[item]</td>
    </tr>
    <tr>
      <td style="padding:8px;border:1px solid #e5e5e5;background:#f7f9fc;">סכום</td>
      <td style="padding:8px;border:1px solid #e5e5e5;"><strong>[total|currency:2]</strong></td>
    </tr>
  </table>
  <p style="margin:0;">לצפייה בפרטים ולאישור יש ללחוץ על הכפתור:</p>
</div>
```

- **Subject:** specific, with a placeholder: `בקשת רכש של [employee_name] - [total|currency]`.
  No HTML.
- Say who is asking, for what, and what the reader should do. Include enough to
  decide how urgent it is.
- Use inline styles and simple tables. Email apps drop `<style>` blocks, flexbox
  and scripts.
- Spacing between paragraphs is off by default: set `margin` on every `<p>`.
- Images need public https links. Many apps hide images at first, so never put
  important text in one.
- Leave ID numbers, bank details and medical information out of emails.
- `attachPdf: true` attaches the PDF as filled so far.

**SMS:** one or two sentences with the sender's identity and the action. "שלום
[employee_name], מחכה לך טופס לחתימה מחברת דוגמה:". The number must be Israeli.

**Decline:** a respectful plain text with the reason: "הבקשה לא אושרה. סיבה:
[rejection_reason]". The reason must be a required field, or people see the
placeholder.

## Final email

`flowEndingEmailsConfig` in `create_flow` or `update_flow`: `emails`, `subject`
and `content`. Recipients can be field names. It is sent when the flow ends, even
if there is no PDF.

It is **also sent after a decline**, besides the decline notice. In a flow that
can be declined, word it so that it fits both ("The request was handled. The
decision: [decision]"), or send it only to the office.

## Reminders

**Where to put them:** on the step **whose rule sends the message**. If "Request"
emails the manager a link to "Approval", the reminder goes on "Request", using
its `stepId`. A reminder on "Approval" would remind whoever gets the message
that "Approval" sends.

They start when the message is sent, go to the same recipients with the same
link, and stop when the person sends the step. Steps that the same person
continues to directly have no reminders.

| Property | Meaning |
|---|---|
| `repeat` | How many times, 1-100 |
| `intervalMinutes` | Time between them. A day is 1440 |
| `skipDays` | Days without reminders, 0 = Sunday. In Israel usually `[5, 6]` |
| `subject`, `content` | Leave out to repeat the original message |

Several reminders on one step run one after another: the second starts counting
after the last of the first. That makes an escalation:

1. After a day, twice, friendly: `repeat: 2, intervalMinutes: 1440`
2. Then every two days, three times, firmer: `repeat: 3, intervalMinutes: 2880`

Suggested starting points: an internal approval, daily up to 3 times; a customer's
signature, every 2 days up to 3 times. Stay below about 5 in total. Changes apply
to messages sent from then on; reminders already scheduled stay as they were.
