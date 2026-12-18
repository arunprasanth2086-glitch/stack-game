# Stack

A nerd-level daily ordering puzzle. Seven items, one hidden number, three checks.

- `public/index.html` is the whole game (no build step).
- Puzzles live in the `PUZ` array inside `public/index.html`, listed in the correct order (top first).
- Day 1 is `LAUNCH` (2026-12-14). Each player gets a new puzzle at their local midnight.
- Monday to Friday are NERD days; Saturday and Sunday are BRUTAL (no yellow hints).

Deploy: Cloudflare Workers static assets via `npx wrangler deploy` (config in `wrangler.jsonc`). Pushing to `main` redeploys.
