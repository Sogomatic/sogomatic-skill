# Branding: settings, buttons and pages

A form without a logo, with a black "Submit" button, looks unfinished. Check
this before building the first flow of an account.

## Account settings

These are shared by **all** the account's flows and workspaces. Read them with
`get_site_settings`.

| Setting | Where it shows | Not set when |
|---|---|---|
| `logo` | Top of every form page, 225x60 px | empty |
| `thankYouPageImage` | Above the ending page, 535x325 | empty |
| `submissionPageBackground` | Behind the form, on tablets and computers, 1900x950 | empty |
| `submissionPageFrame` | Border around the form, on tablets and computers, 900x1160 | empty |
| `buttonColor` | Buttons, and the line under the logo | `#000000` |
| `smsSenderName` | Sender of every SMS | empty |

What to do:

1. If something is not set, tell the user what is missing and what it affects.
2. Ask for the images, or for public https links to the image files.
3. Suggest a button color taken from the logo. Button text is white, so choose
   a color dark enough to read it on.
4. Suggest an SMS sender name: up to 11 English letters, digits, spaces, dots,
   hyphens or underscores.
5. **Get approval**, since every flow changes, then call `update_site_settings`
   and `update_site_image`. Replacing an image loses the current one.

Only Owners can change settings. If the tools are missing, or the images are
on the user's device, send the user to
`https://<account>.sogomatic.com/settings`. Don't use an image found on the web
without asking. Carry on building meanwhile: missing images don't stop a flow
from working.

## Button texts

These belong to the step, not to the account. Set them with `update_step` on
**every** step.

| Property | Default | Good texts |
|---|---|---|
| `submitButtonText` | Submit | Send request, Approve and sign, שליחת הבקשה |
| `welcomePageButtonText` | Continue | Let's start, בואו נתחיל |

Say what happens on click. In the middle of a flow that one person fills in,
"Continue to payment details" is better than "Send". On a step where a manager
may approve or refuse, use a neutral text such as "Send decision".

## Welcome page

HTML shown before the step's fields. Use it on the first step of a long or
formal process: what this is, who it is for, how long it takes, and what to
have ready. Skip it on short forms, where a Content field at the top is enough
and saves a click.

Set `welcomePage`, `welcomePageButtonText` and `isWelcomePageActive: true`
together. The logo isn't shown on this page, so put a title in the HTML.

## Ending page

HTML shown under the thank-you image when a person's part is over: at the end
of the flow, and also when the flow continues with somebody else by email or
SMS. Each step has its own.

Set `endingPage` and `isEndingPageActive: true` on every step where someone
finishes. Say that it was received, what happens next, and when or how they
will hear. Steps that continue to another step for the same person never show
it. A rule that redirects skips it too.

Placeholders on welcome and ending pages are filled with answers from
**earlier** steps only. The page is prepared before the step is sent, so don't
use that step's own answers there, and use no placeholders in the first step.
