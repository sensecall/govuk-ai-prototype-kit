# GOV.UK Prototype Kit rules

This project uses the GOV.UK Prototype Kit (v13+). Its whole point is fast, throwaway prototyping — respect that.

## Core mechanics

- Any file at `app/views/foo.html` is automatically served at `/foo`. You only need a route for branching, processing answers or redirects.
- `app/routes.js` starts with the kit's own router — do not replace it:

  ```js
  const govukPrototypeKit = require('govuk-prototype-kit')
  const router = govukPrototypeKit.requests.setupRouter()
  ```

- All form inputs are automatically stored in `req.session.data`, keyed by the input's `name`. Templates read the same data via the `data` object: `{{ data['field-name'] }}`.
- Session data defaults go in `app/data/session-data-defaults.js`.
- Service name is set in `app/config.json`, available in templates as `serviceName`.
- `npm run dev` runs the kit at http://localhost:3000 with auto-reload. `/manage-prototype` has template and data-clearing tools.

## Do

- Keep everything inside `app/` — views, routes, assets (`app/assets/sass/application.scss`, `app/assets/javascripts/application.js`), filters (`app/filters.js`).
- Use kebab-case for filenames, URLs and field names.
- Start new pages from GOV.UK Design System page templates rather than blank files.

## Do not

- Do not add databases, ORMs, APIs, auth, TypeScript, test frameworks or build tooling unless explicitly asked.
- Do not edit files outside `app/` and `docs/` (kit internals, `node_modules`) except `app/config.json` and `package.json` when genuinely needed.
- Do not add plugins without saying why; prefer what govuk-frontend already provides.
- Do not "productionise" the code. Duplication between two pages is fine in a prototype if it keeps them easy to change independently.
