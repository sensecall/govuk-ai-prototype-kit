# Local setup

## Prerequisites

- Node.js (LTS version — see https://prototype-kit.service.gov.uk/docs/install/requirements)

## Run the prototype

```bash
npm install
npm run dev
```

Then open http://localhost:3000. Pages reload automatically when files change.

## Useful while working

| What | How |
| --- | --- |
| Clear session data | http://localhost:3000/manage-prototype/clear-data |
| Browse page templates | http://localhost:3000/manage-prototype/templates |
| Change service name | `app/config.json` |
| Jump into a journey midway | Add defaults in `app/data/session-data-defaults.js` |

## Sharing for research

_How this team shares the prototype (e.g. hosting platform, URL, password). The kit shows a password page when deployed — never rely on that for real data; there should be no real data anyway._

## Troubleshooting

- **Port already in use** — the kit will offer another port, or stop the other process.
- **Changes not showing** — check the terminal for Nunjucks errors; a broken template stops rendering.
- **Journey behaves oddly** — clear session data first; stale answers cause most "bugs".
