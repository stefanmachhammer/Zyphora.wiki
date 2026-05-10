# Configuration

Zyphora is configured entirely through environment variables. Read at startup; no config file.

## Database

| Variable        | Default               | Purpose                                              |
|-----------------|-----------------------|------------------------------------------------------|
| `DATABASE_PATH` | `./data/zyphora.db`   | SQLite file location. WAL mode is always enabled.    |

## Seed credentials

Used by `npm run db:seed` when bootstrapping a fresh database. Have **no effect** once the admin user already exists.

| Variable               | Default                 |
|------------------------|-------------------------|
| `SEED_ADMIN_EMAIL`     | `admin@zyphora.local`   |
| `SEED_ADMIN_PASSWORD`  | `changeme123`           |
| `SEED_ADMIN_NAME`      | `Admin`                 |

For any non-throwaway deploy, override these so production doesn't ship with the well-known default password.

## Production cookie behavior

Zyphora flips the `Secure` flag on its session cookie automatically when running under `import.meta.env.PROD` (i.e. the production build). For HTTPS deployments this is what you want; for local non-HTTPS testing of the production build, you'll need to terminate TLS in front of it (a reverse proxy is typical).

## Where to look in code

- `src/db/client.ts` — reads `DATABASE_PATH`, opens SQLite with WAL + FK enabled.
- `src/db/seed.ts` — reads `SEED_ADMIN_*`.
- `src/lib/auth.ts` — `setSessionCookie` flips `secure` based on `import.meta.env.PROD`.

## Limits worth knowing

| Constraint          | Where it lives                        |
|---------------------|---------------------------------------|
| Media upload max 10 MB | `src/lib/media.ts`                |
| Theme zip 5 MB compressed / 25 MB uncompressed | `src/lib/themes/install.ts` |
| Session TTL 30 days | `src/lib/auth.ts` (`SESSION_TTL_MS`)  |

These are constants, not env vars — changing them means editing the file.