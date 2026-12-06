# Daub

A daily paint-mixing puzzle: match the colour on the palette by eye.

**Play:** [https://daub-755.pages.dev](https://daub-755.pages.dev)

![Daub](docs/screenshot.png)

## How it works

Each day everyone gets the same patch of paint, mixed from a set number of drops of five paints: red, yellow, blue, white and black. You tap to add drops to your puddle, use every drop, and check your mix. You get four checks. Nail the recipe for three stars; a near miss still earns one or two. Colours mix like real paint, not light on a screen, and your score is how close the two colours look to the eye. Puzzles get harder through the week — 6 drops early on, 10 at the weekend. You can share a result, or send a friend a challenge colour, without giving the recipe away. Streaks, stats and a swatch book stay on your device, with no account required.

Daily colours are generated in the game itself from the day's date, so there is no separate answer list to leave out of this repository.

## Built with Grok Bot

I'm not a career engineer. I built Daub by directing [Grok Bot](https://grok.com) — the palette, the paint mixing, the scoring, and the daily loop — and shipped it as a static site.

## Tech stack

- A single-page static site (HTML, CSS and JavaScript inlined in `index.html`; no framework, no build step)
- Canvas for the mixed puddle
- A service worker for offline play
- Hosted on Cloudflare Pages

© 2026 Mark Nesz. All rights reserved. Code shared for viewing only; no reuse without permission.
