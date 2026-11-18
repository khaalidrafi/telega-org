# HUMANS.md

A guide for human developers who did not write this code and want to
understand, navigate, and safely develop it. Written from a fresh read
of the sources (2026-11-18). Everything below is verifiable in the
files named.

## What this is

telega-org is a single-file Emacs Lisp package (`telega-org.el`,
~1050 lines) that replaces telega's chat list (the root buffer of the
Telegram client) with a plain Org outline in a buffer named
`*Telega Org*`. Each chat is exactly two lines: a level-2 heading
(title plus `:unread:N:` / `:mention:N:` / `:mute:` tags) and one
preview line (time, direction arrow, one-line last message). Level-1
headings are groups. The point is cheap redraws on weak hardware
(phones, tablets, old laptops) and calm use: no avatars, no buttons,
no per-chat redisplay timers.

It replaces the chat list only. RET hands the chat to telega's own
chat buffer (`telega-chat-with`), where typing happens; telega-org
never re-implements conversation rendering. The repo also carries
ORG-CHAT-STANDARD.org (v1.1), the shared grammar standard this
package follows and that sibling packages (emacs-purple's discord UI,
lark-org) also follow; this file is the standard's home.

It is an add-on by law: telega is deliberately NOT in
Package-Requires. All telega entry points are `declare-function`
forms at the top of the file, so the package loads without telega and
the byte compiler catches an upstream rename (a warning fails
`make compile`).

## Mental model

Three layers, all in one file:

1. Reading telega. `telega-org--chats` reads the known chats through
   telega's public API (`telega-chats-list`, `telega-filter-chats`,
   `telega-sort-chats`), applies the title filter
   (`telega-org-filter-regexp`), and sorts by
   `telega-org-chat-sort-criteria`.
2. Grouping and line rendering. `telega-org--group-chats` buckets
   chats into `telega-org-groups` (an alist of group title to telega
   match expression, a temex; first match wins; a nil temex is the
   catch-all; unmatched chats are not shown; empty groups get no
   heading). Each chat becomes two lines of Org text via
   `telega-org--chat-lines` (heading + preview).
3. Buffer and incremental updates. `telega-org-mode` is derived from
   `org-mode`; `telega-org-refresh` draws the whole list. telega's
   update hooks (chat-update, chat-created, chat-post-message,
   user-update, ready, chats-fetched, kill) queue dirty ids; after
   `telega-org-idle-delay` (0.4 s) of idle time, `telega-org--flush`
   either patches just the changed two-line blocks in place or does a
   full refresh when a chat moved between groups, the order is dirty,
   or the whole list is flagged.

The incremental path is the performance story: five hash tables keyed
by chat id hold the current chat plists, the buffer bounds of each
chat's two lines, the last rendered text, the group title each chat
sits under, and the dirty set. A chat is redrawn in place only if its
group did not change and its rendered text differs
(`equal-including-properties`, so face changes count too).

Data flow for a refresh: hooks -> `telega-org--chat-dirty` (records
the fresh chat plist and flags the id) -> idle timer ->
`telega-org--flush` -> `telega-org--update-chats` ->
`telega-org--update-chat` (in-place patch) or `telega-org-refresh`
(full redraw, caches cleared).

On top of the buffer sit Org integrations that add no rendering code
of their own: a `telega:` Org link type (follow, store, complete,
export), a `telega-org` dynamic block, Org's sparse tree over the
tags (C-c /), and Org's column view (c).

## Code map

| File / symbol | Role |
| --- | --- |
| `telega-org.el` | The whole package |
| `declare-function` block (top of file) | The entire telega public API this package may call |
| `telega-org-groups` (defcustom) | Group definitions as (TITLE . TEMEX); configuration, not code |
| `telega-org--count`, `telega-org--title`, `telega-org--tags`, `telega-org--time`, `telega-org--message-text`, `telega-org--preview`, `telega-org--heading`, `telega-org--chat-lines` | Per-chat line renderers |
| `telega-org--chats`, `telega-org--group-of`, `telega-org--group-chats` | Chat list reading and grouping |
| `telega-org--chats-cache`, `telega-org--locations`, `telega-org--rendered`, `telega-org--groups`, `telega-org--dirty`, `telega-org--dirty-all` | The five hash tables plus flag behind incremental redraw |
| `telega-org-refresh`, `telega-org--insert-chat`, `telega-org--update-chat`, `telega-org--update-chats`, `telega-org--flush`, `telega-org--schedule`, `telega-org--chat-dirty`, `telega-org--all-dirty` | Full and incremental rendering, idle batching, hook entry points |
| `telega-org--nearest-id`, `telega-org--chat-at-point`, `telega-org--unread-regexp`, `telega-org--unread-pos`, `telega-org--first-unread` | Locating the chat at point (text property `telega-org-id`) |
| `telega-org-open`, `telega-org-switch-chat`, `telega-org-mark-read`, `telega-org-filter`, `telega-org-quit`, `telega-org-next-chat`, `telega-org-previous-chat`, `telega-org-jump-to-unread`, `telega-org-sparse-tree`, `telega-org-columns` | The verbs (commands bound in `telega-org-mode-map`) |
| `telega-org--touch-device-p`, `telega-org--setup-touch`, `telega-org-tap`, `telega-org--tap-mouse`, `telega-org--mark-read-mouse` | Touch adaptation (tap opens, long press marks read) |
| `telega-org-mode`, `telega-org-mode-map`, `telega-org-list` | The derived mode, its keymap, and the entry command |
| `with-eval-after-load 'telega` block | Wiring the telega hooks (only after telega loads) |
| `telega-org-link-follow/store/complete/export`, `telega-org--link-path`, `org-link-set-parameters` | The `telega:` Org link type |
| `org-dblock-write:telega-org`, `telega-org-insert-chat-list` | The dynamic block |
| `test.el` | 38 ERT tests; telega's public API stubbed with `cl-letf`, no telega, no network |
| `Makefile` | `compile` and `test` targets |
| `ORG-CHAT-STANDARD.org` | The shared standard (v1.1) this package implements; sections 1-8 define the law |
| `README.org` | User-facing doc (keys, install, touch) |
| `AI-REVIEW.org` | Reviewer notes: fixed bugs and what to re-review |
| `CANDIDATES.org`, `GLM53-DISPATCH-PROMPT.md` | Crew/process docs (context, not code) |

## Core algorithms

- Idle-batched updates. TDLib reports updates one chat at a time and
  a sync can report hundreds, so hooks only mark dirty and schedule
  one idle timer (`telega-org--schedule` keeps at most one pending).
  After 0.4 s of idle, `telega-org--flush` applies everything queued.
- In-place two-line patch. `telega-org--update-chat` looks up the
  buffer bounds of the chat's two lines; if the group title changed
  or the bounds are missing it flags a full redraw, otherwise it
  compares the new lines against the stored rendered text with
  `equal-including-properties` and, when different, deletes and
  reinserts just that region, then re-applies the `telega-org-id`
  text property. Point and window start are untouched.
- Grouping. `telega-org--group-chats` builds fresh (TITLE TEMEX
  REVERSED-CHATS) buckets per group (never `push`es onto the user's
  alist), walks the chats in display order, puts each chat in the
  first bucket it matches (nil temex matches everything), reverses,
  and drops empty buckets. Chats keep display order inside their
  group.
- Wrap-around unread jump. `telega-org-jump-to-unread` runs
  `re-search-forward` over the unread/mention tag regexp in two
  passes: from the line after point to the end, then from the top.
  A match only counts when it sits on text carrying the
  `telega-org-id` property (`telega-org--unread-pos`), so a chat
  title that literally contains " :unread:" cannot be jumped to.
- Adjacent chat motion. `telega-org--move-chat` steps off the current
  line first (so a search does not re-match the same heading), then
  searches for the next `** ` heading; hitting the end wraps to
  point-min. Plain text search instead of Org's motion commands
  because Org renames those between releases.
- Title/tag/time rendering. The title drops telega's badges
  (`telega-chat-title` with NO-BADGES) and all text properties, so no
  backend face rides into the buffer. Tags come from
  `telega-chat-match-p` (mute) and TDLib counters. Time formatting
  reuses telega's own `telega-date-format-alist` (today / within a
  week / old), never a second private format. A message with no text
  renders a kind word derived from its content type ("messagePhoto"
  becomes "Photo").
- Link handling. A chat is a number in TDLib, so a link is just
  `telega:42`. Following looks the id up with `telega-chat-get` and
  errors clearly when unknown. Export maps to a t.me URL for the
  HTML, LaTeX and Texinfo backends; ASCII prints the link as spelled.
  `telega-org--link-path` tolerates a `::msgid` suffix (kept for the
  future, unused: opening a message needs a telega internal).

## Invariants and gotchas

- Exactly two lines per chat, heading then preview. This fixed
  geometry is what lets one chat be patched without moving anything
  around it. Break it and incremental redraw corrupts the buffer.
- The `telega-org-id` text property covers only the heading portion
  of the two lines. `telega-org--nearest-id` looks one line up from a
  preview line, which is how the preview becomes clickable. Code that
  strips text properties breaks chat lookup.
- `telega-org--count`: TDLib omits zero values rather than sending
  them, so every counter read is `(or (plist-get ...) 0)`. Never read
  a TDLib counter with plain `plist-get`.
- The defvar `telega-date-format-alist` needs its docstring: without
  one the variable is not special, and a test that let-binds it under
  lexical binding hides it from the renderer. This was a real bug
  (see AI-REVIEW.org). Same rule for any new defvar.
- The sort criteria list is spelled out in this package rather than
  read from telega, because telega-org loads before telega. If you
  change telega's completing sort, copy it here.
- `telega-org--groups` (the hash) stores the group TITLE; the update
  path compares it against `(car (telega-org--group-of chat))`.
  Comparing anything else silently forces a full redraw every flush
  (also a fixed bug).
- Touch keybindings are installed into the shared
  `telega-org-mode-map` once per Emacs session when a touch device is
  detected, guarded by a `lookup-key` check, and never unbound.
  Desktop keymaps in an already-running Emacs are never touched.
- Hooks are added inside `with-eval-after-load 'telega`, not at load
  time, so the package never defines telega's hook variables first.
- `telega-org-refresh` clears all caches and rebuilds; it also keeps
  point on the chat that was at point (by id), else on the first
  unread chat when `telega-org-focus-unread` is set, else point-min.
- Buffers are read-only (a defcustom) with undo disabled; the update
  path inserts through `inhibit-read-only`. Org's refilling and
  aligning would otherwise fight the renderer.
- `q` buries the buffer; it never kills telega underneath.
- Text from telega (titles, message text, the pin symbol) always gets
  `substring-no-properties` before insertion, so telega's faces do
  not override this package's faces.
- No CI workflow file exists in this repo; the Makefile targets are
  the canonical check.

## Developing

Commands (from the Makefile; EMACS overrides the binary, default
`emacs`):

    make compile   # byte-compile with warnings as errors
    make test      # ERT: emacs --batch -L . -l test -f ert-run-tests-batch-and-exit
    make clean     # remove .elc files

The test suite (38 tests) stubs every declared telega function with
`cl-letf` inside the `telega-org-test--with-stubs` macro; no telega
install, no Telegram account, no network is needed. When adding a
telega call to the package, declare the function at the top and stub
it in the macro, or the tests will fail with a void-function.

Requires Emacs 28.1+ and telega at runtime (any install source: MELPA,
distribution, checkout).

Branch law: `ai/main` is the integration trunk; work lands there.
Conventions to preserve: the ORG-CHAT-STANDARD v1.1 grammar (this
repo hosts the standard; sections 3, 7, 8 define the list grammar,
verbs, and buffer hygiene), the add-on law (telega never in
Package-Requires), and the two-line-per-chat geometry.
