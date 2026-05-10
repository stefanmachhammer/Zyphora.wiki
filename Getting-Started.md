# Getting Started

This walks you through running Zyphora locally on a fresh checkout.

## Prerequisites

- Node.js `>=22.12.0`
- npm (ships with Node)
- Git

## Install

```sh
git clone https://github.com/ceqox-software/Zyphora.git
cd Zyphora
npm install
```

## First-run setup

Zyphora stores data in a SQLite file at `./data/zyphora.db`. Run the migrations and seed before starting the dev server:

```sh
npm run db:migrate    # apply pending SQL migrations
npm run db:seed       # create the bootstrap admin + default settings
```

The seed script is **idempotent** — re-running on a populated DB is a no-op.

### Default admin credentials

Unless overridden via env, the seed creates:

| Field    | Value                  |
|----------|------------------------|
| Email    | `admin@zyphora.local`  |
| Password | `changeme123`          |

**Change the password after first login.**

To override the seed credentials at install time, see **[Configuration](Configuration)**.

## Run the dev server

```sh
npm run dev
```

Then visit:

- Public site: <http://localhost:4321>
- Admin login: <http://localhost:4321/admin/login>

## Production build

```sh
npm run build         # outputs to ./dist/ (Node standalone server)
npm run preview       # node ./dist/server/entry.mjs
```

## Common scripts

| Command                | Purpose                                             |
|------------------------|-----------------------------------------------------|
| `npm run dev`          | Dev server with HMR                                 |
| `npm run build`        | Production build                                    |
| `npm run preview`      | Run the production build locally                    |
| `npm run db:generate`  | Generate a new migration from `src/db/schema.ts`    |
| `npm run db:migrate`   | Apply pending migrations                            |
| `npm run db:seed`      | Seed admin + settings (idempotent)                  |
| `npm run db:studio`    | Open Drizzle Studio (visual DB browser)             |
| `npm run astro -- check` | Type-check the project                            |

There is no test runner, linter, or formatter installed by default.