# crates/platform/src/accounts.rs

## Sign-up

- Email and password. Email is stored in lower case and must be unique.
- Password at least 10 characters, checked against a short list of common passwords.
- Password stored with Argon2id (memory 19 MB, 2 passes, 1 lane) and a random salt.
- The account starts unconfirmed. A confirmation link (random 32 bytes, valid 24 h,
  stored hashed) is emailed. Unconfirmed accounts can add one site in testing mode.

## Login

- Same error for "no such email" and "wrong password".
- 5 failed logins for an email in 15 minutes → wait 15 minutes.
- Session: random 32 bytes, stored hashed, sent as an HttpOnly, Secure, SameSite=Lax
  cookie, valid 14 days, renewed on use.
- Every form that changes data carries an anti-forgery token.

## Protecting the platform with itself

The sign-up and login pages use the Motion CAPTCHA widget with the platform's own
site key.
