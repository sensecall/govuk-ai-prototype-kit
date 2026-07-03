# Prompt: change content

Copy, fill in the blanks, paste into Claude Code or Codex.

---

Change content in this GOV.UK Prototype Kit prototype.

**Change:** [what to change, e.g. "rewrite the hint text on /national-insurance-number so it doesn't assume the user has their card"]
**Pages affected:** [URLs, or "find every page that uses the term X"]
**Reason:** [e.g. "round 1 research — participants didn't understand the current wording"]

Rules:

- Content changes only — do not change layout, components or routes unless I've asked.
- Follow GOV.UK content style (see `.claude/rules/content-design.md`): plain English, sentence case, active voice, front-loaded.
- Check `docs/content/terminology.md` first and keep terms consistent; if this change introduces or changes a term, update that file.
- If you change an error message, update `docs/content/error-messages.md`.
- Keep `<title>`, h1 and legend in agreement on any page you touch.

Then:

- If the change is meaningful (a term, tone or key wording decision), record it in `docs/content/content-decisions.md` with the reason above.
- Show me the before and after wording for each change, and list the files touched.
