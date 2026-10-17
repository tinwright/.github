# Contributing

Thanks for helping. Every tinwright repository follows these, unless it has its own
`CONTRIBUTING.md`.

## Ideas and bugs

Open an issue in the repository the tool lives in, using its bug or idea form. One tool per issue.

## Pull requests

1. Each workshop's `CLAUDE.md` is its building guide, for people and for Claude alike. Start a new
   tool with `npm run create -- <name> --description "…"`, which copies the workshop's template.
2. Run `npm run check` and `npm test` before you push. CI runs both, plus a private-data guard.
3. Keep a pull request to one tool, or one change to the workshop itself.
4. Write commit messages as [conventional commits](https://www.conventionalcommits.org), scoped to
   the tool: `feat(word-count): count words in a selection`. Changelogs are built from them.

## What every tool needs

- A `README.md`, plus `README.fr.md` and `README.es.md`. A rough translation is fine; it can be
  improved later.
- Tests that run the real thing: a real browser, a real process, the real engine. Not mocks of the
  tool's own internals.
- The fewest permissions it can work with, and no telemetry.
- No private data: no company hosts, internal links, ticket numbers or work email addresses,
  including in commit messages and authors.
- A name without "Claude" or "Anthropic" in it, so it doesn't read as an official tool.

## Licence

By contributing, you agree that your contribution is released under the repository's licence (MIT).
