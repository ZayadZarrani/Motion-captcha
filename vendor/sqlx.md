# vendor/sqlx

PostgreSQL client with compile-time checked queries and built-in migrations. The
migrations folder is `db/migrations`. Queries are checked against the schema at build
time, so a typo in a column name fails the build instead of failing in production.
