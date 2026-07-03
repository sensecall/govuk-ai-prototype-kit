# Prompt: refactor the prototype

Copy, fill in the blanks, paste into Claude Code or Codex. Use sparingly — prototypes tolerate mess; refactor only when it's slowing the team down.

---

Tidy up this GOV.UK Prototype Kit prototype. The goal is a prototype that's **easier to change and understand**, not production-quality code.

**Problem:** [what's actually hurting, e.g. "routes.js is 400 lines and three journeys are tangled together" / "field names are inconsistent between pages" / "there are five abandoned experiment pages confusing everyone"]

Ground rules:

- Read `docs/` first (journey map, route register, known issues) so you know what's intentional.
- Behaviour must not change: every journey and branch works identically afterwards.
- Simplify towards kit conventions — do not introduce abstractions, helpers, classes or new dependencies. Deleting and inlining beats extracting.
- Acceptable moves: renaming for consistency, grouping routes by journey (splitting into per-journey files only if genuinely long), deleting dead pages/routes, replacing hand-coded component HTML with Design System macros, aligning form actions with routes.
- Do not touch content or design unless it's needed for consistency, and flag it if so.
- Ask before deleting anything you can't confirm is dead.

Then:

- Update the route register, page inventory and journey map to match reality.
- Add a change log entry summarising the tidy-up.
- List every rename (old → new) and deletion, and tell me which journeys to click through to verify nothing broke.
