# Accessibility checklist

For prototypes: this is about not putting barriers in front of research participants, and about designing accessibly from the start. It is not a substitute for a proper audit of the real service.

## Every page

- [ ] One `h1`; heading levels don't skip
- [ ] All content and controls reachable and usable by keyboard alone
- [ ] Focus visible on every interactive element, in a sensible order
- [ ] Links and buttons make sense out of context ("Change *name*", not just "Change")
- [ ] Nothing conveyed by colour alone
- [ ] Page `<title>` is unique and matches the `h1`
- [ ] Skip link, header/footer/main landmarks intact (from the GOV.UK template)
- [ ] Layout works at 400% zoom / 320px width — no horizontal scrolling of text

## Forms

- [ ] Every input has a visible label; grouped inputs have a fieldset and legend
- [ ] Hints and errors associated with their inputs (use the macros — they wire `aria-describedby`)
- [ ] Error state: error summary at the top linking to fields, message repeated at the field, "Error: " prefix in the title
- [ ] Autocomplete attributes on personal detail fields (name, email, postcode)

## Quick tests

- [ ] Tab through the whole journey
- [ ] Read each page by headings only — structure still makes sense
- [ ] Run an automated checker (e.g. axe) on new pages — it catches ~30% of issues; the manual checks above matter more
- [ ] If possible, try one page with a screen reader (VoiceOver: Cmd+F5)
