# Contributing

Full guide lives in [CONTRIBUTING.md](https://github.com/ceqox-software/Zyphora/blob/main/CONTRIBUTING.md). The TL;DR is below.

## Workflow

1. Fork or branch off `main`.
2. Branch name: `feat/<thing>`, `fix/<thing>`, or `docs/<thing>`.
3. Commit messages: imperative mood, sentence case, no Conventional Commits prefix. Match the existing log:
   - `Add post categories with tabbed homepage section`
   - `Drop WordPress comparisons from README`
   - `Fix typo in installation steps`
4. Push and open a PR against `main`.

## Before you push

```sh
npm run astro -- check    # type-check; should report 0 errors
```

There's no test runner, linter, or formatter configured by default. Don't invent script names — install tooling first if you want it.

## Where the rules live

- **Astro / TypeScript / DB conventions** — `CLAUDE.md` and `CONTRIBUTING.md` in the repo. CLAUDE.md is geared at AI assistants but reads fine as a contributor primer.
- **Database changes** — `src/db/schema.ts` is the source of truth. Run `npm run db:generate` to produce a migration; never hand-edit produced SQL files unless you know what you're doing (re-running generate will overwrite manual edits).
- **HTML sanitization** — anything user-authored that becomes raw output must go through `sanitizeHtml()` in `src/lib/posts.ts`. The allowlist is in `src/lib/sanitize.ts`.

## Issue templates

Issue templates live in `.github/ISSUE_TEMPLATE/`. Bug reports want repro steps; feature requests want a problem statement before a proposed solution.

## Code of Conduct

See [CODE_OF_CONDUCT.md](https://github.com/ceqox-software/Zyphora/blob/main/CODE_OF_CONDUCT.md).