# Prompt: add branching logic

Copy, fill in the blanks, paste into Claude Code or Codex.

---

Add branching logic to this GOV.UK Prototype Kit prototype.

**Question page:** [URL of the page whose answer decides the branch]
**Branch rules:** [e.g. "if 'where-do-you-live' is 'england' → /apply-online; 'scotland' or 'wales' → /devolved-service; otherwise → /ineligible"]

Before writing the route:

- Inspect the question page to get the exact form `action` path, field `name` and option `value`s — the route must match them exactly. Fix any mismatches you find (prefer lower-case values) and tell me.
- Check `app/routes.js` for existing routes on this path and follow the file's existing style and grouping.

Requirements:

- One plain `router.post` handler that reads `req.session.data['field-name']` and redirects — see `.claude/rules/express-routes.md`. No middleware, no helpers.
- Every branch redirects somewhere real. If a destination page doesn't exist yet, create a minimal placeholder page and flag it.
- Redirect after POST; never render a view from the POST handler.

Then:

- Add the route to `docs/service-design/route-register.md` (path, what it decides, destinations) and the field to the table in `docs/technical/routes-and-data.md`.
- Update the branch in `docs/service-design/journey-map.md`.
- Tell me the exact URLs and answer combinations to test each branch manually.
