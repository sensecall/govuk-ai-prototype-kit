# Handover checklist

For handing the prototype to another team, pausing the project, or archiving after assessment. Aim: someone can pick this up in six months without you.

## Docs reflect reality

- [ ] [Project brief](../project/project-brief.md) status line updated
- [ ] [Journey map](../service-design/journey-map.md), [page inventory](../service-design/page-inventory.md) and [route register](../service-design/route-register.md) match what's actually built
- [ ] [Known issues](../technical/known-issues.md) honest and current
- [ ] [Prototype scope](../service-design/prototype-scope.md) lists what's faked

## The story is recoverable

- [ ] Decision log and content decisions up to date
- [ ] Research findings and iteration log show what was learned and what changed
- [ ] Open questions and untested assumptions clearly flagged

## It runs

- [ ] Fresh `npm install && npm run dev` works — tested
- [ ] [Local setup](../technical/local-setup.md) notes anything unusual
- [ ] Session data defaults don't hide broken pages

## Clean

- [ ] No real personal data in code, mock data, screenshots or notes
- [ ] No credentials or secrets committed
- [ ] Dead pages and abandoned experiments deleted or moved to a clearly named folder
- [ ] Final state tagged/zipped and its location recorded in the [change log](../project/change-log.md)
