---
paths:
  - "app/views/**"
---

# Nunjucks and view rules

## Page skeleton

Pages extend the main layout and set a title:

```njk
{% extends "layouts/main.html" %}

{% set pageTitle = "What is your name?" %}
{% block pageTitle %}{{ pageTitle }} – {{ serviceName }} – GOV.UK{% endblock %}

{% block content %}
  <div class="govuk-grid-row">
    <div class="govuk-grid-column-two-thirds">
      ...
    </div>
  </div>
{% endblock %}
```

- One `h1` per page. For a single-question page, the question is the `h1` (or the fieldset legend styled as one).
- The `<title>`, `h1` and any legend should say the same thing. Prefix the title with "Error: " when the page is showing errors.
- Question pages use two-thirds width; content stays out of full-width columns.

## Components

- Use Design System macros, imported at the top of the file:

  ```njk
  {% from "govuk/components/radios/macro.njk" import govukRadios %}
  {% from "govuk/components/button/macro.njk" import govukButton %}
  ```

- Never hand-code HTML for a component that has a macro (radios, checkboxes, inputs, buttons, error summary, summary list, panel, etc.). Macros keep labels, hints, errors and ARIA wiring correct.
- Check the component's page on https://design-system.service.gov.uk/components/ for options rather than guessing macro parameters.
- Pre-populate answers from session data so back/change links work: `value: data['full-name']`, or `checked` helpers for radios/checkboxes.

## Structure and style

- Forms post to a kebab-case path that matches a route handler exactly: `<form action="/name-answer" method="post">`.
- Use includes (`app/views/includes/`) only for genuinely repeated blocks (for example a shared phase banner override). Do not build a component library inside the prototype.
- Keep logic out of templates. A template may show/hide based on `data` values; anything more belongs in a route.
- Do not invent components or patterns that are not in the Design System. If nothing fits, use the closest published pattern and note the gap in the decision log.
