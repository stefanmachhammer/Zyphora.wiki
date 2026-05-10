# Zyphora

A self-hosted CMS for blogs and content sites. Themable, hookable, and easy to run on a single node.

## Quick links

- **[Getting Started](Getting-Started)** — install, first-run, default admin
- **[Configuration](Configuration)** — environment variables
- **[Admin Guide](Admin-Guide)** — tour of the admin UI
- **[Roles & Permissions](Roles-and-Permissions)** — built-in roles, custom roles, permission keys
- **[Themes](Themes)** — writing and installing themes
- **[Architecture](Architecture)** — how the pieces fit
- **[Contributing](Contributing)** — branch and PR conventions

## At a glance

- **Public site** — server-rendered (Astro SSR), styled by the active theme.
- **Admin** — lives at `/admin`, session-cookie auth, Argon2 password hashing.
- **Editor** — TipTap rich-text, server-side HTML sanitization.
- **Content storage** — SQLite (single file under `./data/`), Drizzle ORM, WAL mode.
- **Themes** — runtime-loadable Eta-template bundles with WordPress-style hooks.
- **Roles** — three built-in roles (admin, editor, author) plus custom roles with checkbox-based permissions.
- **Dark mode** — admin UI ships with a light/dark toggle, persisted per-user.

## Requirements

- Node.js `>=22.12.0` (declared in `package.json`)
- Disk space for the SQLite file and uploaded media

## License

GPL-3.0. See [LICENSE](https://github.com/ceqox-software/Zyphora/blob/main/LICENSE).