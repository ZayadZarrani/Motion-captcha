# vendor/redis

Async Redis client with a connection manager that reconnects by itself. Used for the
fast store: get-and-delete for challenges, set-if-absent with expiry for used tokens,
increment with expiry for rate limits and counters.
