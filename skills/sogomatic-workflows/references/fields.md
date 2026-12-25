# Fields

Create them with `create_fields`, up to 50 in a call, in the order they should
appear. `update_field` replaces `options`, `dependOn` and `config` as a whole,
so send the full value.

## Basic types

| Type | Use for | Notes |
|---|---|---|
| `Text` | Names, short answers | `config`: `minLength`, `maxLength`, `pattern` |
| `Textarea` | Long answers | |
| `Number` | Amounts, quantities | `config`: `minValue`, `maxValue`, see below |
| `Date`, `Time`, `DateAndTime` | | |
| `Email` | Email address | Validated. Can be used as a recipient |
| `Mobile` | Mobile phone | Validated as **Israeli**; for others use `Text` with a `pattern` |
| `PersonalID` | Israeli ID number | The check digit is validated |
| `Radio` | One of up to about 5 options | All options visible |
| `Select` | One of about 6-20 options | |
| `Checkbox` | Several options, or one confirmation | |
| `File` | One attachment, up to 15 MB | PDF, images, Word, Excel, text |
| `Signature` | Drawn signature | Fills a PDF signature field of the same name |

Good habits:
- Give every validated field an `error` that says how to fix it: "Enter 9
  digits, including the check digit".
- Put short related fields side by side with `style.width` `50%`. The widths in
  a row should add up to 100%.
- Option `value`s are what conditions compare and webhooks send. Keep them
  short and stable, and change only the `label` when rewording. In a
  `Checkbox`, values can't contain commas or be part of one another (`home`,
  `homework`).
- `Number` limits are applied while typing: with `minValue` 100, typing "2"
  turns into 100. Set `maxValue` freely, but avoid a `minValue` above 9.
  A limit of 0 is ignored. Explain limits in the label or in a Content field.
- Use `inputMode` `Readonly` to show a value that can't be edited, and `Hidden`
  for technical values.
- A link can fill fields in advance: `...?employee_id=1234`. A `Hidden` field
  with a value from the link is a good way to know where a form was opened
  from. People can change the link, so don't rely on it for anything sensitive.

## Special types

| Type | What it does | `config` |
|---|---|---|
| `Content` | Shows HTML | `content` |
| `TermsAndConditions` | Checkbox that opens a text to approve | `content` (HTML) |
| `DynamicDropdown` | Searchable dropdown from a list | `listId`, `column`, `filterFieldId` |
| `CSVValue` | Value looked up in a list, not edited | `listId`, `column`, `filterFieldId` |
| `Calc` | Result of two fields | `fields` (exactly 2 names), `operation` |
| `TotalTime` | Time between two times or dates | `fields`: start, end |
| `Repeater` | Lets the person add another set of fields | `fields`: names to repeat |
| `FieldValue` | Shows the answer of another field in the same step | `fieldValueName` |
| `Payment` | Payment page inside the form | `paymentGatewayId`, `approvedText` |
| `PDFReviewer` | Shows a PDF to review in the form | Set up in the app |
| `PDFSignBuilder` | The person places signatures on an uploaded PDF | Set up in the app |

`DynamicDropdown` and `CSVValue` are explained in [lists.md](lists.md).

**Calc.** Takes two fields of the **same step**. For more, chain them:
`net` = `price` x `quantity`, then `total` = `net` + `delivery`, where `net` can
be `Hidden`. To multiply by a fixed number, such as VAT, use a hidden `Number`
field with a `defaultValue` of `1.18`. Adding two texts joins them with a space,
which makes a full name. It isn't rounded, so show it again with
`[total|currency:2]` in a Content field and make the Calc itself `Hidden`.

**TotalTime.** Shows days, hours and minutes in English, and saves the answer in
**milliseconds**. Don't use it as a placeholder or in a PDF.

**Repeater.** For a number of items that isn't known: children, products, trips.
Put it right after the fields it repeats, in the same step. The copies are named
`item_2`, `item_3`, and so on; the first set keeps the plain names, and the
Repeater's own answer is the number of sets **added**. A PDF needs fields with
those names for as many sets as it should show. `Calc` doesn't add up the sets.

**Payment.** Can't be in the first step, and hides the step's send button until
it is paid, so give it a step of its own. The payment gateway must already exist
in the account. Payments depend on the provider's setup: before relying on one,
have the user open the payment step in a test and see the payment page.

## Showing fields conditionally (depend on)

`dependOn` is a list of conditions, and **all** must hold for the field to show.
A hidden field isn't required and its answer is removed.

```json
[
  { "field": "purchase_type", "operation": "eq", "right": { "type": "value", "value": "equipment" } },
  { "field": "amount", "operation": "gt", "right": { "type": "value", "value": "5000" } }
]
```

| Operation | `right` |
|---|---|
| `eq`, `neq` | `value`, or `field` to compare with another field |
| `gt`, `gte`, `lt`, `lte` | Same. Numbers only, so they don't work on dates |
| `in`, `not_in` | `values`, a list |
| `exists`, `not_exists` | None |

- **Or:** use `in` for several values of one field. There is no "or" between
  different fields.
- It sees fields of the **current step** only. A condition on an earlier step's
  answer never holds and the field stays hidden.
- With an empty answer `neq` doesn't hold, but `not_in` does.
- A `Checkbox` answer is all the chosen values joined with commas (`a,b`), so
  `eq` works only when exactly one is chosen. Use `Radio` or `Select` for the
  answer that other fields depend on.
- Repeat the condition on everything that belongs together, such as a section
  title and its fields.
- If most of a step depends on one answer, make it a separate step and use a
  rule.

## Using an answer from an earlier step

- **To show it:** a Content field with a placeholder.
- **To route by it:** nothing special; rules see all the answers.
- **To calculate, filter or depend on it:** add a field with the **same name and
  type** to the later step, `Hidden` or `Readonly`. It is filled with the
  earlier answer. If it is editable, the new answer replaces the earlier one.
