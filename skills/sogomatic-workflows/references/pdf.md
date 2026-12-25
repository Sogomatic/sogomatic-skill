# PDFs

A flow can fill a PDF with the answers, step by step, and send it at the end.

| Option | When |
|---|---|
| `create_flow_pdf` | There is no existing document. Draws one from a description |
| The user's own PDF | An official document. `upload_flow_pdf` in ChatGPT, otherwise `get_pdf_upload_page` |
| `isDynamicPdf: true` | A plain table of the answers is enough. It is sent **instead** of the flow's PDF |

## Connecting fields

A PDF field is filled by the form field with **exactly the same name**.

| PDF field | Form field |
|---|---|
| `text`, `textarea` | Any type with a text answer |
| `radio` | `Radio` or `Select`, with option **values** equal to the PDF's options |
| `checkbox` | Checked when there is any answer, even "no" |
| `signature` | `Signature` |

- An uploaded PDF must have real form fields. A scan or a Word export has none,
  and nothing will be written into it.
- The PDF gets the plain answer: `12500.5`, not `12,500.50 ₪`. Print the currency
  sign in the document's own text.
- PDF field names can't contain dots.
- An answer missing in this submission leaves its place empty.
- Run `check_flow_pdf` after creating the fields, and again after renames. Some
  form fields don't belong in the PDF, such as Content; what matters is
  `pdfFieldsNothingFills`.

## A good document

- Title, a short opening paragraph, then sections with headings.
- Use a `row` for short fields side by side, 2-4 in a row.
- Put signatures at the end, each with the signer's name and date.
- Hebrew and English only. `direction: "rtl"` for Hebrew.
- To change it, send the whole content again. Show the user the preview link,
  which is valid for 15 minutes.

## Sending it

- To the next person: `attachPdf: true` in an `email` rule.
- At the end: `flowEndingEmailsConfig`, see [messages.md](messages.md).
- To another system: `sendPdf: true` in a webhook.
- `filesToIncludeInPdf` adds uploaded files to the PDF, by `File` field names.
  Not with the automatic PDF.

The PDF is signed digitally when the flow ends.
