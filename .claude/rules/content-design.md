---
paths:
  - "app/views/**"
  - "docs/content/**"
---

# Content design rules

Follow GOV.UK content design guidance (https://www.gov.uk/guidance/content-design). Content in a prototype is real design material — researchers test the words as much as the flow.

## Writing

- Plain English, short sentences, front-load the key point. Aim for reading age 9.
- Active voice: "We'll send you a decision", not "A decision will be issued".
- Address the user as "you"; refer to the service as "we" only when it's clear who "we" is.
- Sentence case for headings, labels, legends and buttons ("Check your answers", not "Check Your Answers").
- No jargon, Latin, or internal system names. If the audience is expert internal users, still define terms in `docs/content/terminology.md` and use them consistently.
- Use the words users use. Check `docs/content/terminology.md` before introducing a new term for something that already has a name.

## Specific elements

- **Question pages**: the question is the heading. One idea per question. Add hint text only when genuinely needed — do not use placeholder text in inputs.
- **Buttons**: describe the action — "Continue", "Save and continue", "Submit application". Never "Click here", "Next", "OK".
- **Links**: link text says where it goes; never bare URLs or "click here".
- **Error messages**: say what went wrong and how to fix it, specific to the field — "Enter your full name", "Date of birth must be in the past". Follow the Design System error message pattern and keep a record in `docs/content/error-messages.md`.
- **Confirmation pages**: green panel with reference number (if relevant), then "What happens next".

## Process

- Make content realistic enough to research — real question wording, plausible service names — but do not over-polish speculative content.
- Record meaningful content decisions (chosen terms, tone calls, rejected wording) in `docs/content/content-decisions.md` with the reason.
- When changing content, do not change layout or components at the same time unless asked.
