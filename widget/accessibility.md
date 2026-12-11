# widget/accessibility.md

Some people cannot read moving dots: low vision, some motion-perception conditions,
screen reader users. The widget must not lock them out.

## v0.1 rules

- The canvas has a text label, and the status line is announced by screen readers.
- All controls work with the keyboard, with visible focus.
- When the visitor's system asks for reduced motion, the dots still move (the CAPTCHA
  cannot work without motion) but the instruction line says so, and the alternative
  button is shown first.

## Alternative path (to be designed, see ROADMAP.md)

An "alternative" button that the site owner can turn on. Ideas under study: an audio
challenge, or an email code for sites that already know the visitor. Each one is
weaker against bots than the motion challenge, so it must come with stricter rate
limits and be counted separately in usage.

Honest note: no accessible CAPTCHA today is both easy for everyone and hard for bots.
This file will record the chosen design and its weak points.
