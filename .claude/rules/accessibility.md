---
paths:
  - "app/views/**"
  - "app/assets/**"
---

# Accessibility rules

Prototypes get tested with real users, some of whom use assistive technology. Accessibility is a build-time requirement, not a review-time fix. Target WCAG 2.2 AA behaviours by default.

## Non-negotiables

- Use semantic HTML: real `<button>`, `<a href>`, headings in order, lists for lists.
- One `h1` per page; no skipped heading levels.
- Every form input has a visible `<label>` (or is inside a `fieldset` with a `legend` for grouped inputs like radios and dates). The Design System macros do this — use them and don't override their markup.
- Errors use both the error summary (top of page, linked to each field) and the component-level `errorMessage`. The page `<title>` gets an "Error: " prefix.
- Never convey meaning by colour alone.
- Links and buttons have accessible names that make sense out of context. Repeated links like "Change" get visually hidden context (`visuallyHiddenText` on summary list actions).
- Do not remove or suppress the skip link, `<main>` landmark, header/footer landmarks, or focus styles that come with the GOV.UK template.
- Do not set `tabindex` above 0, do not trap focus, do not auto-advance pages.

## Easy to get wrong

- Radios/checkboxes: the question goes in the fieldset `legend`, not a loose heading.
- Hint text and error messages must stay associated with their input — the macros wire up `aria-describedby`; hand-rolled HTML usually doesn't.
- Custom JavaScript interactions need keyboard support; prefer no JavaScript at all in prototypes.
- Content still works at 400% zoom / small screens — the grid classes handle this if you don't fight them with custom CSS.

## Checks to suggest after changes

- Tab through the page — everything reachable and visible focus throughout.
- Read the page with headings only — does the structure make sense?
- Run through `docs/checklists/accessibility-checklist.md` for new pages.
