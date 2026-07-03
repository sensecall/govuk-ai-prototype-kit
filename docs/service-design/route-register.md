# Route register

Every route handler in `app/routes.js` (pages served automatically from `app/views/` don't need an entry). Add a row whenever a route is added or changed.

| Path | Method | What it does | Reads (session data) | Sends user to |
| --- | --- | --- | --- | --- |
| _/live-in-uk-answer_ | _POST_ | _Branches on UK residency_ | _`live-in-uk`_ | _`/full-name` if yes, `/ineligible` if no_ |

## Conventions

- Form `action` paths end in `-answer` when they only exist to branch (e.g. the page `/live-in-uk` posts to `/live-in-uk-answer`).
- All POST routes redirect; none render views directly.
- Field names are kebab-case and listed in [routes-and-data.md](../technical/routes-and-data.md).
