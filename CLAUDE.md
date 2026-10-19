# tinwright

The org-wide guide: what's true in every tinwright repo. Each repo's own `CLAUDE.md` says how that
repo works, and where the two disagree, the repo's is the more specific one and wins. Sessions in
`~/tinwright/<repo>` load this file through `~/tinwright/CLAUDE.md`, a one-line import, since this
folder holds the repos but isn't one.

## What tinwright is

Small, free, open-source tools, each doing one job, organized by where a tool runs. Each kind has a
workshop repo: a template and `npm run create`, `npm run check`, real tests, its part of the
tinwright site in English, French and Spanish, and a two-half `CLAUDE.md` (installing a tool for
someone, building one).

| Repo | Holds |
|---|---|
| `ai-apprentice` | Claude Code plugins, skills and mods; the marketplace is named `tinwright` |
| `browser-trinkets` | Extensions for Chrome and Firefox, one manifest for both |
| `bookmarklet-tacks` | Bookmarklets; the catalog site is the installer |
| `cli-toolroll` | CLIs, published as `@tinwright/<name>` from an npm workspace |
| `app-lanterns` | Offline web apps (PWAs), hosted on the catalog site |
| `.github` | The org profile, default community files, and this guide |
| `actions` | Shared GitHub Actions: the private-data guard |
| `tinwright.github.io` | The whole site: the gallery, and every workshop's pages under `/<repo>/` |

## How the repos fit together

- **One site.** `tinwright.github.io` builds the gallery and every workshop's pages, at
  `https://tinwright.github.io/<repo>/`, from a checkout of each workshop: on pushes there, hourly,
  and by hand. A workshop supplies its `site.config.js`, `scripts/items.mjs` `readItems`,
  `scripts/site.mjs` (its nouns, and the `kicker`, `card`, `facts` and `install` hooks) and
  `scripts/rules.mjs` `beforeBuild`/`afterBuild`; the shell, styles and strings live once, in the
  site's `scripts/page.js`. Workshops don't publish Pages of their own. After changing any of
  those workshop files, run `npm test` in `tinwright.github.io`, which builds every page.
- **Shared scripts.** Every workshop's `scripts/` has the same `workshop.mjs`, `create.mjs` and
  `check.mjs`, and `guard.yml` is the same everywhere. A fix to one of them goes into every
  workshop in the same change, or they drift; a repo's own rules go in its `scripts/rules.mjs`,
  never in the shared files.
- **Authors** on a tool's page and its cards ("Made by") are GitHub logins and avatars, from the
  commits to its folder (`tinwright.github.io/scripts/authors.mjs`): through the GitHub API in the Pages build, otherwise
  from noreply addresses in the local history. Names and emails never reach the site, and avatars
  are saved into it, so visitors' browsers never contact GitHub.
- **The guard** comes from `tinwright/actions`. Every repo runs it on `pull_request_target`, so its
  patterns (a secret, never in a repo) reach pull requests from forks; it only reads the change.

## Rules every repo follows

Enforced by `npm run check`, the guard or CI, so they only need knowing:

- No private data anywhere, commits included: no company hosts, internal links, ticket numbers,
  work email addresses or real people's names. Examples use `example.com`, `owner/repo` and
  made-up names. The guard reports where a match is and never what matched; keep it that way.
- No "claude" or "anthropic" in a tool's name.
- Every tool has `README.md`, `README.fr.md` and `README.es.md`, and tests.
- GitHub Actions pinned to full commit SHAs; dependencies pinned to releases at least 7 days old.

Judgement calls, which nothing enforces:

- **Dependencies:** plain Node ESM with JSDoc first. Add a package only when writing it yourself
  would be unreasonable, and say why in the change.
- **Tests run the real thing:** a real browser, a real process, the real Claude Code engine. Mock
  the outside world if you must, never the tool's own code.
- **Permissions and data:** the fewest permissions that work, asked for when needed rather than up
  front. No telemetry, ever. A tool's data stays on the person's device.
- **Translations:** a rough French or Spanish translation beats none. French is France French, with
  a narrow no-break space (U+202F) before `: ; ? !` and inside « »; Spanish is neutral, with ¿ and ¡.
- **Writing:** READMEs and catalog pages are for someone who's never heard of tinwright: what it
  does for them, then how to install it. No team shorthand.

## Things that are easy to break

- A Firefox extension's `gecko.id` (`<name>@tinwright`) and a CLI's package name can never change
  after the first release.
- A plugin's `version` stays unset, so every merge to `main` is an update.
- GitHub Free: Pages needs public repos, and the site build clones every workshop without a token; private repos can't read org secrets, so a
  private repo's `PRIVATE_DATA_PATTERNS` is set on the repo itself.
- `.github`'s defaults (CONTRIBUTING, SECURITY, issue forms, the profile) apply only while it's
  public.

## Commits and releases

- Conventional commits scoped to the tool: `feat(word-count): count selections`. Changelogs are
  built from them.
- A tool's release is a tag `<tool>@<version>` on `main`; the repo's release workflow does the rest.
- Commits are signed, and nothing is committed or pushed without the maintainer's go-ahead.
