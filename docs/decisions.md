# Decisions

Short records of lasting choices. Add one when you choose a technology, a
rule, or a trade-off that others must follow. Never edit an accepted entry's
decision; supersede it with a new entry.

Format: **D<n>. Title** (status, date). Decision. Why. Consequences.

---

**D3. Roles come from the transport** (accepted, 2026-11-03; refined by D18).
`Daemon::serve(r, w, role)` takes the role from whoever accepted the
connection. The protocol never carries credentials or claimed roles. Adding
a transport means adding verification, not touching session logic.

**D4. One driver per terminal** (accepted, 2026-11-03; refined by D26).
Simultaneous typing is out. The input path stays simple and predictable,
and "who typed that?" always has one answer. Revisit only with user evidence.

**D8. VT parser: one family for daemon and app** (superseded by D14).
The daemon's screen model and the app's renderer must agree, or redraws
look different from live output. Candidates: libghostty-vt (MIT; very
complete, C ABI, needs Zig to build), alacritty_terminal (Apache-2.0; Rust,
widely used). `vt100` (MIT) is in the daemon today for milestone 1 and
should be replaced before the app ships. Decide in milestone 3 with a
comparison spike: correctness on a test corpus, speed, build cost.

**D10. No plugin runtime in 1.0** (superseded by D15).
An embedded scripting runtime that draws UI is a large, permanent API and
a security boundary that's hard to get right with multi-user sessions.
Ship a great fixed UI and a complete CLI first. Revisit after 1.0.

**D11. Permissive dependencies only** (accepted, 2026-11-03; bundled fonts: D20).
Yori may be sold and distributed closed-source. Allowed licenses: MIT,
Apache-2.0, BSD-2/3-Clause, ISC, Zlib, Unicode-3.0, CC0. MPL-2.0 only with
a decision entry. No GPL, LGPL or AGPL. Enforced by `cargo deny`.

**D12. Clean implementation** (accepted, 2026-11-03).
Yori is written from these docs. Don't copy code, text, names, icons or
visual design from other products. Learning from how other tools behave
is fine; reproducing their implementation is not.

**D14. libghostty-vt is the terminal core, in the app and the daemon** (owner decision, 2026-11-03).
Supersedes D8. Ghostty's VT library parses, keeps the screen and
scrollback, reflows on resize, and encodes keys and mouse, in both the
daemon (screens for late joiners) and the app (rendering), so a redraw is
identical to live output. It is MIT licensed and has a C ABI. Consequences:
the build needs Zig; we write our own bindings and wrapper in a
`yori-vt` crate (D12: no copied wrappers), built first in M2 (owner);
`vt100` leaves the daemon in M2. Ghostty comes in as a git
submodule pinned to one commit, with Zig pinned to match.
Rendering on top of it is ours.

**D15. Users can add their own views** (owner decision, 2026-11-03).
Supersedes D10. Extensibility (adding your own agents and your own
views or viewports) is the **last** milestone (M10), looked at after
everything else; the rest of the app is not built on it. Open at its gate:
whether it ships in 1.0 or after (Q-EXT-1), the mechanism (embedded scripting, WebAssembly, or
declarative), what a view may access, how views behave in shared sessions
(whose code runs, and on whose machine), and how they're shared. The
app keeps them among its open questions.

**D18. Roles come from a transport grant** (accepted, owner, 2026-11-04).
Refines D3, whose rule stands. The transport hands `Daemon::serve` a
**grant**, not one role: *Owner of this machine* (the local socket; your
own devices from M4) or *a role in these sessions* (an invite from M4;
the harness's in-process mode now). A connection joins a session and is a
member with the role its grant gives there; one with no grant for a
session is refused before anything about it is sent. Why: an invite
grants a role in one session, while your own device is Owner of the whole
machine. Consequences: messages still never carry a role or a
credential, and adding a transport still means producing a reader, a
writer and a verified grant.

**D20. OFL-1.1 for bundled font files only** (superseded by D32; accepted, owner, 2026-11-04).
Font files Yori ships may be under the SIL Open Font Licence 1.1, which
D11 doesn't list; code never may. Each bundled font is listed in
`THIRD_PARTY_NOTICES.md` with its licence text. Why: almost every good
monospace font is OFL, and OFL lets fonts be bundled with any software,
sold or not, as long as the font isn't sold on its own and keeps its name
and licence; it says nothing about the program it ships with.
Consequences: the app ships JetBrains Mono (regular, bold, italic, bold
italic) for terminals and IBM Plex Sans for the UI, as the designs do;
`cargo deny` is unaffected (fonts aren't crates); D11's list for code is
unchanged.

**D24. A program's own mark may name that program; D12 forbids copying interfaces** (accepted, owner, 2026-11-06).
D12 forbids copying other products' *interface*: their icons for actions,
their layouts, their look. Showing a program's own mark to name that
program, which owner requirement 8 asks for, isn't that. A mark is shipped
only if its owner's published brand terms allow that use, recorded in
the app's `SOURCES.md` beside its icons (where from, the terms, the date
checked), drawn unchanged but for size and the pane bar's dulling. Where
the terms don't allow it, say nothing, or haven't been checked, the
program shows **our own mark**: its letters on a rounded square in its
catalog colours. Program names appear only in the catalog file,
`SOURCES.md` and UI text that names a program, never in code identifiers
or docs prose. The first catalog shipped own marks for every entry, since no terms
had been checked; each official mark
comes in a pull request of its own, with its rasteriser crate checked by
`cargo deny` (D11). What "its owner's published brand terms allow that use" means is a
written check: an official source and the file's hash, terms
that allow naming the program at 12–16 px and allow scaling (and the
pane bar's dulling), quoted in `SOURCES.md`; a repository's licence is
never enough for a trademark, and unclear terms mean our own mark.
*Changed 2026-11-10 (owner):* the brand-terms
condition is dropped. Every catalog program shows its owner's own
published mark, taken only from that owner's site or repository (never
redrawn, never from a third-party icon site), converted mechanically
where it breaks the SVG bounds (a style sheet's rules
written as the presentation attributes they set, an editor's
bookkeeping attributes dropped; the same shapes and colours).
`SOURCES.md` still records each mark's source, its hash and the terms as
checked, so it's on record that they weren't met. Where an owner
publishes no file the app can draw (none at all, or one that breaks the
SVG/PNG bounds or draws nothing solid at 12 px), the program keeps our
own mark (since M5e a stroked spark in its catalog colour, not
letters on a square; an editor the generic code icon) until the owner of
Yori supplies one, or a file of their own in `$YORI_CONFIG_HOME/icons/`
(`.svg` or `.png`) is drawn in its
place. *Updated 2026-11-21 (owner):* marks may be bounded
PNGs (up to 256 KiB, 2048 × 2048 px, decoded with the already-pinned
`png` crate) as well as SVGs, and SVG bounds allow bounded `<mask>` and
safe `<filter>` primitives, unlocking official marks for every shipped
catalog entry.

**D26. Driving is between people, not windows** (accepted, owner, 2026-11-10; refines D4).
D4's one driver is one *person*. Every connection of a machine's owners
(its own socket and each key it trusts as a device) types into a
terminal, and the terminal takes the size of the one that last typed or
resized: on your own there is nothing to take, ask or wait for. With
other people there, one person drives at a time; an Owner takes, an
Editor asks, the driver hands over or back. When the driver goes, nobody
is waited for: the first key from anyone watching who may drive takes
it. Rules that held a terminal for a client that might come back are
removed: each was right for its case, and together they left one person's
own windows locked against each other. "Who typed that?" still has one
answer: a person.

**D32. OFL-1.1 for bundled font files only** (accepted, 2026-12-05; supersedes D20, whose rule it keeps, with the fonts the app ships now).
Font files Yori ships may be under the SIL Open Font Licence 1.1, which
D11 doesn't list; code never may. Each bundled font is listed with its
licence text in the app's notices. Why: almost every
good monospace font is OFL, and OFL lets fonts be bundled with any
software, sold or not, as long as the font isn't sold on its own and keeps
its name and licence; it says nothing about the program it ships with.
Consequences: the app ships JetBrains Mono (regular, bold, italic, bold
italic) for terminals, Manrope (regular, medium, semibold) for the
interface by default, and IBM Plex Sans (regular, medium, semibold) for
the interface as a setting and for the outline of the app's icon;
`cargo deny` is unaffected (fonts aren't crates); D11's list for code is
unchanged.

