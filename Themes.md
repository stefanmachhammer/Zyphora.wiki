# Themes

The public site is rendered by the **active theme**, not by Astro components. `src/pages/index.astro` and `src/pages/posts/[slug].astro` are thin: they fetch data, then call `renderTheme()` and return the resulting `Response`.

## Where themes live

Themes are folders under `themes/` at the project root, **outside `src/`**. This is deliberate — Vite/Astro doesn't bundle them; they're loaded at runtime so user-installed themes don't require a rebuild.

```
themes/
  default/              ← bundled, ships in-repo
    theme.json
    templates/
      index.eta
      post.eta
    assets/
      style.css
      app.js
  my-theme/             ← user-installed, gitignored
    theme.json
    templates/
    assets/
```

The `themes` DB table mirrors what's on disk (synced on every `listThemes()` call); the active theme is stored in `settings` under `active_theme`.

## `theme.json` manifest

```json
{
  "slug": "my-theme",
  "name": "My Theme",
  "version": "1.0.0",
  "author": "Your Name",
  "description": "A short description of the theme."
}
```

`slug` must match the directory name. `version` is informational.

## Templates

Templates use [Eta](https://eta.js.org/) with `useWith: true` and `autoEscape: true`. The render context type is `RenderContext` in `src/lib/themes/types.ts`.

### Required templates

- `templates/index.eta` — homepage / post list
- `templates/post.eta` — single post detail

### Render context

Inside a template you have access to:

```ts
{
  site: { title, description },
  posts: Post[],         // index.eta
  post: Post,            // post.eta
  asset: (path) => string,  // builds /themes/<slug>/<path>
}
```

`Post` carries `id`, `slug`, `title`, `excerpt`, `contentHtml`, `category`, `publishedAt`, etc.

### Outputting post content

```eta
<%~ post.contentHtml %>
```

`<%~ %>` emits raw HTML. **This is safe only because the HTML is sanitized server-side on write** (see `src/lib/posts.ts` and `src/lib/sanitize.ts`). Never bypass the sanitizer.

## Hooks

WordPress-style filter and action hooks live in `src/lib/themes/hooks.ts`:

```ts
addFilter(name: string, fn: (value, ...args) => value, priority?: number)
applyFilters(name: string, value, ...args)

addAction(name: string, fn: (...args) => void, priority?: number)
doAction(name: string, ...args)
```

Lower priority runs first. Default priority is `10`.

The renderer calls:

| Hook            | Type   | Signature                              |
|-----------------|--------|----------------------------------------|
| `the_title`     | filter | `(title: string, post: Post) => string` |
| `the_content`   | filter | `(html: string, post: Post) => string`  |
| `posts_list`    | filter | `(posts: Post[]) => Post[]`             |
| `post_render`   | action | `(post: Post) => void`                  |

Hooks are wired by core code only — Zyphora deliberately does **not** dynamically import JavaScript from uploaded theme zips. That would be RCE-by-design.

## Theme assets

Files under `themes/<slug>/assets/` are served by `src/pages/themes/[theme]/[...path].ts`. Reference them in templates via the context's `asset()` helper:

```eta
<link rel="stylesheet" href="<%= asset('style.css') %>" />
<script src="<%= asset('app.js') %>"></script>
```

The asset route is path-traversal-safe — only files inside `assets/` are reachable. `theme.json` and `templates/` stay private.

## Installing a theme zip

The admin UI accepts a `.zip` containing `theme.json` at the top level (or nested under a single wrapper directory). The installer:

- Limits the zip to **5 MB compressed** and **25 MB uncompressed**.
- Refuses zip-slip paths (entries that escape the target directory).
- Refuses zip-bombs (high compression-ratio archives).

These guards live in `src/lib/themes/install.ts`.

> **Trust model:** installing a theme = letting it run code on the server (templates are evaluated server-side). The admin UI tells the operator this. Don't soften the warning.

## Switching themes

Set the active theme via `/admin/themes` or directly in the `settings` table (`active_theme = '<slug>'`). The next request uses the new theme.