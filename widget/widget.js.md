# widget/widget.js

## On load

1. Find its own address to know the API address.
2. Find every element with the class `motion-captcha` and build one box in each.
   Expose a mount function so single-page apps can add boxes later.

## The box

- A short instruction line (see `i18n.md`).
- A canvas, 260 × 100 drawing pixels shown at 390 px wide (or the container width on
  small screens), with pixel scaling kept sharp.
- A text input: capital letters shown, no autocomplete, no spell check, left to right
  even on Arabic pages, maximum 8 characters.
- A "Verify" button and a "New challenge" button.
- A status line read out by screen readers when it changes.
- A hidden `mc-token` input.
- Direction follows the language (right to left for Arabic).

## Flow

1. Request a challenge with the site key. Credentials are never sent.
2. Load the sprite image. When loaded, start the animation: on each screen refresh,
   frame number = whole part of (seconds since start × fps), modulo frame count;
   draw that slice of the sprite.
3. Pause the animation when the tab is hidden; restart timing when it comes back.
4. On Verify (or Enter): send challenge id and typed answer.
   - Success: put the token in the hidden input, stop the animation, show the
     success text, disable the input and buttons, fire the event and callback.
   - `too-fast`: show "watch a moment" text and load a new challenge.
   - Any other failure: show the error text and load a new challenge (every challenge
     has one try only).
5. Two seconds before the token expires (5 minutes), clear it, call the expired
   callback, and offer a new challenge.
6. Network or 429 errors: show the matching text; do not retry in a loop.

## Size

Under 6 KB after compression. No fonts, no images other than the sprite, no
tracking, no cookies.
