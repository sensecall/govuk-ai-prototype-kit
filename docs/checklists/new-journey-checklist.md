# New journey checklist

For adding or substantially changing a journey (a connected flow of pages).

## Design

- [ ] Journey answers a real research or design question — check [prototype-scope.md](../service-design/prototype-scope.md)
- [ ] One thing per page, unless there's a recorded reason not to
- [ ] Has a start page (or clear entry point) and an end state
- [ ] Check your answers page included for transactional journeys, with working change links
- [ ] Confirmation page uses the confirmation pattern (panel + what happens next)
- [ ] Ineligible/exit pages tell users what to do instead — no dead ends

## Build

- [ ] Every page passes the [new page checklist](new-page-checklist.md)
- [ ] Branching routes read session data and redirect (no rendering from POST)
- [ ] Field names consistent across pages, routes and check-answers
- [ ] Whole journey clicked through in a browser, including each branch
- [ ] Journey re-tested after clearing session data (`/manage-prototype/clear-data`)

## Documentation

- [ ] Journey added to [journey-map.md](../service-design/journey-map.md) with branches
- [ ] Routes added to [route-register.md](../service-design/route-register.md)
- [ ] Pages added to [page-inventory.md](../service-design/page-inventory.md)
- [ ] Design decisions and assumptions recorded
