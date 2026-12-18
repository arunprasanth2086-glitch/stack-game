# Stack

A nerd-level daily ordering puzzle. Seven items, one hidden number, three checks.

- `index.html` is the whole game (no build step).
- Puzzles live in the `PUZ` array inside `index.html`, listed in the correct order (top first).
- Day 1 is `LAUNCH` (2026-12-14). Each player gets a new puzzle at their local midnight.
- Monday to Friday are NERD days; Saturday and Sunday are BRUTAL (no yellow hints).

Deploy: Cloudflare Pages, no build command, output directory `/`.
