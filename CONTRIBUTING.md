# Contributing

Thanks for your interest in improving this boilerplate. Contributions are welcome — especially from people using it on real GOV.UK Prototype Kit projects.

## What this project is (and isn't)

This is a **reusable working structure** for AI-assisted GOV.UK Prototype Kit projects: agent instructions, documentation templates, prompts and checklists. It is deliberately generic — nothing in it should be specific to one service.

It is **not** a fork of the Prototype Kit, a component library, or production tooling.

## Good contributions

- Fixes where the guidance has drifted from official GOV.UK, Design System, Service Manual or Prototype Kit documentation
- Improvements based on real use — a prompt that agents misread, a checklist item that turned out to matter, a template section nobody ever filled in
- Better alignment with how AI agents actually behave (Claude Code, Codex and others)
- Plain-English rewrites of anything unclear

## Things to keep in mind

- **Keep it light.** This project's value is that it isn't bureaucratic. If a change adds process, it needs to earn its place. Removing things is often the better contribution.
- **Stay generic.** Service-specific content belongs in the projects that use this boilerplate, not here.
- **Follow the official guidance.** Where GOV.UK or GDS documentation says something, we follow it and link to it — we don't invent house rules that conflict.
- **Match the tone.** Plain English, sentence case, short sentences — the same style the templates ask for.
- **No real personal data**, ever — including in examples.

## How to contribute

1. Open an issue describing the problem or suggestion — for anything beyond a typo fix, this saves wasted work.
2. Fork, make your change on a branch, and open a pull request.
3. In the PR, say **why** — ideally with a link to the official guidance or a note on what happened in real use.

Small fixes (typos, broken links) can go straight to a pull request.

## Testing changes

There's no code to run. To sanity-check a change:

- Drop the boilerplate into a fresh kit project (`npx govuk-prototype-kit@latest create`) and ask Claude Code or Codex to do a task using the affected prompt or rule.
- Check that cross-links between files still resolve.

## Licence

By contributing, you agree that your contributions are licensed under the [MIT Licence](LICENSE).
