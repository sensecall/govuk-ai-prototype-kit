# Prompt: add a page

Copy, fill in the blanks, paste into Claude Code or Codex.

---

Add a new page to this GOV.UK Prototype Kit prototype.

**Page:** [what the page is, e.g. "a question page asking for the user's National Insurance number"]
**URL:** [e.g. /national-insurance-number — or say "suggest one"]
**It comes after:** [previous page URL] **and leads to:** [next page URL]
**Journey:** [journey name, or "standalone"]

Before writing anything, inspect the existing `app/views/` structure and a couple of existing pages so the new page matches their layout, title pattern and macro imports.

Requirements:

- Follow the conventions in AGENTS.md and `.claude/rules/nunjucks-views.md`.
- Use GOV.UK Design System Nunjucks macros — check the component's documentation page if unsure of parameters.
- Kebab-case filename, URL and field names. Pre-populate any inputs from session data.
- Point the form action at [the next page / a new route — see add-branching-logic.md if it branches].
- Write the content in GOV.UK style: plain English, sentence case, question as the h1.

Then:

- Add the page to `docs/service-design/page-inventory.md`.
- Update `docs/service-design/journey-map.md` if the flow changed.
- Note any assumptions you made in `docs/project/assumptions.md` and tell me about them.
- Tell me which files you touched, and remind me to check the page at http://localhost:3000 with `npm run dev`.
