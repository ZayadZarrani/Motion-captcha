# sdk

How a website's backend checks a token. No library is needed: it is one HTTP request.
This folder explains it in words for common stacks so anyone (or their AI agent) can
write it in their own language.

## The one rule

Never trust the browser. The form is accepted only after the website's **server**
calls `POST <PUBLIC_URL>/v1/siteverify` with:

| Field | Value |
|---|---|
| secret | The site's secret key, kept in server settings, never in the page |
| response | The `mc-token` value from the form |
| remoteip | Optional: the visitor's IP |

and the answer has `success` equal to true. It is also wise to check that the
returned `hostname` is the website's own domain.

A token works once. Verify it once per form submission, then forget it.

| File | Stack |
|---|---|
| `laravel.md` | Laravel |
| `wordpress.md` | WordPress |
| `node.md` | Node.js (Express, Next.js, ...) |
| `python.md` | Django, Flask, FastAPI |
| `mobile.md` | Android, iOS and Flutter apps |
