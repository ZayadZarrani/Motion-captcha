# sdk/laravel.md

How to protect a Laravel form.

1. Store the API address and the secret key in the environment file, and read them
   through a config file. Never commit the secret.
2. Add the widget script and the `motion-captcha` element to the Blade form.
3. Create a validation rule named for example "motion captcha". The rule sends the
   `mc-token` field and the secret to the verify endpoint with Laravel's HTTP client,
   as form data, with a timeout of 5 seconds, and passes only when `success` is true
   and `hostname` matches the app's domain.
4. Add the rule to the form request of each protected form (login, register, contact).
5. If the verify call fails because of the network, refuse the form and log it.
   Do not let the form pass "to be safe".
6. In tests, point the API address to a fake that answers success.
