# Routes and data conventions

How routing and session data work in this prototype. See also the [route register](../service-design/route-register.md) for the actual routes.

## Session data

- Every form input is stored automatically in `req.session.data`, keyed by the input's `name` attribute. No code needed to save answers.
- Templates read the same data as `data`: `{{ data['full-name'] }}`.
- Defaults live in `app/data/session-data-defaults.js` — useful for skipping ahead to late pages while building or researching.
- Clear data at `/manage-prototype/clear-data` between test runs.

## Field naming

- **kebab-case**, consistent everywhere: the input `name`, the session data key, and any route that reads it.
- One canonical name per answer. Never store the same answer under two names.
- List the fields here as journeys grow:

| Field name | Question / meaning | Values | Used by routes |
| --- | --- | --- | --- |
| _live-in-uk_ | _Do you live in the UK?_ | _`yes` / `no`_ | _POST /live-in-uk-answer_ |

## Routes

- Use routes only when static pages aren't enough (branching, computed redirects).
- Read from `req.session.data`, decide, `res.redirect(...)`. That's the whole pattern.
- Every POST redirects. Keep handlers under ~15 lines.
- Keep route paths aligned with form `action`s — check both when a journey misbehaves.

## Mock data

- Mock data must be **obviously fake**: names like "Test Example", addresses like "1 Test Street, Testtown, TE5 7ST", reference numbers like "HDJ2123F".
- Put shared mock datasets in `app/data/` with a comment saying they're fake.
- **Never commit real personal data** — no real names, addresses, case details or anything copied from a live system. This applies to mock data, screenshots in docs, and research notes alike.
