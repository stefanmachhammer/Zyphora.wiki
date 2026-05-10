# Admin Guide

The admin lives at `/admin`. Anyone visiting an `/admin/*` URL while logged out is redirected to `/admin/login` (the original path is preserved via `?redirect=`, so post-login lands you back where you were headed).

## Sign in

Use the credentials created by `npm run db:seed`. The first thing you should do on a fresh install is open `/admin/users`, edit your own account, and change the password.

## Layout

The admin shell is a sidebar + content layout. The sidebar can be toggled between full and rail (icon-only) modes; the choice is persisted in a cookie so it survives reloads.

A light/dark mode toggle sits at the bottom of the sidebar. The chosen theme is also persisted in a cookie and read server-side, so first paint matches your last choice — no flash on reload.

## Posts

`/admin/posts` is the list view. Click **New post** to create a draft. Each post has:

- **Title** — also the basis of the auto-generated slug. The slug is uniquified server-side, so duplicates get `-2`, `-3`, etc. appended.
- **Excerpt** — short summary used by the homepage list.
- **Category** — currently `news | travel | gadgets | reviews`.
- **Status** — `draft` or `published`. Drafts are never exposed publicly.
- **Content** — TipTap rich-text editor. The HTML is sanitized server-side on save (DOMPurify allowlist) before it hits the database.

Posts are filtered by author when the editor is signed in as an `author` role; editors and admins see everything.

## Media

`/admin/media` is the upload + library view. Drag-and-drop or click to upload. Files land under `public/uploads/` with random UUID filenames; the `media` table holds metadata (original name, mime type, size, uploader).

- Allowed MIME types and the 10 MB size limit live in `src/lib/media.ts`.
- The `public/uploads/` directory is gitignored.
- To switch to S3/R2, replace `saveUpload` / `deleteUpload` / `publicUrl` in `src/lib/media.ts` — call sites won't change.

## Themes

`/admin/themes` lists installed themes and lets you switch the active one. Themes ship as folders under `themes/<slug>/` outside `src/`. The bundled `default` theme is gitignored-installable but can't be removed from the UI.

To upload a new theme, zip it (with `theme.json` at the top level or under a single wrapper directory) and use **Install theme**. Zip-slip and zip-bomb guards live in `src/lib/themes/install.ts`. See **[Themes](Themes)** for the full theme authoring guide.

> **Heads up:** installing a theme means letting code (templates) run on the server. The upload UI says so. Don't soften that warning.

## Users

`/admin/users` is admin-only. Three actions:

- **Add user** — email, display name, password (Argon2-hashed), role.
- **Update role** — inline dropdown per row. Self-demotion guard prevents you from moving yourself to a role without `manage_users`.
- **Delete user** — refused on your own row. Deleting cascades to the user's sessions.

See **[Roles & Permissions](Roles-and-Permissions)** for what each role can do.

## Roles

`/admin/roles` (visible to anyone with `manage_roles`) lists all roles with their permission counts and current user counts. You can:

- **Create** custom roles with any subset of the seven permissions
- **Edit** custom-role permissions and names
- **Delete** custom roles — blocked while any user is still assigned

System roles (admin, editor, author) appear with a `system` badge and are read-only.

## Settings

`/admin/settings` covers site-level config like title, description, and the active theme. Settings are stored as key/value rows in the `settings` table; reads/writes go through `src/lib/settings.ts`.

## CSRF and form behavior

Astro's Origin-check CSRF protection is enabled. Browser form POSTs are fine. If you ever need to script a POST against admin endpoints (curl, integration test), set `Origin: http://localhost:4321` or you'll get a 403.

After a successful mutation, admin pages redirect with a `?saved=1` / `?created=1` query param to surface a success banner. Mutations are plain HTML form POSTs handled in the page's frontmatter — no Server Actions, no client-side mutation library.