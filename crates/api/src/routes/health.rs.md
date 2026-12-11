# crates/api/src/routes/health.rs

`GET /health` answers 200 with `ok` when the database and the store both answer a
ping within 1 second, and 503 otherwise. It is used by the container platform and
the load balancer. It reveals no version numbers or internal details.
