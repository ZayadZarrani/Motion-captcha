# db

PostgreSQL schema, applied in order by the server at start-up. Each migration file is
described in `migrations/` as `<number>_<name>.sql.md`. A migration is never edited
after release; changes go in a new numbered file.
