# Prompt: add a journey

Copy, fill in the blanks, paste into Claude Code or Codex.

---

Add a new journey to this GOV.UK Prototype Kit prototype.

**Journey:** [what the user is doing, e.g. "apply for a disabled parking permit"]
**Pages/questions:** [list the questions or steps in order, with any branching — e.g. "1. Do you live in England? (No → ineligible page) 2. Your name 3. Your address…". Or describe the goal and ask the agent to propose a flow for approval first.]
**Entry point:** [e.g. a start page at /start]

Before building, read `docs/project/project-brief.md`, `docs/service-design/prototype-scope.md`, and the existing views and routes so the journey fits what's there.

Requirements:

- Follow AGENTS.md conventions: one thing per page, Design System macros, kebab-case everywhere.
- Keep routes in `app/routes.js` simple — plain handlers that read `req.session.data` and redirect. Only add routes where the journey branches.
- End with a **check your answers** page (with working change links, populated from session data) and a **confirmation** page, unless the journey genuinely doesn't need them.
- Ineligible or exit pages must tell the user what to do instead.
- Realistic GOV.UK-style content throughout — no lorem ipsum.

Then:

- Update `docs/service-design/journey-map.md` (full flow with branches), `docs/service-design/route-register.md` (every route), and `docs/service-design/page-inventory.md` (every page).
- Record assumptions in `docs/project/assumptions.md` and any notable design decisions in `docs/project/decision-log.md`.
- Summarise what you built and list the files touched. Remind me to click through every branch with `npm run dev`, clearing data first at /manage-prototype/clear-data.
