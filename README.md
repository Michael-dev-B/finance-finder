# Finance Finder

A ZAR-first personal budget tracker: log income and expenses, split transactions, tag and
categorise them, set budgets and recurring items, and explore the numbers through an
animated 3D/scroll-driven dashboard.

> **Project context.** This is a university capstone project, and also a hands-on testbed for
> learning **Claude Code**: how to plan with it, how to steer it with project rules
> (`CLAUDE.md`), how to use agent **skills** (e.g. design-review skills) and where they help or
> get in the way. The app is real and runnable; the process of building it is part of the
> deliverable.

## Features

- Transactions (income / expense) with categories, category groups, tags and splits
- Income dashboard, monthly summary and month navigation
- Budgets per category and recurring items with an upcoming-spend projection
- Analytics: category breakdown, multi-month trends
- Scroll-driven "journey" UI: Three.js hero/scenes (React Three Fiber), GSAP + Lenis motion,
  with reduced-motion support
- Demo seed: 12 months of realistic ZAR data, generated relative to today

## Tech stack

| Layer    | Tools                                                                   |
| -------- | ----------------------------------------------------------------------- |
| Frontend | React 19, Vite, Tailwind 4, Recharts, Three.js / R3F, GSAP, Lenis       |
| Backend  | Node, Express 4, better-sqlite3                                         |
| Database | SQLite file, plain SQL migrations (`server/src/db/migrations/`)         |
| Tooling  | ESLint 9, Prettier                                                      |

## Getting started

Requires Node 20+.

```bash
cp .env.example .env            # defaults work for local dev
npm --prefix server install
npm --prefix client install
npm --prefix server run migrate # create the SQLite schema
npm --prefix server run seed    # optional: demo data (wipes the DB first!)
npm --prefix server run dev     # API on http://localhost:4000
npm --prefix client run dev     # app on the Vite dev URL
```

Health check: `GET /api/health`.

## Project layout

```
client/   Vite + React SPA  (api/, components/, scenes/, motion/, lib/)
server/   Express API       (routes/, db/migrations/, db/seed.js)
```

API routes: `/api/transactions`, `/categories`, `/category-groups`, `/tags`, `/recurring`,
`/income`, `/analytics`.

### Design rules worth knowing

- **Money is integer cents** end to end; formatted as `R 1 234,56` only in the view layer.
- Dates are stored as ISO 8601 and shown DD/MM/YYYY.
- Components never call `fetch`; everything goes through `client/src/api/`.
- Derived data (totals, monthly summaries) is computed, never stored.

## Learning Claude Code: what this project is exploring

| Practice area           | What I'm trying out                                                        |
| ----------------------- | -------------------------------------------------------------------------- |
| Project rules           | A `CLAUDE.md` of non-negotiables (cents-only money, API boundary, naming)  |
| Plan first              | Written plans before big changes (backlog, 3D/immersive UI plan)           |
| Skills                  | Third-party and custom skills for UI critique/polish, reviewed per task    |
| Subagents / review      | Splitting planning, implementation and code review                         |
| Small, reviewable steps | Conventional commits, feature branches (e.g. `3D-video`), PRs              |

Takeaways so far:

- Rules in `CLAUDE.md` keep generated code consistent, but they only help if they are short
  and specific.
- Skills are best scoped to a phase (UI polish) rather than left on for all work.
- Generated tooling shouldn't be committed by default. A large third-party skill was removed
  from the repo and is now git-ignored; the repo only carries project code.
- Review AI output the same as human output: lint, run it, and read the diff.

## Status and known gaps

- No automated tests yet (backend routes and the money/date helpers are the obvious first
  targets).
- Single user, no authentication, local SQLite only.
- Web only; the 3D scenes are heavy and are lazy-loaded below the hero.

## Scripts

| Where    | Command                          | Purpose                    |
| -------- | -------------------------------- | -------------------------- |
| `server` | `npm run dev` / `start`          | Run the API                |
| `server` | `npm run migrate` / `seed`       | Schema / demo data         |
| `client` | `npm run dev` / `build`          | Dev server / production build |
| both     | `npm run lint` / `format`        | ESLint / Prettier          |
