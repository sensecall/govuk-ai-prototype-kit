---
paths:
  - "app/routes.js"
  - "app/routes/**"
---

# Express route rules

Routes in a Prototype Kit project exist to handle branching and answers — nothing else. Keep them boring.

## Shape

- One route per decision point, written as a plain `router.post` (for form answers) or `router.get` (for redirects/derived pages):

  ```js
  // Branch after 'Do you live in the UK?'
  router.post('/live-in-uk-answer', function (req, res) {
    if (req.session.data['live-in-uk'] === 'yes') {
      res.redirect('/next-question')
    } else {
      res.redirect('/ineligible')
    }
  })
  ```

- Read answers from `req.session.data['field-name']`. Never parse `req.body` directly — the kit already merges it into session data.
- Route paths, form `action` values and radio `value`s must match exactly, including case. Prefer lower-case values (`'yes'`, not `'Yes'`).
- Group routes by journey with a comment header per journey, in journey order.

## Keep it minimal

- No middleware chains, controllers, service layers or route factories. If a route needs more than ~15 lines, question the design before writing helper modules.
- Only split `app/routes.js` into multiple files when it genuinely gets long (roughly 300+ lines or several distinct journeys), and then split by journey, one file per journey, required from `routes.js`.
- No databases, external APIs or auth. If a journey needs "saved" records, fake them with session data or a hard-coded array in `app/data/`, clearly marked as fake.
- Redirect after every POST. Do not render views directly from POST handlers — it breaks back/refresh behaviour.

## Documentation

Every route you add or change gets a row in `docs/service-design/route-register.md`: path, method, what it decides, where it can send the user.
