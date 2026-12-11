# crates/api/src/routes/widget.rs

Serves `GET /widget.js`, the script described in [../../../../widget/README.md](../../../../widget/README.md).

- The script file is built into the binary at compile time, so there is nothing to
  deploy separately.
- The script reads the API address from its own address, so the same file works for
  every installation.
- Headers: correct JavaScript type, cache for 1 hour, and a strong version tag so
  browsers refresh after an update.
- Versioned copies are also served at `/widget/v1.js`; sites that want no surprise
  changes use those.
