# Architecture

Reference for how the theme is built and laid out. The rules for working in the repo are in
`CLAUDE.md`.

## Stack

A Hugo theme, targeting **Hugo extended 0.164+**. No JavaScript framework, no CSS framework, no
build step beyond Hugo itself.

- **Templates** — Go templates under `layouts/`, using the template system Hugo introduced in
  0.146: page-level templates sit at the `layouts/` root (`baseof.html`, `home.html`, `page.html`,
  `section.html`, `taxonomy.html`, `term.html`), composable pieces in `layouts/_partials/`, render
  hooks in `layouts/_markup/`. There is no `_default/` directory and no `index.html`.
- **Styles** — hand-written CSS under `assets/css/`, concatenated, minified and fingerprinted by
  Hugo. Design tokens are CSS custom properties; see `docs/DESIGN.md`.
- **Scripts** — small vanilla-JS modules under `assets/js/`, bundled and deferred. Every one of
  them must be optional: the site works with JavaScript disabled, minus search.
- **Demo and test bed** — `exampleSite/`.
- **Distribution** — git submodule or Hugo Module, consumed as `theme = "northlight"`.

## Security scope

**Mostly not applicable, and here is why.** This is a static site theme. It has no server, no
auth, no database, no user input, and no network surface at runtime. A general security baseline
targets projects with a network or data surface; most of it has nothing to bite on here.

## The three test layers

`make check` runs the first two. `make fuzz` is separate, because it builds a site per case.

| Layer | Catches | Cannot catch |
|---|---|---|
| `tests/run.sh` | A feature disappearing, a default flipping, an invariant dropped | Anything on a page nobody wrote an assertion for |
| `tests/structure.py` | Malformed markup, duplicate ids, unlabelled controls, heading skips, dead internal links — on **every** page | Anything that is valid HTML but wrong |
| `tests/fuzz.py` | A shortcode parameter that accepts hostile input, or silently accepts invalid input | Anything not reachable through a shortcode parameter |

## Directory layout

```
.
├── CLAUDE.md              # rules for AI agents working in this repo
├── README.md              # the pitch, install, and the config the theme cannot start without
├── BACKLOG.md             # known gaps deliberately left for later
├── theme.toml             # Hugo theme gallery metadata
├── Makefile               # every workflow, containerised
├── docs/
│   ├── SPEC.md            # what the theme must do, from the audit of the previous theme
│   ├── BUILD-PLAN.md      # ordered build phases with verification steps
│   ├── DESIGN.md          # design tokens: type, colour, spacing, motion
│   ├── FEATURE-SURVEY.md  # candidate features, with status and rejections
│   ├── AUTOMATION.md      # CI, the quality audit, branch protection, releases
│   └── architecture.md    # this file
├── design/
│   ├── northlight.html    # the approved visual target (single file, self-contained)
│   └── explorations/      # ten rejected directions, kept for context
├── layouts/               # the theme itself
├── assets/{css,js}/       # hand-written CSS and vanilla JS
├── static/                # files copied verbatim
└── exampleSite/           # demo site and integration test
```

## The name

The name refers to north light: the soft, even, neutral light from a north-facing window that
has no glare and stays consistent all day. That is the design brief in three words.
