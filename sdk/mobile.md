# sdk/mobile.md

For Android, iOS and Flutter apps.

- Show the challenge in a web view that loads a small page from the website's own
  domain containing the widget; listen for the verified event and pass the token to
  the app.
- The app sends the token with its API request; the app's **backend** verifies it.
  The secret key never goes into the app, because apps can be unpacked.
- A native widget (drawing the sprite in a native view) is on the roadmap.
