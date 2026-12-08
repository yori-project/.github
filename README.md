# Yori's template

Yori is three repositories: `yori-daemon` (the daemon on each machine and
`yori`, the command line), `yori` (the desktop app) and `yori-relay` (the
relay). This repository is what they hold alike. It has two jobs.

## The project's community files

GitHub shows this repository's contributing guide
([CONTRIBUTING.md](CONTRIBUTING.md)), security policy
([SECURITY.md](SECURITY.md)), issue templates and pull-request template
(in `.github/`) on every repository of the project that has none of its
own. They are written once, here, and say nothing that holds for only one
repository.

## What every repository copies

Each of the three is built and checked from its own clone, with nothing
outside it: it uses another repository only as a published package, a
crate by its name and version or a released program, never by a path or
a link into its files. So what they share is copied into each, never
linked, and each copy is that repository's own from then on. They copy
these kinds of files:

- **The rules**: how a stage is gated, designed and built
  ([stage-gates.md](docs/stage-gates.md)), with the templates for a gate
  and a design; the engineering standards
  ([standards.md](docs/engineering/standards.md)) and the testing rules;
  and the agents' guides to the triage labels and the domain docs.
- **The product's own words**: what Yori is, its principles, its scope,
  and the vocabulary every repository uses in code, messages and docs
  ([product.md](docs/product.md)).
- **The licence**: `MIT OR Apache-2.0`, its two texts, which every
  repository and every crate it publishes carries.
- **The toolchain**: the pinned Rust toolchain and formatter settings, the
  dependency policy that keeps every dependency permissive, the files git
  ignores, and the scripts every repository's recipes use (the capped
  scope tests run in, the compiler wrapper that shares compiled
  dependencies, and finding the crates a branch changed).
- **The static builds' toolchain**, copied only by the repositories that
  build static Linux programs: the crate that installs the pinned Zig, the
  wrappers that make Zig the C compiler, and musl's copyright, which those
  builds ship.

What differs by repository is never here: each keeps its own README,
rules for agents, docs index, decision log, roadmap, gates and designs,
recipes and configuration.

## Changing a shared file

A change to a rule or a tool that holds for every repository is made
here, and each repository takes it into its own copy in a change of its
own, checked there by its own `just check`. A change that holds for one
repository is made only in that repository's copy.
