# Architecture

A 10-minute tour of how Zyphora fits together.

## Stack

- **Astro 6** with the Node adapter, `output: 'server'` — every page is SSR.
- **SQLite** via `better-sqlite3`, accessed through **Drizzle ORM**. WAL mode and FK enforcement are enabled in `src/db/client.ts`.
- **React** is loaded as a single island for the TipTap editor (`client:only="react"`). The rest of the admin is plain Astro.
- **Argon2** (`@node-rs/argon2`) for password hashing.
- **Eta** for theme templates (loaded at runtime).

## Request flow

`src/middleware.ts` runs on every request:

1. Reads the `zyphora_session` cookie.
2. Calls `getUserBySession(token)` — joins `sessions`, `users`, and `roles` so the returned `SessionUser` carries its resolved permission set.
3. Stale or expired sessions are deleted on the spot and the cookie cleared.
4. If the path is under `/admin` (except `/admin/login`) and the user is not authenticated, redirects to `/admin/login?redirect=<path>`.

Pages downstream can read `Astro.locals.user` without re-querying. Authorization (role / permission checks) is per-action — middleware only gates "is anyone logged in?".

## Data layer

- **Single SQLite file** at `./data/zyphora.db` (overridable via `DATABASE_PATH`).
- **WAL mode + foreign keys** enabled in `src/db/client.ts`.
- **Drizzle is synchronous** under the better-sqlite3 driver. The codebase still uses `await db.…` for forward-compat with libsql/Postgres; `astro check` flags these as `ts(80007)` hints — they're intentional, don't strip them.
- **Schema** is `src/db/schema.ts`: `users`, `sessions`, `posts`, `media`, `settings`, `themes`, `roles`. Migrations live in `./drizzle/` (drizzle-kit-generated SQL); the runner is `src/db/migrate.ts`.
- **Seed** (`src/db/seed.ts`) is idempotent — safe to re-run.

## Auth model

- Sessions are random 24-byte tokens (base64url) stored server-side in the `sessions` table with a 30-day TTL.
- Cookie attributes: `HttpOnly`, `SameSite=Lax`, `Secure` in prod, path `/`.
- Passwords go through Argon2id (`@node-rs/argon2` defaults).
- Roles are rows in the `roles` table with a JSON-encoded permission list. Each request joins the user's role and exposes a `permissions` Set on `Astro.locals.user`.

See **[Roles & Permissions](Roles-and-Permissions)** for the full permission model.

## Admin UI conventions

- **Layout** is `src/layouts/AdminLayout.astro` — sidebar + content. Used by every admin page.
- **Mutations** are plain HTML form POSTs handled in the page's frontmatter (`Astro.request.method === 'POST'`). After success, the page redirects with `?saved=1` / `?created=1` to surface a banner. No Astro Server Actions, no client-side mutation lib.
- **CSRF** — Astro 6 ships Origin-check CSRF on by default. Browser POSTs are fine; scripted POSTs need `Origin: http://localhost:4321` or they 403.
- **Editor** is a single React island (`src/components/TiptapEditor.tsx`). It writes its HTML to a hidden form input — the surrounding form posts as if it were any text field.

## Content pipeline

1. Author writes in TipTap.
2. On submit, the form posts the rendered HTML to the page handler.
3. **`sanitizeHtml()` (in `src/lib/posts.ts`)** runs DOMPurify with the allowlist in `src/lib/sanitize.ts` before insert/update.
4. The DB stores already-sanitized HTML.
5. Themes emit `<%~ post.contentHtml %>` — raw, but safe because of step 3.

If you add a new field that holds rich HTML, route it through `sanitizeHtml()`. Bypassing the sanitizer is the only way to reintroduce XSS.

## Media

Uploaded files go to `public/uploads/` with random UUID filenames; metadata lives in the `media` table. The 10 MB limit and allowed MIME types are in `src/lib/media.ts`. `public/uploads/` is gitignored.

To swap to S3/R2, replace `saveUpload` / `deleteUpload` / `publicUrl` in `src/lib/media.ts` — call sites won't change.

## Public site

- The public site is rendered by the **active theme**, not by Astro components. `src/pages/index.astro` and `src/pages/posts/[slug].astro` are thin: they fetch data, then call `renderTheme()` and return the resulting `Response`.
- Routes: `/` (post list, published only), `/posts/[slug]` (post detail). Drafts are never exposed publicly.

See **[Themes](Themes)** for the full theme authoring guide.

## Conventions worth knowing

- **Imports always use explicit `.ts`/`.tsx` extensions** — required by `--experimental-strip-types` (Node 22+) which the seed and migrate scripts use.
- **Slugs** — `slugify()` in `src/lib/slug.ts`; uniqueness handled by `uniqueSlug()` in `src/lib/posts.ts` (auto-suffixes `-2`, `-3`, …).
- **Settings reads/writes** go through `src/lib/settings.ts` (handles upsert).
- **Don't roll your own session/cookie logic** — use `setSessionCookie` / `clearSessionCookie` in `src/lib/auth.ts` so attributes and TTLs stay consistent.

## Decisions made and not yet revisited

- **Themes are runtime, plugins are not (yet).** Themes are uploadable Eta-template bundles loaded at runtime; hooks are a built-in registry that core code (and a future plugin loader) can register against. Uploaded JavaScript is deliberately not loaded from theme zips. A real plugin system is a separate decision with its own threat model.
- **No comments, taxonomies, or pages-vs-posts distinction yet** — only `posts`. A "pages" type is a natural next step (same shape, different routing).
- **Sessions are stored in SQLite, not signed JWTs** — single-node deploys only. Horizontal scaling means moving sessions to Redis or switching to a stateless token strategy first.