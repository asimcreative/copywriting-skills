---
name: microcopy-writer
description: "Writes UX microcopy, the small words inside a product or site that guide people through a task: form labels and hints, error messages, empty states, confirmation dialogs, loading and success messages, and tooltips, kept short, clear, kind and consistent. Use when someone asks \"write an error message\", \"error message examples\", \"what should this form say\", \"empty state copy\", \"confirmation dialog text\", \"UX writing\", or when users get stuck or contact support about the same screen."
license: MIT
---

# Microcopy and UX Writing: Error Messages, Forms and Empty States

Microcopy is the text people read while trying to get something done. They are not browsing; they are mid-task, often a little stressed. Every word should help them finish. This skill writes that text so it explains what to do, what went wrong and how to fix it, in the fewest clear words.

## Ask about the moment

For each piece, find out:

- **What is the person trying to do** on this screen?
- **What can go wrong,** and what causes each error?
- **What happens next** after they click?
- **Can the action be undone?** This decides how serious the warning should be.
- **Where does the text appear,** and how much space is there, including on small screens and in longer translated languages?
- **The product's terms.** Is it "project" or "workspace", "delete" or "remove"? Ask for the glossary or style guide, or build one as you go.

## Form labels and hints

- **Label every field** with a visible label. A placeholder alone vanishes as soon as the person types, which hurts memory and accessibility.
- **Ask for what you mean.** "Work email" if a personal address will be rejected. "Name on card" for payments.
- **Put format rules before the error, not only in it.** "At least 8 characters, with one number" under the password field, if those are the real rules.
- **Say why for sensitive fields.** "Phone number. We only use it to text you delivery updates." Only state what the business actually does with it.
- **Mark optional fields** rather than every required one, if most fields are required. Follow the product's existing convention.

## Error messages

A useful error says what happened and what to do, in plain words, without blame.

```text
Bad:   Error 422: invalid input.
Bad:   You entered an invalid date.
Good:  Enter the date as DD/MM/YYYY, for example 05/03/2026.

Bad:   Payment failed.
Good:  Your card was declined. Check the card number and expiry date, or try another card.

Bad:   Something went wrong.
Good:  We couldn't save your changes because the connection dropped. Your text is still here. Try again.
```

Rules:

- Put the message next to the field it concerns, and keep what the person typed.
- Do not blame the user ("You failed to..."). Describe the problem and the fix.
- Avoid technical codes in the main text. If support needs a code, add it in small text after the plain message.
- Do not use humour in errors that cost the person money, time or data.
- Never reveal security details. For login failures, follow the user's security team's guidance, which often means not saying whether the email or the password was wrong.

## Empty states

An empty screen is a chance to show what goes here and how to start.

```text
No invoices yet.
Create your first invoice and it will appear here, with its due date and status.
[Create invoice]
```

Explain the value in one line and give one action. Do not leave a blank page or a bare "No data".

## Confirmations and destructive actions

- **Name the action and the object.** "Delete 'March report'?" not "Are you sure?"
- **Say the consequence.** "This deletes the report and its 4 comments. You can't undo this." Only say "can't undo" if it is true.
- **Label buttons with the action.** "Delete report" and "Keep report", not "OK" and "Cancel", which are ambiguous in a question about cancelling.
- **Make the safe choice easy** and the destructive one clearly marked.

## Success, loading and waiting

- Confirm what happened and what comes next: "Invoice sent to Sam Lee. We'll tell you when it's opened."
- For waits longer than a moment, say what is happening: "Importing 1,240 transactions." Do not promise a time you cannot measure.

## Consistency pass

Collect every string for the flow in one list. Check that the same thing has the same name everywhere, that tense and capitalisation match the style guide, and that the button that starts an action uses the same verb as the success message that ends it.

## Check and hand over

- Read each string aloud. If it sounds like a machine, rewrite it as a helpful person would say it.
- Check that error messages are announced to screen readers and that colour is not the only signal. Raise this with the developer.
- Deliver the strings with their screen, state and trigger, in a table the developer can drop in. Do not edit the product's code or live text without the user's OK.
