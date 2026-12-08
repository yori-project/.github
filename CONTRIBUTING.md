# Contributing to Yori

Yori is built in three repositories: `yori-daemon` (the daemon and `yori`,
the command line), `yori` (the desktop app) and `yori-relay` (the relay).
Each holds its own docs, roadmap, gates and decisions; this guide holds
for all three.

## Start with an issue

A bug, a question or an idea starts as an issue in the repository it
concerns, from its templates. Say what you saw or want in the words of
the vocabulary ([product.md](docs/product.md)). A security problem never
goes in an issue: [SECURITY.md](SECURITY.md) says how to report it
privately.

## How a change is made

Nothing is built on an assumption ([stage-gates.md](docs/stage-gates.md)):

1. **A locked gate.** Work on a milestone starts only once the owner has
   answered every question its gate asks and locked it. An issue can
   carry a bug, a question or a proposal, but it is built only once a
   locked gate covers it. What the gate doesn't answer is asked of the
   owner, never guessed.
2. **A design first.** A task's design, `docs/designs/<task>.md`, is
   written and reviewed by someone who didn't write it before its first
   line of code: its promises, its state, its messages and how it fails.
3. **One task, one branch, one pull request.** Tests and scenarios come
   first and are seen failing; a bug fix comes with a test that failed
   before it.
4. **The rules.** The engineering standards
   ([standards.md](docs/engineering/standards.md)) and the testing rules
   ([testing.md](docs/engineering/testing.md)) hold for every change. Build
   from the project's own docs: don't copy code, text, names, icons or
   visual design from other products. Only permissive dependencies are
   taken, and `cargo deny` checks it. Run everything with `YORI_HOME` set to
   a scratch folder, never your real one.
5. **Docs move with code.** A change in behaviour updates the doc that
   describes it in the same pull request.

## Checks

There is no CI: you run the checks, and the pull request says what you
ran. Before opening it, `just check` once (format, lints with no
warnings, tests, `cargo deny`), and once each the scenarios and smoke
checks the change touches. A test that passes only some runs is a bug,
fixed and never re-run until it passes. A change to docs alone needs
none of them.

## The pull request

Its template asks for what changed for users, the scenarios or tests that
prove it, and the checks you ran, with the gate and design it builds.
Commit messages are lowercase conventional commits, one line each
(`fix: a terminal keeps its title across a restart`).

## Licence

Yori is licensed `MIT OR Apache-2.0`, at the user's choice
([LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE)). What you
contribute is licensed the same way, with no other terms; opening a pull
request says you agree to that and that the work is yours to give.
