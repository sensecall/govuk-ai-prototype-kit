# Instructions for AI coding agents

This file is the main set of instructions for AI coding agents (Claude Code, Codex and others) working in this repository. Read it before making changes.

## What this repository is

This is a **GOV.UK Prototype Kit** project. The prototype exists for learning, testing ideas, service design and user research.

**It is not production software** unless the project brief explicitly says otherwise. Do not treat it like production code: prototype code should be simple, disposable and easy to change, not robust, abstracted or optimised.

Project-specific context lives in `docs/`. Start with:

- `docs/project/project-brief.md` — what this prototype is for
- `docs/service-design/journey-map.md` — the user journeys
- `docs/service-design/route-register.md` — the routes and what they do
- `docs/project/decision-log.md` — decisions already made (do not silently reverse them)

## Default working principles

- Prefer simple, readable prototype code over clever or "proper" engineering.
- Follow GOV.UK Prototype Kit conventions (see below).
- Use GOV.UK Design System components via their Nunjucks macros wherever a suitable component exists.
- Keep routing logic clear and minimal.
- Do not add frameworks, build tools, databases, APIs, authentication or architectural layers unless explicitly asked.
- Do not introduce frontend frameworks (React, Vue, etc.) unless specifically asked.
- Keep page content user-centred, plain English and task-focused.
- Design for accessibility from the start — it is not a later polish step.
- Ask only essential clarification questions. Otherwise make a sensible assumption, record it in `docs/project/assumptions.md`, and carry on.

## GOV.UK Prototype Kit conventions

- Pages live in `app/views/` as HTML files with Nunjucks. A file at `app/views/foo.html` is served at `/foo` with no route needed.
- Shared layouts live in `app/views/layouts/`. Pages normally extend `layouts/main.html`.
- Shared includes, macros or partials go in a clearly named folder such as `app/views/includes/`.
- Routes live in `app/routes.js` unless there is a clear reason to split them. Only write a route when a static page is not enough (branching, processing answers, redirects).
- Use `req.session.data` (in routes) and the `data` object (in templates) for prototype session data. Set defaults in `app/data/session-data-defaults.js`.
- Use **kebab-case** for route paths, view filenames and form field names (`/check-your-answers`, `full-name`).
- Keep form `action` paths and route handler paths aligned — mismatches are the most common prototype bug.
- Prefer **one thing per page** unless there is a strong reason not to.
- Use **check your answers** and **confirmation** pages for transactional journeys.
- The service name lives in `app/config.json`.
- Run locally with `npm run dev` (serves at http://localhost:3000).

## Nunjucks and views

- Use GOV.UK Design System Nunjucks macros for components (`govukButton`, `govukRadios`, `govukInput`, etc.). Do not hand-code component HTML when a macro exists.
- Keep templates readable. A designer or researcher should be able to skim a view file and understand the page.
- Use includes/partials only where they genuinely reduce repetition. Do not create abstractions that make the prototype harder to understand.
- Keep page headings, `<title>` values and fieldset legends consistent with each other.
- Make the visible page heading match the user's task, not internal system language.

More detail: `.claude/rules/nunjucks-views.md`.

## Content design

- Use plain English. Aim for a reading age of about 9.
- Front-load the important information.
- Use active voice where possible ("Send your form", not "Your form should be sent").
- Avoid internal jargon. If the prototype is explicitly for expert internal users, still define terms (see `docs/content/terminology.md`).
- Button text describes the action: "Continue", "Save and continue", "Submit application".
- Error messages say what went wrong and how to fix it, in the user's language.
- Make content specific enough to test in research, but easy to change afterwards.

More detail: `.claude/rules/content-design.md` and `docs/content/content-principles.md`.

## Accessibility

- Use semantic HTML — real headings, lists, buttons and links.
- Preserve label, hint, error and fieldset/legend relationships. The Design System macros handle these; do not break them with custom markup.
- Use the GOV.UK error summary plus component-level error messages together.
- Do not rely on colour alone to convey meaning.
- Keep a logical heading structure (one `h1` per page, no skipped levels).
- Give links and buttons clear accessible names — no bare "click here".
- Never remove skip links, landmarks or other accessibility features that come with GOV.UK templates.

More detail: `.claude/rules/accessibility.md` and `docs/checklists/accessibility-checklist.md`.

## Documentation expectations

Keep the docs in step with the prototype. When you:

- **add or change a journey** — update `docs/service-design/journey-map.md`
- **add a page** — update `docs/service-design/page-inventory.md`
- **add or change a route** — update `docs/service-design/route-register.md`
- **make a design decision** — add a row to `docs/project/decision-log.md`
- **make a meaningful content change** — record it in `docs/content/content-decisions.md`
- **make an assumption** — record it in `docs/project/assumptions.md`

Small mechanical edits (typo fixes, formatting) do not need documenting. Use judgement: the docs exist to help the team and future agents, not to create process.

## How to behave

- **Before changing anything**, inspect the relevant files — views, routes and docs. Do not work from memory of what a Prototype Kit project "usually" looks like.
- Make the **smallest coherent change** that satisfies the request.
- State any assumptions briefly in your summary, and record meaningful ones in the assumptions file.
- Do not rewrite or restructure the prototype unless asked.
- Do not invent GOV.UK components or patterns that do not exist in the Design System. If no published pattern fits, say so and propose the closest supported approach.
- Never delete research notes, decision logs or other documentation unless explicitly asked.
- Never commit real personal data. Mock data must be obviously fake (see `docs/technical/routes-and-data.md`).
- After making changes, summarise what changed and which files were touched.
- Suggest manual checks: run `npm run dev`, click through the journey in a browser, check it on a small screen.

## Sources of truth

When in doubt, check the official documentation rather than guessing:

- GOV.UK Prototype Kit: https://prototype-kit.service.gov.uk/docs/
- GOV.UK Design System (components, patterns, styles): https://design-system.service.gov.uk/
- GOV.UK Service Manual and Service Standard: https://www.gov.uk/service-manual
- GOV.UK content design guidance: https://www.gov.uk/guidance/content-design
