# Roles & Permissions

Zyphora ships with a permission-based role system. Three system roles are seeded on first migration; admins can create any number of additional roles by combining the seven permission keys.

## Permission keys

| Key                 | What it gates                                                |
|---------------------|--------------------------------------------------------------|
| `manage_users`      | Access `/admin/users` — create, delete, reassign user roles. |
| `manage_roles`      | Access `/admin/roles` — create, edit, delete custom roles.   |
| `manage_posts_any`  | Edit any post regardless of author.                          |
| `manage_posts_own`  | Edit posts authored by the user.                             |
| `manage_media`      | Upload and delete media.                                     |
| `manage_themes`     | Install, switch, and uninstall themes.                       |
| `manage_settings`   | Edit site-level settings.                                    |

These keys are declared once in `src/lib/auth.ts` (`PERMISSION_KEYS`). Adding a new permission means adding it there and wiring it into the relevant page's gate.

## System roles

System roles are seeded by migration `0003_hesitant_mongu.sql` and **cannot be renamed, edited, or deleted from the UI**. The lock prevents an admin from accidentally removing `manage_roles` from their own role and locking everyone out.

| Role     | Permissions                                                          |
|----------|----------------------------------------------------------------------|
| `admin`  | All seven permissions.                                               |
| `editor` | `manage_posts_any`, `manage_posts_own`, `manage_media`               |
| `author` | `manage_posts_own`, `manage_media`                                   |

## Custom roles

Anyone with `manage_roles` (admins by default) can visit `/admin/roles` and create custom roles. A role has:

- **Name** — display label (max 50 chars)
- **Slug** — URL-safe identifier; auto-derived from the name if left blank
- **Permissions** — any subset of the seven keys

### Editing

Custom roles can be renamed and have their permissions changed at any time. Permission changes take effect on the next request — sessions don't need to be invalidated because permissions are loaded fresh on each request via the session lookup.

### Deletion

A role can only be deleted when **no user is currently assigned to it**. The role-detail page shows the assigned-user count and disables the delete button when it's nonzero. Reassign users via `/admin/users` first, then come back to delete.

## How permission checks work

`src/middleware.ts` runs on every request and resolves the session cookie into `Astro.locals.user`. The lookup (`getUserBySession`) joins the user's role row in the same query, so `Astro.locals.user.permissions` is a `ReadonlySet<string>` ready for direct checks.

Pages check via the helpers in `src/lib/auth.ts`:

```ts
import { hasPermission, canManageUsers, canEditPost } from '../lib/auth.ts';

// generic
if (!hasPermission(Astro.locals.user, 'manage_themes')) return new Response('Forbidden', { status: 403 });

// pre-baked
if (!canManageUsers(Astro.locals.user)) return new Response('Forbidden', { status: 403 });

// per-resource
if (!canEditPost(Astro.locals.user, post)) return new Response('Forbidden', { status: 403 });
```

`canEditPost` is the only helper that takes a resource: it returns true if the user has `manage_posts_any`, OR if they have `manage_posts_own` AND `user.id === post.authorId`.

## Self-demotion guard

When updating your own user row, the `/admin/users` page refuses to move you to a role without `manage_users`. This stops you from accidentally locking yourself out of the page that lets you fix it.

## Adding a new permission

1. Add the key to `PERMISSION_KEYS` in `src/lib/auth.ts`.
2. Add a label to `PERMISSION_LABELS` so the role-edit checkbox has a human name.
3. Wire the gate where you want it — typically `if (!hasPermission(user, 'your_new_key')) return new Response('Forbidden', { status: 403 });` at the top of an admin page's frontmatter.
4. Visit `/admin/roles` and tick the new permission for whichever roles should have it. Existing role rows aren't auto-updated.