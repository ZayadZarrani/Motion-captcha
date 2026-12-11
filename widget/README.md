# widget

The box the visitor sees. It is one small script with no dependencies, served by the
API at `/widget.js`.

## How a website places it

1. In the page, load the script from `<PUBLIC_URL>/widget.js`, deferred.
2. Inside the form, add an empty block element with the class `motion-captcha` and
   two attributes: `data-sitekey` (the site key) and, if wanted, `data-lang`
   (`ar`, `fr` or `en`; default is the site's language).
3. When the visitor succeeds, the widget adds a hidden field named `mc-token` to the
   form. The website's server reads it and verifies it (see
   [../docs/INTEGRATION.md](../docs/INTEGRATION.md)).

Optional attributes:

| Attribute | Meaning |
|---|---|
| `data-callback` | Name of a page function to call with the token on success |
| `data-expired-callback` | Name of a function to call when the token expires unused |
| `data-theme` | `light` (default) or `dark` |

The widget also sends a `motioncaptcha:verified` browser event with the token, for
pages built with frameworks.

| File | Job |
|---|---|
| `widget.js.md` | What the script does, step by step |
| `i18n.md` | All visible texts in Arabic, French and English |
| `accessibility.md` | Rules for people who cannot see the motion |
