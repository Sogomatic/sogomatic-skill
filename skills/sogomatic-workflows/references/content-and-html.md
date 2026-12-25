# Content fields, placeholders and HTML

## Content fields

A `Content` field shows HTML inside a step. It asks nothing. Put the HTML in
`config.content`; the `label` is required but isn't shown to the person.

Use one:
- at the top of a step, to say what it is for;
- as a title before each group of fields, in steps with more than about six;
- next to a hard question, to explain it or show an example;
- before a decision, as a **summary** of what was filled in earlier. An
  approver should see everything they need without opening another system;
- as a notice that appears only in some cases, with `dependOn`.

Keep it short. Long legal text belongs in a `TermsAndConditions` field, which
opens it in a window with an approval button.

## Placeholders

`[field_name]` is replaced with that field's answer. The name must match
exactly, including capitals and spaces.

| Where | Which answers |
|---|---|
| Content field | Earlier steps, and the current step as it is being filled in |
| Email and SMS of a rule, decline, final email | All answers so far |
| Reminder | All answers so far |
| Welcome and ending page | Earlier steps only |

They don't work in labels, button texts or `TermsAndConditions`.

Every step also saves when it was sent, under the step's name. For a step named
`Request`: `[Request-completion-date]`, `[Request-completion-time]` and
`[Request-completion-date-time]`.

**Missing answers.** A placeholder without an answer stays as written, so
people would see `[notes]`. For optional fields:
- in a step, put that line in its own Content field with `dependOn` `exists`.
  Do this for every placeholder of an answer in the **same** step, which is
  empty until the person fills it in. For an earlier step's answer, see
  [fields.md](fields.md#using-an-answer-from-an-earlier-step);
- in a message, leave it out, make the field required, or give it a
  `defaultValue`.

Files and signatures have no text to show, so don't use them as placeholders.

## Formatting numbers

Add a format after a `|`:

| Placeholder | Answer | Shown as |
|---|---|---|
| `[total]` | 12500.5 | 12500.5 |
| `[total\|number]` | 12500.5 | 12,501 |
| `[total\|number:2]` | 12500.5 | 12,500.50 |
| `[total\|currency]` | 12500 | 12,500 ₪ |
| `[total\|currency:2]` | 12500.5 | 12,500.50 ₪ |

(The `\|` in this table is only an escape: write a plain `|`.)

- Without a number of decimals the amount is **rounded to a whole number**. Use
  `:2` where agorot or cents matter.
- `currency` is always the shekel. For another currency write
  `$[total|number:2]`.
- Answers that aren't numbers, and unknown formats, show the plain answer.
- Don't format years, ID numbers, phone numbers or order numbers.
- It works wherever placeholders do: Content fields, emails, SMS, reminders,
  and welcome and ending pages. It changes only what is shown; the saved
  answer, the PDF and the webhook get the plain number.

## Writing the HTML

- Use **inline styles**. Page HTML is cleaned of scripts, and headings and
  lists have no style of their own in a form, so `<h2>` without a style looks
  like plain text.
- Wrap everything in one `<div>` with `dir` and `text-align`.
- Use one accent color in the whole flow, the account's button color.
- Keep text at 14-16px, and dark gray instead of light gray.
- Forms are often filled in on a phone: no fixed widths over 300px and no
  side-by-side columns of text.
- Images need a public https address and an `alt`.

### Title with an introduction

```html
<div dir="rtl" style="text-align:right;line-height:1.6;color:#333;">
  <h2 style="margin:0 0 6px;font-size:22px;font-weight:bold;color:#1a4f8b;">בקשת רכש</h2>
  <p style="margin:0;font-size:16px;">ממלאים את פרטי הרכישה והבקשה עוברת לאישור המנהל. זמן מילוי: כ-3 דקות.</p>
</div>
```

### Section title

```html
<div dir="rtl" style="text-align:right;margin-top:16px;padding-bottom:6px;border-bottom:2px solid #1a4f8b;font-size:18px;font-weight:bold;color:#1a4f8b;">פרטי הספק</div>
```

### Notice

```html
<div dir="rtl" style="text-align:right;padding:12px 16px;border-right:4px solid #e0a100;background:#fff8e5;color:#5c4400;line-height:1.6;">
  <strong>שימו לב:</strong> לרכישה מעל 5,000 ₪ יש לצרף הצעת מחיר.
</div>
```

For English use `dir="ltr"`, `text-align:left` and `border-left`.

### Summary table

Works in Content fields and in emails.

```html
<table dir="rtl" style="width:100%;border-collapse:collapse;font-size:15px;text-align:right;color:#333;">
  <tr>
    <td style="padding:10px;border-bottom:1px solid #e5e5e5;color:#666;">מבקש</td>
    <td style="padding:10px;border-bottom:1px solid #e5e5e5;font-weight:bold;">[employee_name]</td>
  </tr>
  <tr>
    <td style="padding:10px;border-bottom:1px solid #e5e5e5;color:#666;">סכום</td>
    <td style="padding:10px;border-bottom:1px solid #e5e5e5;font-weight:bold;">[total|currency:2]</td>
  </tr>
</table>
```
