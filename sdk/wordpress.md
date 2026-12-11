# sdk/wordpress.md

A small plugin is planned (see ROADMAP.md). What it must do:

1. Settings page: API address, site key, secret key (stored in options, shown masked).
2. Add the widget to the login, register, lost-password and comment forms, and to
   popular form plugins through their hooks.
3. On submit, verify the token on the server before WordPress processes the form.
   On failure, stop with a clear error message in the site's language.
4. Skip the check for logged-in administrators only if the owner turns that on.
