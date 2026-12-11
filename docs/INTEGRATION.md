# Integration: put Motion CAPTCHA in place of reCAPTCHA or Turnstile

## Five steps

1. **Get keys.** Sign up on the platform, add your site with its domain. Copy the
   site key and the secret key (the secret is shown once).
2. **Keep the secret on the server.** Put it in your server's environment settings.
   Never in HTML, JavaScript or a mobile app.
3. **Add the widget to the form.** Load `<PUBLIC_URL>/widget.js` and place the
   `motion-captcha` element with your site key inside the form
   ([../widget/README.md](../widget/README.md)).
4. **Verify on submit.** In the code that handles the form, before anything else,
   send the `mc-token` field and your secret to `/v1/siteverify`. Continue only when
   `success` is true and `hostname` is your domain.
5. **Test.** Turn on testing mode for `localhost`, submit with and without solving,
   and with an old token, and check each is handled.

Step-by-step notes per stack are in [../sdk/](../sdk/README.md).

## Switching from another CAPTCHA

| You had | Change |
|---|---|
| reCAPTCHA v2 | Script address, element class, form field name (`g-recaptcha-response` → `mc-token`), verify address. The verify answer has the same shape. |
| Turnstile | Script address, element class, form field name (`cf-turnstile-response` → `mc-token`), verify address. Same error code names. |
| hCaptcha | Same as above (`h-captcha-response` → `mc-token`). |

## Mistakes that make it useless

- Checking only in the browser. Bots skip the browser. Verify on the server, always.
- Accepting the form when the verify call fails. Refuse instead.
- Verifying the same token twice. The second check fails by design.
- Putting the secret key in the page or the app.
- Protecting the login form but not the sign-up or password-reset forms.

The dashboard warns when a site solves far more challenges than it verifies: that
usually means step 4 is missing.
