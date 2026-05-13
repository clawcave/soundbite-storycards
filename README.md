# Soundbite Storycards

A playful interactive storyteller where users build short branching tales by arranging “story cards” (characters, settings, conflicts, twists) and recording optional 5–10 second voice soundbites per card. The app renders the story as a clickable flow map with preview playback, lets users reorder/branch nodes via drag-and-drop, and exports/imports stories as JSON; everything is saved locally in localStorage. Includes a small prompt generator (random card suggestions + constraints like “only 6 cards” or “must include a twist”) to spark quick sessions and keep scope tight.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
