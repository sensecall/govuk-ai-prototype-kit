# Prompt: review against GOV.UK standards

Copy, fill in the blanks, paste into Claude Code or Codex.

---

Review this GOV.UK Prototype Kit prototype against GOV.UK standards. This is a review — **do not change any files**.

**Scope:** [e.g. "the whole apply journey" / "pages /start through /confirmation" / "everything in app/views"]

Review each page and route against:

1. **GOV.UK Design System** (https://design-system.service.gov.uk/) — correct components used via macros; patterns (question pages, check answers, confirmation, error handling) followed as published; nothing invented that has a published alternative.
2. **Accessibility** — the checks in `.claude/rules/accessibility.md` and `docs/checklists/accessibility-checklist.md`: headings, labels/legends, error summary wiring, link/button names, keyboard flow.
3. **Content** — GOV.UK content style: plain English, sentence case, front-loading, button/link text, error message quality, consistency with `docs/content/terminology.md`.
4. **Prototype conventions** — AGENTS.md and `.claude/rules/`: kebab-case, form action/route alignment, session data usage, over-engineering.

Report format:

- **Must fix** — things that would mislead research, block users, or break GOV.UK patterns. For each: the file and line/section, what's wrong, what to do instead (with the Design System URL where relevant).
- **Nice to have** — improvements that can wait. Same format, briefer.
- **Working well** — a short note, so we don't churn things that are fine.

Be specific to files; no generic advice. If the docs (journey map, route register) don't match the code, flag that too.
