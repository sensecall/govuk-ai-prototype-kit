# Documentation rules

Docs in this repo exist so the team (and future agents) can pick up the prototype cold. Keep them current, keep them short.

## When to update what

| Change | Update this file |
| --- | --- |
| New or changed journey | `docs/service-design/journey-map.md` |
| New page | `docs/service-design/page-inventory.md` |
| New or changed route | `docs/service-design/route-register.md` |
| Design decision (component choice, pattern, flow) | `docs/project/decision-log.md` |
| Meaningful content change (terms, tone, key wording) | `docs/content/content-decisions.md` |
| Assumption made instead of asking | `docs/project/assumptions.md` |
| Notable iteration after research | `docs/research/prototype-iteration-log.md` |

Update docs **in the same piece of work** as the code change, not as a promised follow-up.

## How to write entries

- One or two lines per entry. Date, what, why. No essays.
- Add rows to existing tables; follow the format already in the file.
- Never delete or rewrite past entries in logs (decision log, research notes, iteration log) — append. Mark superseded decisions as superseded, with a pointer to the new one.
- Keep placeholder text (`_e.g. ..._`) in templates until real content replaces it, then delete the placeholder.

## What not to document

- Typo fixes, formatting, refactors with no behaviour change.
- Anything already obvious from the file itself — the route register describes intent and branching, not code line-by-line.
