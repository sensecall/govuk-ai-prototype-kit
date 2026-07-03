# New page checklist

Quick checks when adding a page. Most take seconds — this is a habit list, not a gate.

## Structure

- [ ] File is in `app/views/` with a kebab-case name matching its URL
- [ ] Extends `layouts/main.html`
- [ ] `<title>`, `h1` and (if a form) fieldset legend all say the same thing
- [ ] Content sits in a two-thirds column (question pages especially)
- [ ] Started from a Design System page template, not a blank file

## Components and form

- [ ] Uses Design System macros, not hand-coded component HTML
- [ ] Input `name`s are kebab-case and match the [field list](../technical/routes-and-data.md)
- [ ] Form `action` matches a route handler (or the next page) exactly
- [ ] Answers pre-populate from `data[...]` so change/back works

## Content

- [ ] Plain English, sentence case, front-loaded
- [ ] Button text describes the action
- [ ] Terms match [terminology.md](../content/terminology.md)

## Accessibility

- [ ] One `h1`, no skipped heading levels
- [ ] Labels/legends/hints wired up (comes free with macros)
- [ ] Tab through the page — focus visible and in order

## Documentation

- [ ] Row added to [page-inventory.md](../service-design/page-inventory.md)
- [ ] Journey map updated if the flow changed
- [ ] Assumptions recorded, if any
