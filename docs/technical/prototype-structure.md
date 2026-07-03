# Prototype structure

How this GOV.UK Prototype Kit project is organised, and the conventions future agents should follow. Official reference: https://prototype-kit.service.gov.uk/docs/

## Where things live

```
app/
├── views/                  # Pages — the main place to work
│   ├── layouts/            # Shared layouts (pages extend layouts/main.html)
│   ├── includes/           # Shared partials — only if genuinely repeated
│   └── *.html              # Each file auto-served at its path (/foo ← foo.html)
├── routes.js               # Route handlers — only for branching/processing
├── data/
│   └── session-data-defaults.js   # Default session data
├── assets/
│   ├── sass/application.scss      # Custom styles (keep minimal)
│   └── javascripts/application.js # Custom JS (avoid if possible)
├── filters.js              # Custom Nunjucks filters
└── config.json             # Service name and kit settings
docs/                       # Project documentation (see docs/README.md)
```

## Conventions

- **`app/views/` is the main place for pages.** A static page needs no route — just create the HTML file and it's served at the matching URL.
- **`app/routes.js` is the main place for routing.** Add a route only when a static page isn't enough: branching on answers, redirects, derived data. Split into per-journey files only when routes.js gets genuinely long.
- **Keep views organised flat or by journey.** If the prototype has several journeys, subfolders like `app/views/apply/` are fine (URLs follow the folder path).
- **Prefer readable over clever.** No abstractions, helpers or components beyond what the kit and govuk-frontend provide.
- **No databases, external APIs or authentication** unless explicitly requested. Fake them (see [routes-and-data.md](routes-and-data.md)).
- **Custom CSS and JS are a last resort.** The Design System covers almost everything; custom code is a maintenance and accessibility risk.

## Versions

| Thing | Version |
| --- | --- |
| GOV.UK Prototype Kit | _fill in from package.json_ |
| govuk-frontend | _fill in from package.json_ |
| Node | _fill in — kit requires an LTS version_ |

## Plugins installed

_List any kit plugins beyond the defaults, and why._
