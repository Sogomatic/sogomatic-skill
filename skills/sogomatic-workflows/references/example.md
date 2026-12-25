# Example: purchase request

An employee asks to buy something, their manager approves or refuses, and
procurement orders it. The example is in Hebrew; field names stay in English.

```
Request --email--> Manager approval --approved, email--> Procurement --> end
                                    --rejected--> decline, notice to employee
```

It uses a list, automatic values, a calculation, conditional fields, summaries,
HTML emails, reminders and a webhook. `<...>` stands for an id from an earlier
answer. Before it: `whoami`, `list_workspaces` and `get_site_settings`, then ask
which workspace the flow belongs to, and agree on the plan and on anything
missing in the branding.

## 1. List

`create_list`

```json
{
  "workspaceId": "<WORKSPACE_ID>",
  "name": "עובדים",
  "columns": ["name", "email", "manager_email"],
  "rows": [
    { "name": "דנה לוי", "email": "dana@example.com", "manager_email": "manager1@example.com" },
    { "name": "יואב כהן", "email": "yoav@example.com", "manager_email": "manager2@example.com" }
  ]
}
```

## 2. Flow

`create_flow`

```json
{
  "workspaceId": "<WORKSPACE_ID>",
  "name": "purchase request",
  "flowEndingEmailsConfig": {
    "emails": ["office@example.com"],
    "subject": "בקשת רכש של [employee_name] הסתיימה",
    "content": "<div dir=\"rtl\" style=\"text-align:right;font-family:Arial,sans-serif;font-size:15px;line-height:1.7;color:#333;\"><h2 style=\"margin:0 0 12px;font-size:20px;color:#1a4f8b;\">הטיפול בבקשת הרכש הסתיים</h2><p style=\"margin:0;\">פריט: <strong>[item]</strong><br>סכום: <strong>[total|currency:2]</strong></p></div>"
  }
}
```

This email is also sent after a refusal, so it doesn't say "approved" and uses
only answers that always exist.

`archive_flow`

```json
{ "flowId": "<FLOW_ID>" }
```

## 3. Steps

`create_step`

```json
{ "flowId": "<FLOW_ID>", "name": "Request" }
```

`create_step`

```json
{ "flowId": "<FLOW_ID>", "name": "Manager approval" }
```

`create_step`

```json
{ "flowId": "<FLOW_ID>", "name": "Procurement" }
```

Then the texts of each step. Each one ends a person's part, so each one has an
ending page:

`update_step`

```json
{
  "stepId": "<REQUEST_STEP_ID>",
  "submitButtonText": "שליחה לאישור מנהל",
  "endingPage": "<div dir=\"rtl\" style=\"text-align:center;line-height:1.7;color:#333;\"><h2 style=\"margin:0 0 8px;font-size:24px;font-weight:bold;color:#1a4f8b;\">הבקשה נשלחה</h2><p style=\"margin:0;font-size:16px;\">הבקשה הועברה לאישור המנהל. אם לא תאושר, תישלח אליך הודעה במייל.</p></div>",
  "isEndingPageActive": true
}
```

`update_step`

```json
{
  "stepId": "<APPROVAL_STEP_ID>",
  "submitButtonText": "שליחת ההחלטה",
  "endingPage": "<div dir=\"rtl\" style=\"text-align:center;line-height:1.7;color:#333;\"><h2 style=\"margin:0 0 8px;font-size:24px;font-weight:bold;color:#1a4f8b;\">תודה, ההחלטה נשמרה</h2><p style=\"margin:0;font-size:16px;\">אין צורך בפעולה נוספת.</p></div>",
  "isEndingPageActive": true
}
```

`update_step`

```json
{
  "stepId": "<PROCUREMENT_STEP_ID>",
  "submitButtonText": "סגירת הבקשה",
  "endingPage": "<div dir=\"rtl\" style=\"text-align:center;line-height:1.7;color:#333;\"><h2 style=\"margin:0 0 8px;font-size:24px;font-weight:bold;color:#1a4f8b;\">הבקשה נסגרה</h2><p style=\"margin:0;font-size:16px;\">סיכום הבקשה נשלח למשרד.</p></div>",
  "isEndingPageActive": true
}
```

## 4. Fields of "Request"

First the introduction and the dropdown, whose id the next fields need:

`create_fields`

```json
{
  "stepId": "<REQUEST_STEP_ID>",
  "fields": [
    {
      "name": "intro",
      "label": "פתיחה",
      "type": "Content",
      "style": { "direction": "rtl" },
      "config": {
        "content": "<div dir=\"rtl\" style=\"text-align:right;line-height:1.6;color:#333;\"><h2 style=\"margin:0 0 6px;font-size:22px;font-weight:bold;color:#1a4f8b;\">בקשת רכש</h2><p style=\"margin:0;font-size:16px;\">ממלאים את פרטי הרכישה והבקשה עוברת לאישור המנהל. זמן מילוי: כ-3 דקות.</p></div>"
      }
    },
    {
      "name": "employee_name",
      "label": "שם העובד/ת",
      "type": "DynamicDropdown",
      "required": true,
      "style": { "direction": "rtl" },
      "config": { "listId": "<LIST_ID>", "column": "name" }
    }
  ]
}
```

`create_fields`

```json
{
  "stepId": "<REQUEST_STEP_ID>",
  "fields": [
    {
      "name": "employee_email",
      "label": "מייל העובד/ת",
      "type": "CSVValue",
      "inputMode": "Hidden",
      "style": { "direction": "rtl" },
      "config": { "listId": "<LIST_ID>", "column": "email", "filterFieldId": "<EMPLOYEE_NAME_FIELD_ID>" }
    },
    {
      "name": "manager_email",
      "label": "מייל המנהל/ת",
      "type": "CSVValue",
      "inputMode": "Hidden",
      "style": { "direction": "rtl" },
      "config": { "listId": "<LIST_ID>", "column": "manager_email", "filterFieldId": "<EMPLOYEE_NAME_FIELD_ID>" }
    },
    {
      "name": "purchase_title",
      "label": "כותרת פרטי הרכישה",
      "type": "Content",
      "style": { "direction": "rtl" },
      "config": {
        "content": "<div dir=\"rtl\" style=\"text-align:right;margin-top:16px;padding-bottom:6px;border-bottom:2px solid #1a4f8b;font-size:18px;font-weight:bold;color:#1a4f8b;\">פרטי הרכישה</div>"
      }
    },
    {
      "name": "item",
      "label": "מה צריך לרכוש?",
      "type": "Text",
      "required": true,
      "style": { "direction": "rtl" },
      "config": { "maxLength": 150 }
    },
    {
      "name": "quantity",
      "label": "כמות",
      "type": "Number",
      "required": true,
      "style": { "direction": "rtl", "width": "50%" }
    },
    {
      "name": "unit_price",
      "label": "מחיר ליחידה כולל מע\"מ (₪)",
      "type": "Number",
      "required": true,
      "style": { "direction": "rtl", "width": "50%" }
    },
    {
      "name": "total",
      "label": "סה\"כ",
      "type": "Calc",
      "inputMode": "Hidden",
      "style": { "direction": "rtl" },
      "config": { "fields": ["quantity", "unit_price"], "operation": "Multiplication" }
    },
    {
      "name": "total_display",
      "label": "הצגת הסכום",
      "type": "Content",
      "style": { "direction": "rtl" },
      "dependOn": [{ "field": "total", "operation": "exists" }],
      "config": {
        "content": "<div dir=\"rtl\" style=\"text-align:right;padding:12px 16px;background:#eef4fb;font-size:17px;color:#1a4f8b;\">סה\"כ לתשלום: <strong>[total|currency:2]</strong></div>"
      }
    },
    {
      "name": "price_quote",
      "label": "הצעת מחיר (חובה מעל 5,000 ₪)",
      "type": "File",
      "required": true,
      "error": "יש לצרף הצעת מחיר לרכישה מעל 5,000 ₪",
      "style": { "direction": "rtl" },
      "dependOn": [
        { "field": "total", "operation": "gt", "right": { "type": "value", "value": "5000" } }
      ]
    }
  ]
}
```

The total is calculated in a hidden field and shown, formatted, by a Content
field that appears only once there is a total. Otherwise people would see the
placeholder itself.

## 5. Fields of the other steps

`create_fields`

```json
{
  "stepId": "<APPROVAL_STEP_ID>",
  "fields": [
    {
      "name": "approval_summary",
      "label": "סיכום הבקשה",
      "type": "Content",
      "style": { "direction": "rtl" },
      "config": {
        "content": "<div dir=\"rtl\" style=\"text-align:right;color:#333;\"><h2 style=\"margin:0 0 12px;font-size:22px;font-weight:bold;color:#1a4f8b;\">בקשת רכש לאישור</h2><table style=\"width:100%;border-collapse:collapse;font-size:15px;\"><tr><td style=\"padding:10px;border-bottom:1px solid #e5e5e5;color:#666;\">מבקש/ת</td><td style=\"padding:10px;border-bottom:1px solid #e5e5e5;font-weight:bold;\">[employee_name]</td></tr><tr><td style=\"padding:10px;border-bottom:1px solid #e5e5e5;color:#666;\">פריט</td><td style=\"padding:10px;border-bottom:1px solid #e5e5e5;font-weight:bold;\">[item]</td></tr><tr><td style=\"padding:10px;border-bottom:1px solid #e5e5e5;color:#666;\">כמות</td><td style=\"padding:10px;border-bottom:1px solid #e5e5e5;font-weight:bold;\">[quantity|number]</td></tr><tr><td style=\"padding:10px;border-bottom:1px solid #e5e5e5;color:#666;\">סה\"כ</td><td style=\"padding:10px;border-bottom:1px solid #e5e5e5;font-weight:bold;\">[total|currency:2]</td></tr></table></div>"
      }
    },
    {
      "name": "decision",
      "label": "החלטה",
      "type": "Radio",
      "required": true,
      "style": { "direction": "rtl" },
      "options": [
        { "label": "מאשר/ת", "value": "approved" },
        { "label": "לא מאשר/ת", "value": "rejected" }
      ]
    },
    {
      "name": "rejection_reason",
      "label": "סיבת הסירוב (תישלח לעובד/ת)",
      "type": "Textarea",
      "required": true,
      "style": { "direction": "rtl" },
      "dependOn": [
        { "field": "decision", "operation": "eq", "right": { "type": "value", "value": "rejected" } }
      ]
    }
  ]
}
```

`create_fields`

```json
{
  "stepId": "<PROCUREMENT_STEP_ID>",
  "fields": [
    {
      "name": "procurement_summary",
      "label": "סיכום לרכש",
      "type": "Content",
      "style": { "direction": "rtl" },
      "config": {
        "content": "<div dir=\"rtl\" style=\"text-align:right;line-height:1.7;color:#333;\"><h2 style=\"margin:0 0 6px;font-size:22px;font-weight:bold;color:#1a4f8b;\">ביצוע הזמנה</h2><p style=\"margin:0;font-size:16px;\">[item], כמות [quantity|number], סה\"כ <strong>[total|currency:2]</strong>. אושר בתאריך [Manager approval-completion-date].</p></div>"
      }
    },
    {
      "name": "order_number",
      "label": "מספר הזמנה",
      "type": "Text",
      "required": true,
      "style": { "direction": "rtl", "width": "50%" }
    },
    {
      "name": "delivery_date",
      "label": "תאריך אספקה צפוי",
      "type": "Date",
      "required": true,
      "style": { "direction": "rtl", "width": "50%" }
    }
  ]
}
```

## 6. Rules

`add_step_rule`

```json
{
  "stepId": "<REQUEST_STEP_ID>",
  "destination": {
    "kind": "email",
    "stepId": "<APPROVAL_STEP_ID>",
    "emails": ["manager_email"],
    "subject": "בקשת רכש של [employee_name] - [total|currency:2]",
    "content": "<div dir=\"rtl\" style=\"text-align:right;max-width:560px;margin:0 auto;font-family:Arial,sans-serif;font-size:15px;line-height:1.7;color:#333;\"><h2 style=\"margin:0 0 12px;font-size:20px;color:#1a4f8b;\">בקשת רכש ממתינה לאישורך</h2><p style=\"margin:0 0 12px;\"><strong>[employee_name]</strong> מבקש/ת לרכוש: [item].</p><p style=\"margin:0 0 12px;\">סה\"כ: <strong>[total|currency:2]</strong></p><p style=\"margin:0;\">לצפייה בפרטים ולהחלטה יש ללחוץ על הכפתור:</p></div>"
  }
}
```

The approval step has two rules, and the order matters. The refusal is first:

`add_step_rule`

```json
{
  "stepId": "<APPROVAL_STEP_ID>",
  "conditions": [{ "key": "decision", "operation": "Equal", "value": "rejected" }],
  "destination": {
    "kind": "decline",
    "emails": ["employee_email"],
    "subject": "בקשת הרכש שלך לא אושרה",
    "content": "שלום [employee_name], הבקשה לרכישת [item] לא אושרה. סיבה: [rejection_reason]"
  }
}
```

That content is plain text, because decline emails show tags as they are.

`add_step_rule`

```json
{
  "stepId": "<APPROVAL_STEP_ID>",
  "destination": {
    "kind": "email",
    "stepId": "<PROCUREMENT_STEP_ID>",
    "emails": ["procurement@example.com"],
    "subject": "רכש שאושר: [item]",
    "content": "<div dir=\"rtl\" style=\"text-align:right;max-width:560px;margin:0 auto;font-family:Arial,sans-serif;font-size:15px;line-height:1.7;color:#333;\"><h2 style=\"margin:0 0 12px;font-size:20px;color:#1a4f8b;\">בקשת רכש אושרה</h2><p style=\"margin:0;\">יש להזמין: <strong>[item]</strong>, כמות [quantity|number], סה\"כ <strong>[total|currency:2]</strong>.</p></div>"
  }
}
```

"Procurement" is the last step, so the flow ends after it without a rule.

## 7. Reminders

For the manager. It goes on "Request", the step that sends the manager's email:

`add_step_reminder`

```json
{
  "stepId": "<REQUEST_STEP_ID>",
  "repeat": 3,
  "intervalMinutes": 1440,
  "skipDays": [5, 6],
  "subject": "תזכורת: בקשת רכש של [employee_name] ממתינה לאישורך",
  "content": "<div dir=\"rtl\" style=\"text-align:right;font-family:Arial,sans-serif;font-size:15px;line-height:1.7;color:#333;\"><p style=\"margin:0;\">הבקשה לרכישת <strong>[item]</strong> בסך [total|currency:2] עדיין ממתינה להחלטתך.</p></div>"
}
```

For procurement, on "Manager approval". Without texts it repeats the original
email:

`add_step_reminder`

```json
{ "stepId": "<APPROVAL_STEP_ID>", "repeat": 2, "intervalMinutes": 2880, "skipDays": [5, 6] }
```

## 8. Webhook

If the user has a system to update, and after they confirm the address:

`create_webhook`

```json
{
  "stepId": "<PROCUREMENT_STEP_ID>",
  "name": "New order to the finance system",
  "url": "https://hooks.example.com/purchase",
  "sendPdf": false,
  "fieldsToInclude": ["employee_name", "item", "quantity", "total", "order_number", "delivery_date"]
}
```

## 9. Check, publish, test

1. Read it back with `get_flow` and `get_step`, and go over the checklist in
   `SKILL.md`.
2. `publish_flow`, since an archived form doesn't open.
3. Give the user the links:
   - Form: `https://<account>.sogomatic.com/flows/submit/purchase-request`
   - Editor: `https://<account>.sogomatic.com/flows/<FLOW_ID>`
   - Submissions: `https://<account>.sogomatic.com/flows/<FLOW_ID>/reports`
   - Employees list: `https://<account>.sogomatic.com/lists/<LIST_ID>`
4. Ask them to put their own email in the list and in the rules, and to test an
   approval, a refusal, and a purchase over 5,000 ₪.

## Adding a second approval

For the finance manager to approve amounts over 5,000 ₪:

1. Create the step "Finance approval" and move it between "Manager approval" and
   "Procurement" with `move_step`.
2. On "Manager approval", the rules become: rejected, decline; `total` Greater
   Than 5000, email to "Finance approval"; no conditions, email to "Procurement".
   Delete the last rule and add the two again in this order.
3. On "Finance approval", use its own field names, such as `finance_decision`,
   and add two rules: rejected, decline; no conditions, email to "Procurement".

Small purchases skip finance only because the rule without conditions sends them
to "Procurement". Without it they would continue to the next step in order.
