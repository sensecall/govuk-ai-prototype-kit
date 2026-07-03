# Prompt: prepare for user research

Copy, fill in the blanks, paste into Claude Code or Codex.

---

Get this prototype ready for a user research round.

**Round:** [e.g. Round 2]
**Research questions:** [what the round needs to answer — copy from docs/research/research-plan.md]
**Journey being tested:** [journey name and entry URL]
**Scenario participants will be given:** [e.g. "You're Priya, you live in Leeds, applying for the first time" — or ask the agent to draft one]

Do this:

1. Click-check the journey: walk through every page and branch a participant could hit, starting from cleared session data. Fix broken links, mismatched form actions and dead ends. List anything you fixed.
2. Make the tested pages research-realistic: real question wording, plausible mock data consistent with the scenario (obviously fake — see `docs/technical/routes-and-data.md`), no lorem ipsum, no leftover developer text. **Do not polish beyond the tested journey** — untested pages can stay rough.
3. Make the scenario work end to end: if the scenario says the user is called Priya from Leeds, defaults in `app/data/session-data-defaults.js` and mock content should agree with that.
4. Flag risks: list anything a participant might trip over that we're choosing not to fix (put real ones in `docs/technical/known-issues.md`), and any content that's assumption-based rather than evidence-based (record in `docs/project/assumptions.md`).
5. Update `docs/research/research-plan.md`'s "prototype state" section for this round, and note the prototype version in `docs/research/prototype-iteration-log.md`.

Do not add features, redesign pages or fix things outside the tested journey. Summarise what changed, what to test manually, and anything the researcher should know before sessions.
