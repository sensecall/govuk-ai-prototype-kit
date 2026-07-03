# GOV.UK Prototype Kit — AI working boilerplate

A reusable folder and documentation structure to drop into a fresh [GOV.UK Prototype Kit](https://prototype-kit.service.gov.uk/docs/) project, so AI coding agents (Claude Code, Codex and others) make changes safely and consistently.

It is not tied to any one service. It gives every new prototype:

- **agent instructions** — `AGENTS.md` (cross-agent) and `CLAUDE.md` (Claude Code, which imports AGENTS.md)
- **topic rules** — short, specific guidance in `.claude/rules/`
- **documentation templates** — project, service design, content, research and technical docs in `docs/`
- **prompt templates** — copy-and-paste prompts for common tasks in `docs/prompts/`
- **checklists** — lightweight quality checks in `docs/checklists/`

## How to use it on a new project

1. Create a new folder for your project.
2. Run `npx govuk-prototype-kit@latest create` in that folder.
3. Copy the contents of this boilerplate into the project root (`AGENTS.md`, `CLAUDE.md`, `docs/`, `.claude/` — and replace this README or merge it with the kit's own).
4. Fill in `docs/project/project-brief.md` — this is the most important step. Agents read it first.
5. Set your service name in `app/config.json`.
6. Run `npm run dev` and check the kit works at http://localhost:3000.
7. Ask Claude Code or Codex to build journeys and pages using the prompts in `docs/prompts/` — for example, paste in `docs/prompts/add-a-journey.md` with the blanks filled in.

## Where things go

| Area | What it holds |
| --- | --- |
| `AGENTS.md` | Main instructions for all AI agents — principles, conventions, behaviour |
| `CLAUDE.md` | Imports AGENTS.md, plus a short Claude-specific section |
| `.claude/rules/` | Topic-specific rules (views, routes, content, accessibility, documentation) |
| `docs/project/` | Brief, assumptions, glossary, decision log, change log |
| `docs/service-design/` | Service overview, users and needs, journey map, page inventory, route register, scope |
| `docs/content/` | Content principles, content decisions, terminology, error messages |
| `docs/research/` | Research plans, notes, findings, iteration log |
| `docs/technical/` | Prototype structure, routes and data conventions, local setup, known issues |
| `docs/checklists/` | New page, new journey, content, accessibility, service standard, handover |
| `docs/prompts/` | Ready-to-paste prompts for common tasks |

## Where project-specific context goes

This boilerplate is generic on purpose. Everything specific to your service goes in `docs/`:

- what you're prototyping and why → `docs/project/project-brief.md`
- who the users are → `docs/service-design/users-and-needs.md`
- what's in and out of scope → `docs/service-design/prototype-scope.md`
- words your service uses → `docs/content/terminology.md`

Keep `AGENTS.md` and `.claude/rules/` mostly as they are — only edit them if your project genuinely works differently.

## What agents should keep updated

Agents (and humans) should update these as the prototype grows:

| When you… | Update |
| --- | --- |
| add a page | `docs/service-design/page-inventory.md` |
| add or change a route | `docs/service-design/route-register.md` |
| add or change a journey | `docs/service-design/journey-map.md` |
| make a design decision | `docs/project/decision-log.md` |
| make a meaningful content change | `docs/content/content-decisions.md` |
| make an assumption | `docs/project/assumptions.md` |

## Sources

Built against the official guidance:

- [GOV.UK Prototype Kit documentation](https://prototype-kit.service.gov.uk/docs/)
- [GOV.UK Design System](https://design-system.service.gov.uk/)
- [GOV.UK Service Manual and Service Standard](https://www.gov.uk/service-manual)
- [GOV.UK content design guidance](https://www.gov.uk/guidance/content-design)
- [AGENTS.md format](https://agents.md/)
- [Claude Code memory documentation](https://code.claude.com/docs/en/memory) (CLAUDE.md imports and `.claude/rules/`)

## Contributing

Suggestions and improvements are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

Released under the [MIT Licence](LICENSE).
