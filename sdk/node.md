# sdk/node.md

For Node.js servers (Express, Fastify, Next.js route handlers).

1. Read the secret key from an environment variable.
2. Write one function "verify token": send a POST with form data (secret, response,
   optional remoteip) to the verify endpoint using the built-in fetch, with a 5-second
   abort timer; return true only when `success` is true and `hostname` is expected.
3. Use it as middleware on the protected routes, before any business logic.
4. In Next.js, call it inside the server action or API route, never in client code.
