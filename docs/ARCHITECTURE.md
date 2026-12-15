# Architecture

> **Out of date since τ 0.16 (2026-11-24).** This document describes tau-code 0.8.1 against τ 0.14's
> serve protocol 0.11: a WebSocket daemon of many sessions, the epoch/seq replica, panels and
> requests. τ 0.16 replaced that wire. The port (built against protocol 1, then protocol 2 for
> τ 0.17, 3 for τ 0.18 and now 4 for τ 0.19, over `tau serve`'s HTTP edge) is on `master`, merged
> from `feat/http-edge-client`: see README.md ("The wire") and ROADMAP.md. Sections 1–8 and 15 no
> longer describe the code; the UI and packaging decisions (§9 onward) are kept for their
> reasoning. The extension's port (Phase R) is §16; protocols 3 and 4 are §17 to §19.

**Status: both hosts speak `tau serve` (0.8.1, alongside τ 0.14.1).** The web
client and the VS Code extension are clients of τ's daemon; the Node connection
server and the stdio runner that stood between them and `tau --mode rpc` are
deleted. A browser tab, a VS Code panel and `tau --connect` attached to one
session see one tree and can each drive it. Chat, the conversation tree, flows,
`@file` completion, extension requests and the model picker all work over the
daemon. The editor integrations (jump-to-edit, diff views) are designed for and
not built; §7.1 says what τ still discards.

Provenance: every claim about τ's wire in this document was measured against
the daemon in `~/Development/agent-harness-py`. The serve protocol's version and
counts are not written here: they are the **Counts** line of
`docs/SERVE-PROTOCOL.md` in that repository, which is generated from τ's
protocol dataclasses, and `packages/protocol/src/generated.ts` is generated from
the same source (§3). Claims about VS Code come from its published API
documentation, and were checked in VS Code and VSCodium with the built `.vsix`
installed.

Sections 9 onward are dated, and describe decisions as they were made; where a
later section undid an earlier one, the earlier one says so.

---

## 1. What τ provides: `tau serve`

τ's daemon owns sessions and streams their trees to any number of clients over
a WebSocket: one JSON-RPC 2.0 message per text frame (since protocol 0.8), a
`hello` first, then requests answered by id with a `result` or an `error`
whose integer code is RPC's own (`ERROR_CODES`), and events pushed per attached
session as `event` notifications. `docs/SERVE-PROTOCOL.md`
and `docs/serve-protocol.schema.json` in τ's repository are its reference; both
are generated, and τ's test suite fails if either is stale. **This client adds
no request and changes nothing in τ**, and where it needed something τ did not
have, τ grew it (TAU-SERVE.md §7.3 records which).

The shape that everything here rests on:

- **A session is a log of entries, and a client holds a replica of it.**
  `attach` answers with a snapshot (or, on a reconnect within the same epoch, a
  replay); `entry_open`, `entry_append` and `entry_final` events then apply by
  id, last write wins, keeping the first position. Every message is an entry
  the moment it exists, so a client never pulls a transcript.
- **A session has cursors.** Each is a leaf in the tree with its own model and
  busy state, and `cursors` events carry the whole set. Two heads on one
  session share the head cursor by default and so share one conversation; a
  parallel turn is a cursor opened on purpose.
- **Everything else is a request at a cursor**: submit, abort, move, set the
  model, answer an extension, and `perform` -- an allowlist of the backend's own
  operations (navigate, elide, branch, paste, compact, extension enable and
  reload...), so a head reaches what the TUI reaches by the same names.

### 1.1 A chat head needs nothing new

Submit, stream, abort, switch model, open and fork sessions, compact, walk and
edit the tree, answer an extension: all on the wire.

### 1.2 What the wire carries now that RPC did not

RPC's rule was that nothing unbounded is pushed, so its events carried identity
and a bounded delta, and a head pulled `get_messages` at turn end. The daemon's
log events carry whole entries -- the one place a client can learn a message --
and that changes the store from a hybrid into a replica (§4). Tool arguments are
on `tool_execution_start`, so a running tool is drawn with what it was given.

Streaming text is still bounded: `agent_event` carries the RPC wire's projected
deltas (`block_type`, `replace`), not the cumulative message the core emits per
chunk, which would make a reply's bytes quadratic in its length.

### 1.3 Commands: three kinds, and no list of names

The vocabulary is the attached session's `surface.commands` -- every built-in
and every extension command, each with `origin` (where the NAME came from) and
`flow` (whether the command declares what it takes) -- built by the same code
RPC's `get_commands` uses. **Nothing in `packages/ui/src/commands.ts` enumerates
τ's vocabulary.**

| shape | how it runs here |
|---|---|
| `flow: true` | stepped through `next_step`; each unbound argument is rendered from its `domain`; the finished `Ready` goes back through `perform_ready`, which performs it exactly as a typed command would be |
| a view (`tree`, `extensions`) | opens this head's own panel |
| everything else | through `submit` with `expand_commands`, the one door the input hooks and the extension lock sit behind |

Every door answers with the same four-armed `DispatchedCommand`: `Performed`
is done; `FlowStep` asks for the next argument; `View` opens a panel; `Ready` is
one of the two mutations that move a HEAD to another session (`fork`,
`switch_session`), which the daemon hands back because only the head can move
itself.

An unknown `/word` is none of these and reaches the model as prose. That is τ's
rule, not a fallback added here, and the popup says so.

`perform_ready` is what keeps this file free of a mutation table. A flow's
`Ready` names a backend mutation; over RPC each was a verb this head called by
name. Over serve not every mutation is a request (`set_model` is its own
request, `fork` is the head's), so a client calling them by name would need a
table from mutation to request -- a copy of τ's vocabulary. The daemon already
knew how to perform a `Ready`, so it does.

### 1.4 Completion

`/command` is computed **in this client**, from `surface.commands`, with τ's
own `resolve_command` rule: a case-sensitive prefix on the first word.

`@file` is computed **by τ**, through `complete_path`, against the session's cwd
on the daemon's machine. A browser has no filesystem; the VS Code extension host
has one, but under Remote SSH or a devcontainer it may not be the daemon's. The
directory τ completes against is the one `expand_attachments` then reads, so a
path the popup offers is a path the submission attaches, and what expansion
did is reported on the submission's `submission_start` event -- `unresolved`
and `failures` are both shown, because τ reports them on purpose.

---

## 2. Layering

```
                      ┌───────────────────────────────┐
                      │       @ffwf/tau-code-ui       │  React, no host imports
                      │ Daemon · SessionStore · views │
                      └───────────────┬───────────────┘
                                      │ Transport (one frame per message)
                      ┌───────────────┴───────────────┐
                      │    @ffwf/tau-code-protocol    │  isomorphic
                      │ generated types · ServeClient │
                      │           · Replica           │
                      └───────────────┬───────────────┘
             ┌────────────────────────┴───────────────────────┐
             │                                                │
   WebSocketTransport                                RelayTransport
   (packages/web)                                    (packages/vscode webview)
             │                                                │
             │                                     extension host: DaemonRelay
             │                                     (`ws`, numbered connections)
             │                                                │
             └──────────────────── tau serve ─────────────────┘
                     (also: tau --connect, tau serve --tail)
```

One rule makes this work: **`@ffwf/tau-code-ui` is handed a way to open a
`Transport` and never learns which kind.** It imports neither `vscode` nor
`ws`. It is handed a way to OPEN one rather than one, because a connection is
one transport's lifetime and a head outlives several -- a daemon restart, a
laptop lid, the 4000 close the daemon sends a client that fell too far behind.

`Daemon` (`ui/src/daemon.ts`) owns the link: hello, a reconnect with backoff,
and on reconnect a re-attach from the replica's held `epoch` and `since`. Three
refusals are final rather than retried, because a retry would repeat them: a
protocol mismatch, a missing or wrong token, and a host saying there is nothing
to dial. `SessionStore` (`ui/src/session.ts`) is one attached session: the
replica, which cursor this head drives, and the live view of that cursor's turn.

### 2.0 The relay rule: a request is answered, never dropped

`ServeClient.request` has **no deadline**, deliberately: `submit` answers when
the submission ENDS, a turn later, and a timeout would cancel real work. The
price is that a dropped request is indistinguishable from a slow one, forever.

The VS Code extension host is a relay, and a relay can have nothing behind it:
no τ installed, `tau serve -d` failing, a daemon that went away. It does not
answer requests on τ's behalf; it CLOSES the connection with the reason, and a
close rejects every pending request with that sentence. A connection that
cannot be dialled at all closes with `CLOSE_NOTHING_TO_DIAL` (4900, a relay's
code the daemon never sends), so the client stops retrying and the panel shows
the sentence. A frame for a connection that is no longer open gets the same
close, never silence.

The reason is durable, not a message: `RelayTransport` holds a close that
arrives before anyone is listening -- the page has loaded, the client has not
registered yet -- and delivers it on registration. The bug this replaced was a
panel reading `connecting` forever while the log held the reason.

### 2.1 Why there is no server of our own

There used to be one: a Node hub that owned a `tau --mode rpc` child, served
the web build, and multiplexed browsers onto it. It existed because τ had no
way to share a session between processes. τ has one now, and it does the hub's
three jobs better: it owns sessions rather than a child process, it multiplexes
WRITERS through cursors rather than only viewers through one id-rewriting pipe,
and it serves the web client from `serve.web_root` on its own port, so the page
and its socket are one origin. The hub was deleted rather than kept as a
compatibility layer, because a second path to the same session is the drift
this repository exists to avoid.

### 2.2 What the extension has that the web client does not

Ranked by how hard each is to reproduce outside an editor:

1. **The remote split.** VS Code's Webview API always renders on the user's
   local machine, even from a `workspace` extension. The extension host runs
   where the files are, and so the daemon it starts (`tau serve -d`) runs there
   too. The webview never dials the daemon; the host does, from Node, and
   relays. So the agent runs over SSH, in WSL, in a devcontainer or in a
   Codespace, with the panel local, and nobody writes a socket transport for
   it.
2. **Editor context as a submission source** -- the selection, the active file,
   the current diagnostics. Designed for, not built.
3. **Placement, identity and lifecycle** -- an activity-bar view that survives
   restarts, with settings and commands in the places users look. A restored
   tab re-attaches to the session it was on: the session is the daemon's, so a
   window reload loses nothing.
4. **Theme.** `--vscode-*` CSS variables mean the user's theme applies with no
   theming code. `packages/ui/src/styles.css` declares each colour as a
   `--vscode-*` variable with a standalone fallback, so one stylesheet serves
   both hosts.

### 2.3 Finding the daemon: one command, no second copy of τ's config

The extension's whole discovery is `tau serve -d --json`. τ resolves the
address (flag, else `serve.listen` in its config, else its default), probes it
with a real hello, and either reports the daemon already there or starts one
and waits for it; it prints one `ServeStarted` object either way. The extension
does not read `~/.tau/config.json` and does not know τ's default port. A second
copy of that logic is how a panel dials 8256 while the user's daemon listens on
8300, finds nothing, and starts a second daemon over the same session store --
two writers on one session, which is the one thing τ's design forbids.

Which τ runs `-d` is `runtime.ts`'s decision (§14): the bundled runtime, a
configured path, or PATH. A daemon that is already running is used whichever τ
started it, and the hello names its version, so the "two τs disagree" banner
compares against the τ actually answering.

---

## 3. Code generation

`npm run generate` runs `tau serve --schema` from the installed τ -- the JSON
Schema (2020-12) τ renders from its protocol dataclasses -- and writes
`packages/protocol/src/generated.ts`: one type per `$def`, a `Requests` map and
a `Results` map keyed by request type, an `EventData` map keyed by event kind,
and the protocol version and default port. `npm run check:protocol` regenerates
and fails if the committed file differs, so drift is a build failure rather than
a runtime surprise.

It reads the installed τ rather than a path into a τ checkout, so the check is
against the daemon this client will dial, and no sibling-repository path is
written into this one.

**The emitter refuses what it does not understand.** It handles the keywords
τ's schema uses and throws on anything else, naming the path and the keyword;
it never emits `any` to get past a construct. The same rule covers the
receiving half of the wire, which is where it matters most: a request whose
`$def` does not say what it answers (`x-result`), or an event without a typed
`x-data`, is refused rather than typed `unknown`. A result typed by hand in
this repository would be a claim about τ that nothing checks.

**Requests are closed, answers are open.** τ's request `$def`s say
`additionalProperties: false`, matching the daemon's parser, so a misspelt field
is a compile error here rather than a `bad_request` at runtime. Everything the
daemon sends is open, so a field τ adds later is tolerated rather than fatal.

---

## 4. The conversation store is a replica

`Replica` (`protocol/src/replica.ts`) is the daemon's rule, implemented once:
a snapshot replaces it, an entry event sets by id keeping the first position, a
`seq` already applied is dropped, and a skipped `seq` or a changed epoch is a
GAP -- something was missed, so the session store re-attaches from what it holds
rather than trusting anything after it.

**The transcript is the path, not the context.** It is the parentId walk from
this head's cursor to the root, which is what the TUI's transcript renders under
`--connect`. Compaction, elision and branch summaries change what the MODEL
reads from that point on; they are drawn where they happen, with the summary,
and the conversation before them stays visible. The tree browser is where the
splice is shown.

Two sources, and where they meet:

- **The replica is the durable view.** A finished message is an entry.
- **`agent_event` is the live view**, filtered by `cursor_id` so a parallel turn
  on another cursor never paints into this one. `delta` folds into the text a
  reader watches appear; a running tool shows its arguments.

They meet at one entry: `"status": "incomplete"`. While this head's cursor is
busy, that is the message being written, and the live blocks stand in for it.
Once the cursor is idle, it is an INTERRUPTED message -- the process died or the
turn was aborted mid-write -- and it is drawn as one, never as a finished answer.

Two details are load-bearing, as they were before:

- **`replace: true` resets the accumulator** rather than appending: the delta is
  the block's entire new value. Getting this backwards produces text that
  doubles itself, which reads like a model fault. Tested.
- **A busy cursor queues** (`multitask_strategy: "enqueue"`): a prompt sent
  during a turn runs after it, as its own turn. It replaced `reject`, which
  bounced the second message. A parallel turn is a different act -- a cursor of
  its own -- and is asked for, never inferred.

---

## 5. Security

The daemon owns this, and tau-code relies on it rather than re-implementing it.

- **Origin.** A browser's WebSocket handshake is not subject to the same-origin
  policy, so without a check any page the user has open could drive a
  tool-running agent on `127.0.0.1`. The daemon refuses a handshake whose
  `Origin` is present and is neither its own `Host` nor listed in
  `serve.allowed_origins`. Comparing against the request's own `Host`, not the
  bind address, is what keeps `docker run -p 9000:8256` and `ssh -L` working;
  the same lesson the old hub learned (it is recorded in its history). A client
  that sends no Origin -- the TUI, the VS Code extension host, Node scripts --
  passes.
- **Same origin by construction.** `tau serve` hosts the web client from
  `serve.web_root` (or `--web-root`) on its own port, so the page's socket is
  same-origin with nothing configured. A page served from elsewhere -- a Vite
  dev server -- needs its origin in `serve.allowed_origins`, and the web client
  takes `?daemon=HOST:PORT` to dial it.
- **Token: opt-in.** `serve.token` makes the daemon require it in `hello`. That
  is τ's decision and the default is none. The web client sends `?token=` from
  its URL in `hello` (never in the socket URL), the extension sends its
  `tau-code.token` setting, and an `UNAUTHORIZED` refusal asks for one rather
  than retrying.

There is no TLS. A daemon bound beyond loopback is exposed to whatever can
reach it, and that is the daemon's configuration to make.

---

## 5.1 Sessions are shared, by construction

There used to be a section here about pointing the RPC child and the TUI at one
session directory with `--session-dir`, because the two defaulted to different
stores. There is one store now -- the daemon's -- and every head on it,
`tau --connect` included, lists the same sessions across every working
directory. The picker groups them by cwd, this head's first, because a session's
cwd is where its tools run and two sessions with the same first line in two
projects are different conversations.

A session is created when the reader SENDS, not when a panel opens. The RPC
child wrote a session the moment it started, so a user who opened the panel
four times had four empty sessions; opening a panel is not starting a
conversation.

## 6. Forward compatibility

- **Version negotiation.** `hello` names the protocol this client was generated
  against; a mismatch is refused by the daemon, and the client closes and says
  which side to upgrade rather than discovering it on the first failing
  request. The version is read off `generated.ts`, never written as a literal.
- **Additive fields are tolerated.** Everything the daemon sends is typed open.
- **Nothing caches the tip.** A cursor's leaf is whatever the last `cursors`
  event said; the store displays it and every request names a cursor, never a
  leaf this head remembered.

---

## 7. What has to change in τ

Both differentiators are blocked on τ, not on this repository. Both are
testable in Python with no extension in existence.

### 7.1 File-change records

The data for jump-to-edit and diff views is computed and discarded.

All eight built-in tools set `result_dict["details"]`. Nothing reads it:

1. `_execute_single_tool` (`agent_loop.py:1611`) reads `content`, `is_error`,
   `terminate` off the returned dict. `details` is dropped here.
2. `AgentToolResult` — the type the loop carries — has no `details` field.
3. The `tool_result` hook event hardcodes `"details": None`, so an extension
   cannot recover it either.

`EditTool` runs `_generate_diff` on every call and the result is unreachable the
moment it returns. No head has ever rendered a diff, because no head has ever
been given one.

**The fix is smaller than it looks.** `ToolResultMessage.details` already exists
on τ's model and already defaults to `None`. The message schema has the slot;
the loop's intermediate carrier does not. So the chain is two links — add
`details` to `AgentToolResult`, pass it through — and persistence follows,
rather than being a session-log schema change.

Two things still need real work before a diff view is possible:

- **`_generate_diff` is not a unified diff**, despite its docstring. No hunk
  headers, no line numbers, no elision; it emits every unchanged line of the
  file prefixed with two spaces. There is nothing to jump to.
- **It desynchronizes on any line-count change.** On a mismatch it emits one
  `-`, one `+`, and advances *both* indices. No LCS step. Since `edit` replaces
  `old_string` with `new_string`, an insertion renders the entire remainder of
  the file as `-`/`+` pairs.
- **`write` records no before-content** (`{path, lines, bytes}`), so a write
  over an existing file is unreconstructable. Plumbing cannot fix that one.

Design position, not yet built: persist structured change facts — path, ranges,
and enough content to reconstruct before and after — never a rendered diff
string. The head renders. And host capabilities should be intents (`reveal(path,
range)`, `show_diff(change_id)`), never `vscode.diff` calls: VS Code delegates
to its diff editor, a browser head renders inline, and the TUI renders what it
can.

### 7.2 Tree verbs — **done**, and it took a wider read than predicted

`commit_branch` and `paste_subtree` moved off `TauBackend` into
`tau_agent_core.tree_ops` in τ 0.9.8, along with `navigate`,
`summarize_and_navigate` and `elide_span`. `get_tree` and `get_entry` arrived in
0.10.1, and §12 below is what this repository built on them.

**The read is wider than `ConversationTree.tree()`**, and that is worth recording
because the prediction here was that it would not be. `TreeNode` carries id,
parent, kind, role, preview and is-leaf: enough to draw a tree, and not enough to
colour one. Every zone in τ's `docs/TREE-EDITOR-MANUAL.md` §7 reads a fact off
the RAW entry, and no verb hands a raw entry over — so a head with only the shape
would have to re-derive the fold's boundary from an anchor's position, the tool
pairing from message bodies it had not pulled, and the copyable kinds from a
tuple it had copied out of τ's source. `get_tree` carries them per node instead.

VS Code's native `TreeView` API is still an unexpectedly good fit for the
gestures: `canSelectMany`, `TreeItemCheckboxState` with
`manageCheckboxStateManually`, and `TreeDragAndDropController` map onto marks,
selection and paste without a webview. **It was not the option taken**, and the
reason is §12.1.

---

## 8. Order of work

MVP-0 and the two τ changes share no files and can run in parallel.

**MVP-0 — chat, both hosts, no τ changes.** Done in this scaffold.

**MVP-1 — the differentiators.** In τ first (7.1 and 7.2), then the UI: a
`TreeView` in VS Code, a drawn tree in the browser, and `reveal` / `show_diff`
as host capabilities with visible capability negotiation.

The extension comes last, and by then it is mostly rendering.

---

## 9. Artifacts and names (0.2.0)

### 9.1 Three artifacts, and npm is not one of them

> **0.6.0:** `@ffwf/tau-code-server` no longer exists (§2.1), so the one
> package anyone would have installed from npm is gone with it. The image is now
> τ plus the built web client, with no Node at all (§15).

`ffwf-tau-code-<version>.vsix`, `ffwf/tau-code:<version>`, and this checkout.
`scripts/package.sh` builds the first two and publishes nothing.

Nothing here goes to npm. That is a decision, not a gap. Publishing the five
workspace packages would mean five versions to keep in step, a scope to
maintain, and — for `@ffwf/tau-code-server`, the only one anyone would install —
an `npx` path that still leaves the user to install τ separately. The container
answers that same want in one command and makes the working directory explicit,
which for an agent is the thing that most needs to be explicit. If the npm path
is ever wanted, the blocker that used to exist is already gone: see 9.3.

Because nothing here goes to npm, the five packages depend on each other by
`"*"` and not by version. An exact pin looks tidier and is a trap: it links the
workspace sibling only while the two numbers happen to agree, and the moment a
release bumps one of them npm stops linking and starts fetching a version that
is not in the registry and never will be. That is what `"0.3.0"` pins did after
the 0.4.0 bump — `npm ci` on a fresh clone failed with `404 Not Found`, and so
did the image build, which runs `npm ci` in its first stage. A working
`node_modules` on the machine where the bump happened is why it went unnoticed:
the symlinks npm had already made stayed valid. `"*"` cannot drift.

### 9.2 Three namespaces, deliberately not unified

| Namespace | Value | Where it binds |
|---|---|---|
| npm workspace names | `@ffwf/tau-code-*` | `import` statements, `package.json` |
| VS Code extension ID | `ffwf.tau-code` | the Marketplace, `--install-extension` |
| Extension settings and commands | `tau-code.*` | a user's `settings.json` |
| Marketplace display name | `tau code` | the listing title, the editor's extension list |

They look like they should be one string and they are not. An extension name
may not contain `@` or `/`, so the scope cannot appear in the ID. And the
settings namespace is the one thing here a user has typed into a file of their
own, so renaming it would silently drop their configuration — it is left alone
on purpose.

The display name is the odd one, and it cost a failed publish. It is the only
name here that is **not scoped by its publisher**: `ffwf.tau-code` is ours the
moment we own `ffwf`, but a display name is unique across the entire Visual
Studio Marketplace, so `tau` was refused as taken and owning the publisher did
nothing about it. Nothing can check this before uploading — the marketplace
search API ranks results rather than indexing display names, and a check that
answers "probably free" is worse than no check. Open VSX does not enforce the
rule at all, so that leg would have succeeded on its own and left the two
listings under different titles.

The scope `@ffwf` rather than a flat `ffwf-tau-code-*` prefix is the one
reservation decision. The npm organisation is claimed and covers `@ffwf/*`
forever, so no future package under it needs its own reservation. The publisher
name `ffwf` on the Visual Studio Marketplace and the namespace `ffwf` on Open
VSX are two further registries where the same word had to be claimed separately.
`scripts/reserve-names.sh` handles the separate, smaller job: the unscoped names
someone could otherwise publish. Its placeholders contain a README and no code,
and it publishes only with `--publish`.

### 9.3 The web build now ships inside the server package

> **Superseded in 0.6.0.** There is no server package. `tau serve` hosts the
> web build from `serve.web_root` or `--web-root` (§5), and the image passes
> `--web-root` its own copy. What follows is the history.

`DEFAULT_STATIC` used to resolve to `../../web/dist-web` — a sibling workspace.
That path exists in a checkout and nowhere else, so the server could not have
been packaged or containerised as it stood. `packages/server/copy-web.mjs` now
copies the built client into `packages/server/dist-web` at build time, and the
root `workspaces` array lists `packages/web` before `packages/server` so npm
builds them in that order.

The CLI also refuses to start when the resolved static directory has no
`index.html`. Without that, a missing web build produced a server that answered
every page with a 404 and reported the reason in a browser tab rather than in
the terminal that started it.

### 9.4 Two marketplaces, one archive

`scripts/publish-extension.sh` publishes to the Visual Studio Marketplace and to
Open VSX. VSCodium, and every other build that cannot use Microsoft's
marketplace, reads Open VSX; publishing to only one of them means half the
editors this extension claims to support cannot install it.

Both get the **same file**. `vsce publish --packagePath` and `ovsx publish
<file>` each read the manifest out of the `.vsix` rather than off disk, so the
two listings cannot drift, and `packages/vscode/package.json` can stay marked
`private` — which is what stops an accidental `npm publish` of an extension into
a scope that holds libraries.

Three things had to exist before a listing was worth publishing, and none of
them was needed to build a `.vsix`:

- **A README inside the extension package.** The listing page is that file. The
  `.vsix` had none, so the page would have been blank.
- **A `repository` field.** `--allow-missing-repository` had been papering over
  its absence. It is gone from the package script, and the publish script
  fetches the URL before uploading: a listing that links to a 404 can only be
  fixed by publishing again, and a version number cannot be reused on either
  marketplace.
- **`.vscodeignore` actually excluding the source map.** It listed `**/*.map`
  and shipped the map anyway. vsce applies every negation after every ignore
  regardless of the order in the file, so the `!dist/**` line at the bottom
  re-included it. Nothing excluded `dist`, so that line was never needed;
  removing it took the archive from 82 KB to 69 KB.

**A version tag publishes (2026-10-18).** `release.yml` calls `publish.yml`
once the GitHub release exists, and that job downloads the release's own files
and hands them to the same script — all of them: `ffwf.tau-code` and every released
`ffwf.tau-runtime` target (four as of 0.9.0, §14.8), which each marketplace files as one
platform-specific version. The script reads every file's identity (publisher,
name, version, target) out of its manifest and refuses a set that is stale,
duplicated or missing a target, before anything is uploaded.

- **One job per marketplace, not fail-fast.** They fail independently — the
  displayName rule above is Microsoft's alone — so Open VSX can succeed while
  the Visual Studio Marketplace does not. `--skip-duplicate` makes re-running
  the failed job the whole recovery.
- **The tokens are environment secrets.** `VSCE_PAT` and `OVSX_PAT` live in the
  repository's `marketplaces` environment, whose deployment policy admits `v*`
  tags only, and each job is handed only its own. The Azure DevOps token
  expires within a year; a publish that starts failing `verify-pat` is that.
- **vsce and ovsx are pinned** in the script, because they are handed the
  tokens.
- **A tag older than `publish.yml` cannot publish this way**: dispatch reads
  the workflow from the tag. v0.6.0 is such a tag.

Run by hand, the script still publishes `./ffwf-tau-code-$VERSION.vsix`, or the
files it is given.

### 9.5 What is claimed, and what it took (2026-09-02)

| Registry | Held | How |
|---|---|---|
| npm organisation | `@ffwf` | claimed by hand; covers `@ffwf/*` forever |
| npm packages | `ffwf-tau`, `-llm`, `-agent-core`, `-coding-agent`, `-jmfts`, `-code`, and `tau-code` | `scripts/reserve-names.sh --publish` |
| PyPI | `tau-code`, `ffwf-tau-code` | the same script |
| Visual Studio Marketplace | publisher `ffwf`, extension `ffwf.tau-code` | `scripts/publish-extension.sh` |
| Open VSX | namespace `ffwf`, extension `ffwf.tau-code` | the same script |

The seven npm placeholders are each published and then deprecated, so npm prints
the notice on any install. That is the whole point: someone who arrives by a
typo is told at once rather than left holding an empty package.

Two credential rules cost a failed run each, and neither is discoverable from
the error alone:

- **npm rejects a CLI publish under 2FA.** A password login is not enough. The
  publish needs a **granular access token with "bypass 2FA" enabled**, written
  to `~/.npmrc` as `//registry.npmjs.org/:_authToken=`. `npm login` puts a
  different token on that same line, which is why the failure reads as a
  permission problem rather than a missing credential.
- **PyPI cannot scope a token to a project that does not exist.** The first
  upload of a new name has to come from an **account-scoped** token, which can
  write to every project on the account. Narrow it or revoke it afterwards. τ's
  own releases are unaffected: they use Trusted Publishing from CI and read no
  token from a laptop.

## 10. Rendering the transcript (0.3.0)

### 10.1 Markdown, and who gets it

The model writes Markdown and means it. Until 0.3.0 the transcript showed the
characters, so a table was a wall of pipes and a fenced block was indented
prose. `packages/ui/src/markdown.tsx` renders it with `react-markdown` and
`remark-gfm`.

**Per role, not globally.** The agent's text and its reasoning are Markdown. A
user message is not: it is shown as the characters that were typed, so a `*` in
a filename stays a `*` and the `<attachment>` block τ expanded from an `@file`
stays visible. Tool results are neither — they are a program's stdout and
`tau-pre` already renders them as one. The rule is that the transcript must not
disagree with the wire, and only one of the three roles wrote Markdown on
purpose.

**No HTML string, ever.** `react-markdown` builds a React element tree, so a
`<script>` in a model's answer cannot become a script node. The alternative —
a Markdown-to-HTML library plus a sanitiser plus `dangerouslySetInnerHTML` —
makes the sanitiser the only thing standing between the model and the DOM. The
webview's CSP stays a second line of defence rather than the first, and the
browser client, which has no editor to inherit a policy from, gets the same
guarantee for free.

**Raw HTML is rendered as literal text, not dropped.** This is the one custom
plugin. Without `rehype-raw`, `react-markdown` discards `html` nodes silently,
and τ's own attachment vocabulary is `<attachment>` and
`<reference filename= path= size= reason=>` (FILE-ATTACHMENTS.md §2) — so the
default would erase, from the transcript, the block that says what was actually
sent to the model. `literalHtml` converts those nodes to text before they can be
dropped. `packages/ui/test/markdown.test.mjs` pins both halves: the attachment
block survives, and `<script>` does not become an element.

**Two things are deliberately absent.** Remote images render as links, because
the webview's `img-src` allows only the extension's own directory and `data:`,
so an `<img>` would be a broken-image icon. And code is not syntax-highlighted:
VS Code publishes theme variables for editor chrome but not for token colours,
so any palette shipped here would be our colours sitting inside the user's
theme. Code blocks take the editor font and `--vscode-textCodeBlock-background`.

The library costs **152.6 kB minified, 47.2 kB gzipped**, measured by bundling
`react-markdown` + `remark-gfm` alone with React external. The webview bundle is
330.67 kB / 103.45 kB gzipped with it in.

### 10.2 A growing message cannot be re-parsed on every delta

The cost is in the Markdown parse, not in React. Measured with `remark-parse` +
`remark-gfm` + `remark-rehype` on representative prose — paragraphs, a fenced
block, a list:

| message | mdast + hast | + React to string |
|---|---|---|
| 2 KB | 6.2 ms | 5.9 ms |
| 8 KB | 15.0 ms | 19.6 ms |
| 20 KB | 53.8 ms | 66.2 ms |

A 20 KB answer arrives as roughly a thousand deltas. Parsing each one is about a
minute of blocked main thread on a single message.

The finished transcript above the live block is not the problem: `Markdown`
memoises on the text, so the messages that stopped changing return a cached
element even though the whole `Transcript` re-renders on every delta. Only the
message still growing defeats that, because every delta is a new string.

There is **no incremental parse to reach for**. An unclosed fence earlier in the
text changes how the tail parses, so the prefix is not stable and a
parse-only-the-last-paragraph scheme would be wrong exactly when a model is
writing code.

So `LiveMarkdown` **samples**, and derives the rate from what the last render
actually cost: the next one is scheduled `cost × 3` later, clamped to
33–500 ms. A fixed interval is wrong at both ends — 100 ms wastes the thread on
a short message and still burns half of it on a long one. Timing the previous
render bounds the parse to about a quarter of the main thread at any length.
The last value is never dropped: when the deltas stop, the pending text is one
timer away, and `agent_end` replaces the live block with the durable message
anyway.

Rejected: rendering the live text as plain and switching to Markdown at
`agent_end`. It is cheaper and it reflows the entire answer at the one moment
the reader has started to read it.

### 10.3 The panel lands on the session list

> **0.6.0:** the cause below is gone with the RPC child. A session is created
> when the reader SENDS (§5.1), so opening a panel writes nothing; the panel
> lands on the picker when it has no session to show, and the composer offers
> to start one in the workspace folder.

**τ writes a session to its store when the agent starts, not when the first
message is sent.** Measured: six files in
`/tmp/.tau-1000/sessions/--home-john-Development-tau-code--`, each 320 bytes and
two lines — a `session` header and a `model_change` entry — one per time the
panel was opened. `SessionManager.new_session` creates the file and appends the
header immediately, and every head shares that path.

The consequence is a picker filling with rows that are indistinguishable from
each other, because opening the panel is not the same act as starting a
conversation. `Chat` now separates them: on the first `get_messages` after
connect, a session with no user message opens the picker instead of an empty
transcript, with one sentence saying why and a **Start here** button that
dismisses it.

Three details that each have a wrong version:

- **The test is a user message, not a message count.** A fresh session is not
  empty on the wire — it carries the system prompt, and τ's store adds a
  `model_change` entry before a word is typed. Counting messages calls that a
  conversation.
- **`ConversationState.loaded` had to exist.** `messages: []` means both "not
  asked yet" and "an empty session", and those want opposite treatment. The
  flag separates them rather than leaving whoever renders to guess.
- **Decided once, on the first pull.** Re-deciding would reopen the picker every
  time `new_session` empties the transcript — the one moment the reader has
  already said what they want.

This is a frontend decision about where to land, and it does not stop the empty
files accumulating. The τ-side fix is to defer the file until the first append,
which changes `new_session`'s contract for every head (`--continue`, `fork`,
`list_sessions`, and the TUI's own picker all assume the path exists) and is
therefore τ's call, not this repository's.

### 10.4 The webview service worker error is VS Code's

"Error loading webview: Could not register service worker" is
[microsoft/vscode#125993](https://github.com/microsoft/vscode/issues/125993),
open since 2021 and labelled `upstream`/`chromium`. Chromium fails to register
the service worker VS Code puts behind the `vscode-webview` scheme — visible in
the editor's own process arguments as `--service-worker-schemes=vscode-webview`
— and every webview in that window then fails, Markdown preview and the Jupyter
panes included. A second editor already running makes it more likely, which is
why installing into VS Code and VSCodium side by side finds it.

**There is no port involved and nothing here to configure.** The extension opens
no socket: the panel is a `vscode-webview://` document and the transport is
`postMessage` through the extension host (§2). The web client's fixed 8791 is a
different program, and a second instance of it would fail to bind rather than
producing this. The workaround is **Developer: Reload Window**.

## 11. The model picker (0.3.0)

The status bar showed which model was running and offered no way to change it.
τ has had both verbs since Tier B, so this is entirely a client-side gap:
`get_models` enumerates the config names, `set_model` installs one by name.

### 11.1 A name is not an id, and neither can be derived from the other

> **0.6.0:** still true, and now simpler to honour. A cursor reports its model
> by config NAME (`CursorState.model`), and `attach` carries every name with what
> it resolves to, so the active row is found by name and §11.2's matching is no
> longer needed: an alias of the running model is shown as a hint instead
> (`aliasesOf`). A switch is per cursor and takes effect on its next turn.

`set_model` takes a config NAME — a key in `~/.tau/config.json`'s `models` map.
`get_state` reports the running model as an `{id, provider}` projection, which
is what a name RESOLVED to. In this repository owner's own config `local-llm`
resolves to `qwen38-27B`. The two strings are unrelated.

So the status bar keeps showing the **id** (that is what is running, and it is
the only thing τ reports about it), and the picker lists **names**, each with
the `provider/id` it resolves to underneath. Showing both is the point: a
reader picking `local-llm` should be able to see it means `qwen38-27B` before
clicking.

### 11.2 Why "active" is a list and not a row

`get_models` does not flag which entry is active, and τ's own protocol notes say
why — two config names may alias one model, and a startup `--model provider/id`
is an ad-hoc model with no config key at all. `activeNames` in
`packages/ui/src/models.ts` therefore returns every name whose `id` AND
`provider` match, and the panel renders three different facts:

| matches | what the panel does |
|---|---|
| 1 | marks that row `active` |
| 0 | says the running model has no config entry, and that switching away from it is one-way — `set_model` cannot bring it back |
| ≥2 | marks all of them, and says which one is active is not something τ reports |

Guessing a single row would be a fabrication in the second and third cases, both
of which a real config reaches. The provider is part of the comparison because
the same id served by two providers is two models — τ's notes record that a
cross-provider switch is where an auth error surfaces.

`context_window` is read off the wire and then dropped. τ assigns every config
entry the same 128000 today, including the active one, so the numbers carry no
difference; displaying them would invite a comparison the child does not make.

### 11.3 No capability gate, unlike `@` completion

> **0.6.0:** there is no call to gate: the models arrive in the `attach`
> answer. τ's refusals are still shown verbatim.

`@` completion checks the peer's command list for `complete_path` before
offering anything, because it has to decide before the reader types and a
silently wrong completion is invisible. The picker does not, because the reader
clicks and gets an answer: a τ without `get_models` produces the one visible
sentence `describe` already writes for `METHOD_NOT_FOUND`. One path, and every
refusal is on screen.

The refusals that matter are τ's, and all are shown verbatim:
`TURN_STILL_RUNNING` (the rows are disabled while a turn runs, and a line says
what is waiting), `SESSION_NOT_PERSISTED`, and `INVALID_PARAMS` for an unknown
name — whose message is the resolver's own, listing every configured name.

### 11.4 `ModelPanel` is split out so it can be rendered

The interesting states are reachable only after an async `get_models`, and this
repository has no DOM in its test setup. `ModelPicker` makes the calls;
`ModelPanel` takes `rows`, `active`, `running`, `busy` and `error` as props and
holds all the markup, so `packages/ui/test/models.test.mjs` renders each state
from a fixture with `renderToStaticMarkup`. A panel whose appearance can only be
checked by clicking through it is a panel nothing checks.

---

## 12. The conversation tree browser (0.4.0)

τ's differentiator, and the reason this repository exists. The manual for the
gesture vocabulary is `docs/TREE-EDITOR-MANUAL.md` in the τ repository; the
design behind it is `docs/TREE-BROWSER-AS-EDITOR.md`. This section is only what
is different about drawing it out of process.

### 12.1 A webview, not a native `TreeView`

§7.2's Option C — VS Code's `TreeView` with `canSelectMany`,
`TreeItemCheckboxState` and `TreeDragAndDropController` — maps onto marks,
selection and paste well, and is cheaper because the host renders. It loses two
things, and both of them are the feature.

**The zone colours.** A `TreeItem` has a label, a description, an icon and a
tooltip. τ's browser paints nine mutually-exclusive zones over the row's text,
plus a hover underline that turns amber where the pointed-at row's history stops
being yours. A `TreeItem` cannot express one of them, let alone the priority
order between them.

**The other host.** A `TreeView` exists in VS Code and nowhere else. This
repository ships a standalone web client from the same components, and the rule
that makes that work — `@ffwf/tau-code-ui` is handed a `Transport` and never
learns which — would have to be broken to put half the feature behind
`import * as vscode`.

So the browser is `packages/ui/src/tree-panel.tsx`, and both hosts get it.
Measured in VS Code 1.135.0 and VSCodium 1.98.1 with the built `.vsix`, and in
headless Chrome against a real 432-entry session with three elides, three branch
summaries and eight navigates.

### 12.2 The rules are pure and live in `tree.ts`

`packages/ui/src/tree.ts` holds the row planner, the fold reader, the mark
expansion and the three refusal predicates, with no React in it — the same split
τ makes between `plan_tree_rows`/`tree_surgery` and the widget, and for the same
reason: these are the rules, and they are worth testing without a DOM.
`packages/ui/test/tree.test.mjs` is 32 tests over them.

**Indentation counts turns and forks, and nothing else.** Two rules that compose:
a user message opens a level and the next user message closes it; a node with two
or more drawn children indents each of them, and a node with exactly one does
not. So a hundred linear turns is a hundred rows at depth 0. Measured on the
432-entry session: **max depth 6**.

Getting this wrong is easy and the tests caught it: the first version made the
next user message a CHILD of the open turn, which turned twenty linear turns into
a twenty-deep staircase.

### 12.3 τ decides; this computes the offer

Every gesture ends in a verb that validates against the live session and refuses
with a sentence. What `tree.ts` computes is the OFFER — which rows can pair,
what a gesture would cost, which rows to grey — so the reader learns the rule
from the screen instead of from a refusal after they have finished selecting.

When the two disagree, τ wins and its refusal is shown verbatim, with the panel
still open on the row the reader was looking at. That is the arrangement τ's own
browser has: the manual says the validation "runs before any append, twice".

**Nothing here re-derives a fact τ already sends.** `first_kept_id` is the fold's
boundary, `tool_call_ids`/`tool_call_id` the pairing, `copyable` the paste-source
rule, `is_system` the carry-across, `estimated_tokens` the readout's number.
Every one of them is on the node, and a rule that had to infer one would be
evidence the projection is short a field.

### 12.4 Two reads, because a preview is not a body

> **0.6.0:** one read. `get_tree` is still asked for the rows, at this head's
> cursor; the bodies the detail pane shows come from the replica (§4), which
> holds every entry in full -- including the ones off the active path that
> `get_messages` could not serve.

`get_tree` carries a one-line `preview` per row precisely so a browser does not
pull the bodies of rows it is not showing; the detail pane calls `get_entry` for
the three nodes it draws. That is the pair τ's own browser makes — `tree()` for
the rows, `entry` for the node it is showing.

`get_messages` cannot serve the pane: it answers for the ACTIVE PATH, and a row
the reader has moved the browser's cursor onto is very often not on it.

### 12.5 The extension request is a panel, not a modal

τ 0.10.0 replaced `ui.confirm`/`select`/`input` with one persisted tree entry
carrying a `lock` and an `ask`. **A lock is a tree node**, so it survives the
process and refuses every prompt until it is answered — a head that did not draw
it would show a composer that silently rejects everything typed into it.

Drawing a request and opening its ask are ONE step here, where the TUI draws a
transcript row and opens the ask on a click: a row is clickable and a panel is
what a request without one would need.

`answer_request` and `get_pending_request` did not exist on the wire when this
was started. They do now (τ 0.10.1); before them an RPC host could see a lock
only by being refused by one, and could not release it at all.

### 12.6 What is deliberately not built

Named here rather than discovered later. All five are absences τ's own browser
has too, except the last.

- **An archive gesture.** Archiving is view state by design and the collapse half
  exists, but no key marks a branch as done.
- **Editing the branch plan before committing.** `Ctrl+B` derives the keep/copy
  split from the marks and commits; you cannot see that split or force a message
  to be copied.
- **Summarizing exactly a marked set.** The branch chooser has two modes and
  neither writes a summary.
- **A fold header row for a compaction.** The covered rows are struck through and
  there is no single row to collapse them into.
- **Drag and drop.** The TUI has no such gesture, so there is nothing to match;
  `c`/`v` is the whole of copy and paste here as well.

## 13. The mark (0.4.1)

The extension shipped with a placeholder icon: a tau assembled from rectangles.
0.4.1 replaces it, and the activity bar icon with it. Nothing else changed.

The mark is the FFwF logo with a letter where the skull was. FFwF's own logo is
built from public domain hazard symbols — the toxic skull, the flammable flame,
a gear for the cranium, wrenches for the crossbones — and the tau mark keeps the
flame and the wrenches. The letter sits higher than the skull did, because a
letter has no jaw; that is what lets the composition square up inside an icon.

The letter is U+03C4 from DejaVu Sans Mono Oblique, taken from the font's own
outline rather than drawn to resemble it. A hand-drawn approximation of a
typeface is the kind of nearly-right that gets noticed and cannot be fixed.

### 13.1 Where the artwork lives

`design/` holds the sources and the two scripts that turn them into the files
the extension ships. `design/README.md` is the working document; what matters
here is the split:

- `trace-elements.py` needs the FFwF PNG and the DejaVu fonts. It runs rarely.
- `build-logo.py` needs neither — it reads the element SVGs — and is what you
  re-run after moving a number.

`packages/vscode/media/icon.png` (marketplace, 256px) and `media/icon.svg`
(activity bar, the letter alone in the bold face) are both generated. Editing
either by hand is editing a build artifact.

The flame and the wrenches are hand-drawn vectors. A machine trace of the
source PNG is kept beside them and unused: it could only guess at the flame's
interior and underside, because the skull covers both in the source, and what
it guessed was one solid mass rather than the separate licks the original has.

### 13.2 What the build refuses to ship

Four checks, each of which caught something that a render at one size does not
show:

- **Clearance.** The letter must stop before the wrenches start. It is the
  reason the letter sits where the cranium was rather than where the jaw was.
- **The gaps must not crumble the flame.** In one ink the letter is ringed by
  daylight, and a ring wide enough to read is wide enough to cut a lick in two.
  Cutting one is fine. A sliver is not: at 24px it is a speck of dirt beside the
  mark. The build rasterises the flame with its holes and fails on any piece
  under 2% of the total.
- **Every SVG written must parse.** An undeclared `inkscape:` prefix had made
  one output malformed, and a renderer that meets one is free to drop the
  element. The element it dropped was a mask, which does not fail — it draws
  the wrong picture.
- **The masked build and the painted layers must render identically.** They
  exist so one can be edited and the other shipped, which is only true while
  they agree. This is what caught the mask being read in the flame group's
  scaled coordinate system, which cut a hole the right shape and a third too
  big. `mask` on an element with a transform is applied in that element's user
  space; it belongs on an untransformed wrapper.

---

## 14. The bundled runtime (0.5.0)

τ is Python. Every artifact before this one made that the user's problem — the
extension spawns `tau` and says so when it is not there. `ffwf.tau-runtime` is
a second, **optional** extension that ships a CPython with τ installed into it,
so an editor install needs nothing else.

### 14.1 Four artifacts now, and §9.1 said three

§9.1 said "three artifacts, and no more", and this is an amendment to it rather
than a gap in it. The reasoning there was that a fourth thing to version is a
cost that has to buy something; what this buys is the editor's equivalent of
what the container already does for the web client — **the whole instance in
one install, with no Python on the host**. Same want, different host. What §9.1
refused was publishing five npm packages so that one of them could be installed
in a way that still left τ to the user, and that is still refused.

It is a separate extension and not a payload inside `ffwf.tau-code` because the
cost is not shared. A platform-specific tau code would be one 18 MB download per target
where there is now one 170 KB download, paid by every user including those who
already have a τ. Split, tau code stays universal and small, and only the
people who want a runtime pay for one.

### 14.2 Optional means `getExtension`, not `extensionDependencies`

`extensionDependencies` is mandatory: declaring it auto-installs the dependency
and there is no user-facing way to decline. The optional form is to declare
nothing and look it up at runtime —

```ts
const rt = vscode.extensions.getExtension<TauRuntimeApi>('ffwf.tau-runtime');
const api = rt ? await rt.activate() : null;
```

— which is what `runtime.ts` does. The two consequences worth naming:

- **The paths come from the API, never computed.** `ffwf.tau-runtime` derives
  them from its own `context.extensionUri` and hands back absolutes. Nothing in
  tau code knows the payload's shape, so the payload can be restructured
  without a coordinated release.
- **Both are `extensionKind: ["workspace"]`.** The agent runs where the code
  is; over SSH that is the remote host, and VS Code's platform-specific
  resolution downloads the build matching *it*. A runtime that installed
  locally while τ spawned remotely would be the wrong architecture's binaries
  in the wrong place — which is the failure this design most needed to not have.

`activate()` **throws** when the payload is missing or unreadable, rather than
returning a degraded API. tau code catches that, logs it, and steps to the next
candidate: an installed-but-broken runtime must not stop a working system τ,
and must not be silent either.

### 14.3 Two τs is the failure that hides, so it is a banner

> **0.6.0:** the τ that matters is the one ANSWERING. `tau serve -d` reuses a
> daemon that is already running, whichever τ started it, so the panel reports
> hello's `version` to the host, which compares it with the τ this window would
> have started and says so when they differ (§2.3).

Resolution order, and why each step is where it is:

| | Source | Why here |
|---|---|---|
| 1 | `tau-code.binary`, when not the default | A path is an instruction. It wins outright, and if it does not work that is an **error** — never a reason to quietly run a different τ. |
| 2 | `TAU_BIN` | The same instruction from the environment. |
| 3 | `ffwf.tau-runtime` | Installing it is a deliberate act, so it outranks whatever happens to be on `PATH`. |
| 4 | `tau` on `PATH` | The behaviour every earlier version had. |

Step 3 above step 4 is the one real judgment call, and it is the one that
creates the hazard: a user with a dev τ on `PATH` and the runtime installed
gets the bundled one, which may be older. **Wrong-τ-silently is the worst
outcome available to this client** — every symptom of it (a missing verb, a
different tool set, a protocol mismatch) points at τ rather than at the choice
that selected it.

So resolution is a *value* and not a string: `TauResolution` carries the
candidate that lost as well as the one that won. When both exist and their
versions differ, the panel draws a banner naming both and offering the setting.
A decision that threw its alternatives away could not produce that sentence.

`tau-code.runtime` is `auto` | `bundled` | `system`. `bundled` refuses to start
when the runtime is absent rather than falling through to `PATH`, because
"only ever run the one I installed" is a thing a user can mean and silently
meaning something else is the defect this whole section is about.

Three details the implementation needed:

- **The banner is host knowledge, so it cannot travel on the protocol.** The
  decision is made before any τ exists, and its subject is the process the
  protocol would describe. It arrives as a `tau_code/notice` on the same
  `postMessage` channel, intercepted by `VsCodeTransport` beside
  `tau_code/process_exit`, which is the existing precedent for exactly this.
- **It is held until the webview speaks.** Same durability problem as
  `#stopped` (§ the note on that field): a notice posted during `start()` is
  posted to a document that has not loaded. It is flushed on the first message
  the webview sends, which is proof it is listening, and re-armed on restart —
  which is when the answer can have changed.
- **`@ffwf/tau-code-ui` still imports no host.** `HostNotice` carries a
  *label and a command id*, never a callback. The webview posts the id back and
  the extension host runs it, against an allowlist of the two commands that can
  appear in a notice. The browser client passes no notices and renders none.

#### The stale-runtime guard (0.9.0)

A protocol bump makes the two-τ problem sharper, because an old τ can now be
the *only* one a user has. The marketplaces serve each platform its own latest
`ffwf.tau-runtime`, and the held targets (§14.8) have none newer than 0.8.1,
which carries τ 0.14.1 and speaks protocol 1. tau code 0.9.0 speaks protocol 2
only, so a Windows or armv7 user who updates the extension is paired with a
runtime that cannot work, and the failure without a guard is the worst kind:
"protocol undefined" from a handshake, pointing at nothing.

`packages/vscode/src/compat.ts` closes that before anything is spawned. Whatever
resolution (above) chose, whether from `tau-code.binary`, `TAU_BIN`, the runtime
or `PATH`, the extension asks it `tau --version`, reads the `(protocol N)` in the
answer, and, for one that does not print it, infers protocol 3 for a 0.18.x, 2 for a 0.17.x and
1 for anything older. A τ whose protocol is not the one `generated.ts` names (4 on `master`, 3 in
0.10.0) is **refused**, with a message that names what
was found, what is needed, and the fix: install τ 0.18.0 yourself (for example
`pipx install ffwf-tau==0.18.0`) and set `tau-code.binary` to it; or set
`tau-code.runtime` to `system` when a good τ is on `PATH`; or update
`ffwf.tau-runtime` on a released target. It is shown as an error notification
with a "Choose Which tau" button.

There is deliberately no fallback to a different τ, for the reason this section
opened with: an extension that quietly ran some other τ would be choosing for
the user, and the symptoms would again point at τ. `smoke:vscode` has a
`STALE_RUNTIME_VSIX` mode that installs the real 0.8.1 linux-x64 runtime and
checks that the refusal appears, so the guard is tested against the artifact
that actually caused it, not a mock.

### 14.4 What makes the payload independent

Four properties, each of which was measured rather than assumed.

**Isolated.** Spawned as `python3.14 -I -m tau_coding_agent.cli`. `-I` drops
`PYTHONPATH`, `PYTHONHOME`, the user site directory **and the working
directory** from `sys.path`. Two of those are load-bearing, and the user site
directory turned out to be the worse of them: `~/.local/lib/python3.14/
site-packages` is on this interpreter's path by default like any other's, and
a stale `typing_extensions` there shadowed the payload's and surfaced as
`ImportError: cannot import name 'sentinel'` raised inside a model streaming
call. The cwd case needs a project with an unluckily-named file; that one is
machine-wide and permanent. Demonstrated both ways in
`packages/runtime/README.md`. It has to hold for every interpreter in the
chain, not only the one the extension spawns: τ 0.14.0's `serve -d` re-launched
the daemon without `-I` (τ #79), and the same `sentinel` error came back. The
payload's build-time check therefore starts the daemon as the extension does,
`serve -d`, with a `usercustomize.py` canary in a throwaway HOME's user site,
and fails if any interpreter in the chain imports it. This is also why the runtime hands over an
interpreter and arguments rather than the `tau` console script — the script
pip generates carries an absolute shebang written on the build machine.

**`-I` governs `sys.path`, not the process.** The cwd is left alone, so τ's
*tools* still resolve against the user's project — `complete_path` from a
payload spawned in a test project returns that project's files. The two are
separate knobs and only the import one is closed; a runtime that isolated the
tools as well would be a different and useless product.

The one seam where τ's runtime and the user's project legitimately meet is a τ
**extension**, which is project Python that τ imports. This was a real delta
until τ 0.10.3: a single-file extension's `import helper` could not resolve.
It is fixed upstream rather than here, and fixed more completely than a
launcher flag could manage — `_load_one_extension` now puts the module's own
directory on `sys.path` for the length of its import, so the behaviour no
longer depends on how the interpreter was started. Worth recording that the
original reading was wrong in an instructive way: the failure looked like a
working-directory problem, and it was not. A `pip`-installed `tau` is a console
script, so `sys.path[0]` is the venv's `bin/` and cwd was never on the path at
all — the import failed from a system τ too, from every directory. `-I` was
never what broke it. Against τ 0.10.2 or older it stays broken under both, which
is why this runtime pins 0.10.3 and not merely "recent enough".

**Relocatable.** Every path in `manifest.json` is relative to the payload root,
and `bin/tau` resolves the interpreter relative to itself through a symlink
chain. Checked by `smoke-runtime.mjs`, which fails on an absolute path in the
manifest, and by copying the tree elsewhere and running it under `env -i`.
This is gobboclippy's SONAME lesson: a bundled runtime that silently resolves
against the host's works on every machine that builds or tests it, and on no
machine that installs it.

**Usable on its own.** `pip` ships, and `python3.14 -m pip install` into the
tree works after relocation — pbs's console scripts use the `#!/bin/sh`
re-exec form rather than an absolute shebang. That is how a τ extension's
dependency gets installed, and it is why `pip` is excluded from the pruning
below even though it is 6.5 MB.

**Honest about what it is.** The manifest records the τ version read back from
pip's `dist-info` on disk, not the spec that was requested — one copy of the
number, and it is the one the artifact carries.

### 14.5 Measured: why the payload is the size it is

linux-x64, from the upstream tarball to the shipped `.vsix`:

| | |
|---|---|
| `install_only_stripped` extracted | 78.3 MB |
| after prune | 52.2 MB |
| packaged `.vsix` | **18.1 MB** |

What the pruning removes, and the two that were not obvious:

- **`libpython3.14.so.1.0`, 21 MB.** python-build-standalone links libpython
  *statically* into the executable and also ships it as a shared library, for
  embedders. Nothing in the payload names it. Deleted only after a **byte scan
  for the SONAME** across every plausible referrer — a scan and not `ldd`,
  because all but one of the targets cannot be executed on the machine that
  builds them, and a check only the host gets is not a check.
- **Two-thirds of the interpreter, 16 MB of `.vsix`.** `bin/` ships
  `python3.14` with `python` and `python3` symlinked to it, and **vsce
  dereferences symlinks**: the first package carried three independent 20.7 MB
  copies and came to 34.3 MB. Nothing warns about this — the extension works,
  it is just three times the interpreter. Collapsing `bin/` to one name is what
  took it to 18.1 MB.
- Tcl/Tk (9 MB), the test suites, `idlelib`, `include/`, the static library,
  and `ensurepip/_bundled` — a second copy of pip as wheels.
- Scripts whose libraries were pruned: `2to3`, `idle3`, `python3-config`. A
  file that exists, runs and fails is worse than its absence, because absence
  is a message.

**A name is a guess; a referrer is evidence.** The libpython scan above was the
careful case and the Tcl sweep beside it was the careless one — matching
`^(lib)?(tcl|tk|itcl|tdbc|thread|sqlite3\.)` and deleting whatever answered.
That shipped two defects, both found while wiring up CI (§14.8) and both fixed
by giving the Tcl sweep the same scan the libpython one already had:

- **`sqlite3.` is in that pattern for Tcl's `tdbc` driver, and on Windows it
  matched CPython's own `DLLs/sqlite3.dll`** — which `_sqlite3.pyd` links
  against. Every Windows payload had a broken `import sqlite3`. The sweep now
  keeps any library another shipped binary still names, and says so:
  `keep sqlite3.dll -- DLLs/_sqlite3.pyd names it`.
- **`_tkinter` fell between all three rules** — `tkinter` the package is pruned
  by name, the libraries by pattern, and the compiled module in between matched
  neither, so both layouts shipped a module that answered `import _tkinter`
  with `ImportError: libtcl9.0.so`. It is deleted first now, deliberately:
  while it exists it is a referrer, and the libraries would be kept for the
  sake of a module that is about to go.

Order is the whole trick. Remove the consumer, and the libraries become
unreferenced on their own — which is also why libtcl and libtk, which name each
other, do not each become the reason to keep the other. Windows additionally
loses `tcl/`, 2.2 MB of Tcl extension packages (`dde`, `reg`, `nmake`, `tix`)
that the name sweep never reached.

**Stripping is deliberately not done.** Measured: the executable goes 21.7 →
19.7 MB and libpython 21.0 → 19.8 MB, so the upstream "stripped" asset really
is stripped of debug info. Against ~4 MB, `strip` on a Mach-O invalidates its
signature — the hazard gobboclippy's `MacFinalize.cmake` exists to sequence
around — and a payload that will not load on macOS is a far worse trade.

The build runs entirely on one Linux machine for every target, and that is
not a convenience. Since τ 0.16 the compiled things in the closure are τ's own
native module, `tau._core` (one `cp312-abi3` wheel per platform), and
`websockets`' speedups; `pydantic-core` no longer carries the cross-target
story. Nothing here compiles, so nothing needs the target's architecture: a
cross build is wheels and wheel tags. The build fails on a target τ publishes
no wheel for, at `pip`, rather than shipping a payload that is missing a
module. That is why five targets are held (§14.8): τ publishes no armv7l or
musllinux wheel yet, and `tau serve` does not run on Windows yet.

### 14.6 Verification runs before the prune, not after

`build-payload.mjs` spawns the assembled interpreter, starts `tau serve -d` and
says `hello` over the HTTP edge against a throwaway `HOME` (with a
`usercustomize` canary in its user site, which catches τ #79), much as
`docker/verify.py` does for the image. It runs **before** pruning and again after, and the
ordering is a bug that was shipped and then found: running the interpreter is
what creates `__pycache__`, so a verify that ran last left 2.5 MB of bytecode
in the tree it had just checked, every `.pyc` stamping the build machine's
absolute paths into `co_filename`. The check was spoiling what it checked.
`PYTHONDONTWRITEBYTECODE` is set for the same reason; `-I` does not cover it.

`npm run smoke:runtime` is the other half, and covers what the payload's own
build cannot: that `TauProcess` drives it through the same `baseArgs` path the
extension uses. Three things break there while typechecking cleanly — an
absolute path in the manifest, `baseArgs` landing on the wrong side of
`--mode rpc`, and a wheel resolved for another platform — and all three surface
as a failed negotiation instead of as somebody's editor saying "tau could not
start".

### 14.7 Why there is no `web` target

VS Code publishes a `web` platform target, and McRogueFace demonstrates that
CPython compiles to WebAssembly and runs — a 3.6 MB stdlib in a browser, with
`MCRF_WASM_PYTHON_HOME` pointing at it. It is deliberately not built here.

McRogueFace works in wasm because everything it needs is *inside* the sandbox:
sprites, scripts and assets, all `--preload-file`d at link time. τ's entire
value is the opposite. Its tools read and edit real files, run real
subprocesses, and reach a real model endpoint. A webview has no filesystem and
no subprocess; `ms-vscode.wasm-wasi-core` maps WASI onto the workspace
filesystem API and gets files back, but still has no subprocesses and no
sockets, so τ's shell tool is dead and `httpx` can only reach CORS-permitting
endpoints — which excludes the commercial providers, and would put the user's
API key in the browser besides.

Wasm is the right tool for a self-contained program and the wrong one for an
agent whose job is to touch the machine. A browser-only τ is a different
product with a different tool set, not a build flag on this one.

### 14.8 Four payloads, one runner, and a tag as the trigger

`.github/workflows/release.yml` builds every artifact a version tag claims and
attaches them to a GitHub release. It exists because several payloads are a
different kind of afternoon than one — each is a download, a `pip install` and
tens of megabytes on disk — and until this workflow there was exactly one built
payload, `linux-x64`, because that is the machine the release was cut on.

**One Linux runner builds every released target.** This is the load-bearing
claim and it is the same one §14.4 makes about the payload: nothing in τ's
closure compiles. The interpreters come prebuilt from python-build-standalone,
and the native pieces — τ's `tau._core` (a `cp312-abi3` wheel) and
`websockets`' speedups — publish as wheels, so a cross build is a download and
a set of wheel tags rather than a compiler. The matrix is one job per target for
readable logs and parallel downloads, not for architectures. As of 0.9.0 the
targets are **linux-x64, linux-arm64, darwin-x64 and darwin-arm64**. Five are
**held**: linux-armhf, alpine-x64 and alpine-arm64 (τ publishes no armv7l or
musllinux wheel yet; the extra Linux wheels are on hold in τ), and win32-x64
and win32-arm64 (`tau serve` does not run on Windows yet; win32-arm64 also lacks
a wheel). A held target is a `held: '<reason>'` field on its entry in `TARGETS`
in `build-payload.mjs`: `--list` (which is the release matrix) and `--all` skip
it, `--held` prints the held ones as JSON, and `--target <held>` still builds
one, with `TAU_WHEELS` for instance, and says it is held. Putting a target back
is deleting its `held` line; the matrix follows with no second edit. The matrix
is `fail-fast: false` on purpose: one broken target should report alongside the
ones that are fine, and there is no risk of half a
release from letting them, because the release job `needs` the matrix and does
not start at all.

**The checks run at tag time, not on every push.** That matches how this
repository versions — master is a working branch, and a version tag is the
thing that claims to build clean. `workflow_dispatch` takes a ref, and the
release job asks the ref rather than the event: dispatched on a branch it runs
the same checks and the same builds and creates nothing, which is how to
find out before tagging rather than after; dispatched on a tag it releases,
which is how a tag already pushed can be given the artifacts it should have
had.

That last one has a limit worth writing down: a dispatch runs the workflow file
**as it exists at the chosen ref**, so it can only release a tag that already
contains this workflow. `v0.5.0` does not — it predates it — and no dispatch
can reach back for it. The way forward for an already-released version is a new
tag, not a rescue of the old one, which is the same answer this repository
gives everywhere else: a version tag names a tree, and a tree that has gained
something is a different version.

**One target can actually be executed, so it is.** `linux-x64` matches the
runner, and that buys the check nothing else in this repository can make
routinely: `npm run check:protocol` is run against **the payload's own shim**,
so `packages/protocol/src/generated.ts` is compared to the wire of the exact
interpreter being released rather than to a τ that happened to be on a
developer's `PATH`. `smoke:runtime` follows, for the reason §14.6 gives. The
other targets get the structural checks and say which ones they are.

Three things are read rather than restated, and each of them is a number that
was wrong somewhere once. The matrix comes from `build-payload.mjs --list`, so
a target added to `TARGETS` is a target CI builds with no second edit. The
version comes from `check-version.mjs`, which proves the seven packages agree
with the root and — on a tag — that the root is what the tag says; `HEAD` at a
version tag being the released version is otherwise a convention nothing
enforces. And the release body comes from `release-notes.mjs` reading each
payload's `manifest.json`, which records what pip *installed* rather than what
`tauSpec` *asked for*; it refuses to write notes for a set of payloads that
disagree about which τ they carry, because §14.3's two-τ failure shipped once per
target is not something to discover in a changelog.

**The image is built here but not published, and those are two decisions.**
Publishing needs a registry credential and is therefore a different gesture,
the same way §9.4's marketplaces are, which a tag now publishes to from the
release's own files (`publish.yml`) once the tokens were set up as a deliberate
step of their own. But *building* needs nothing, and an image that
has quietly stopped building is otherwise found by whoever next runs
`scripts/package.sh image` — which is a person, on their own afternoon. So the
`image` job does what that script does minus the tagging: build the runtime
stage, build the verify stage, run it. `docker/verify.py` is what makes it
worth a job rather than a lint — it runs the image's own entrypoint, says
`hello` over the HTTP edge at the protocol `generated.ts` names, checks which
page origins may call `/stream`, and fetches the page: the questions an image
built from two toolchains can get wrong in a way nothing else catches.

It is the one job `release` does not `needs`. The image is not in the release
(§14.1), so a Dockerfile that broke should report red without holding back
`.vsix` files that contain none of it.

**The web wheel has its own tag family.** `ffwf-tau-web` (packages/web-py) is
versioned with τ, not with tau-code — 0.18.x pairs with `ffwf-tau` 0.18.x — so
a `v*` tag cannot say anything true about it. It is released by
`tau-web-v<version>` tags instead, and the two families do not overlap: `v*`
cannot match a name that starts with `t`. Every job tests the ref's prefix: a
`tau-web-v*` tag runs `checks`, `web-wheel` and `web-wheel-publish` and skips
the payloads, the image and the release; a `v*` tag skips both web-wheel jobs;
a branch builds everything and publishes nothing. `web-wheel` refuses a tag
whose version is not `packages/web-py/pyproject.toml`'s before it builds, and
`web-wheel-publish` uploads by PyPI trusted publishing from the `pypi`
environment, whose deployment policy admits `tau-web-v*` tags only — the same
shape as `marketplaces` and `v*`.

### 14.9 Two Node versions, and neither is the other's default

`NODE_VERSION` in the workflow and `ARG NODE_VERSION` in the `Dockerfile` are
both 24 and are not the same decision. The workflow's is the Node that *builds*
the `.vsix` files, and it is 24 because the actions are: GitHub's runners no
longer ship Node 20, so the `v4`/`v5` action generation is a release that
breaks on a date somebody else picks. Nothing shipped depends on it — both
`esbuild.mjs` bundles pin `target: node18`, so the extension host gets what it
always got.

The `Dockerfile`'s is the Node a *user runs*, for as long as they run the
image, and it follows the Debian base's support window rather than the runner's.
The `image` job passes no `--build-arg`, deliberately: the default in the file
is the thing under test, and overriding it would prove the image a release
builds while leaving the image a user builds unproven.

**Measured, because it is not free.** The same tree built at both: 384 MB on
`node:20-bookworm-slim`, 414 MB on `node:24-bookworm-slim`. The base images
are 200 MB and 230 MB, so the entire 30 MB is the base — nothing this
repository puts in the image grew by a byte. That is the price of a Node line
that still gets security updates, paid once per pull.

The one change either forced was in this repository rather than in CI. `npm
test` was `node --test packages/*/test/`, which hands the runner four
directories; Node 20 walked them and Node 24 tries to `import` them, so all
four "tests" failed with `MODULE_NOT_FOUND` and zero tests ran. It is now bare
`node --test`, which discovers the same 140 tests on both, recursively, and
picks up a test file added anywhere rather than only in the four directories
that exist today. `engines` still says `>=20`, because that is still true.

---

## 15. `tau serve` (0.6.0)

The hub and the runner are deleted; both hosts are clients of τ's daemon
(§1--§6 are rewritten for it). What it took, beyond the client itself:

- **τ grew what this client used.** Porting found that the daemon's first
  protocol had no equivalent for a third of the RPC verbs this client called:
  the built-in command vocabulary, flows, `@file` completion and expansion,
  extension load errors, the tree's τ-computed facts, fork, model records, the
  pending extension request at a cursor, the forms open at attach, a way to
  perform a flow's `Ready`, and a schema that typed the receiving half of the
  wire at all. Each was added on τ's side rather than re-derived here; the
  rule in §3 is what made the gaps visible, because a hand-typed result would
  have hidden every one.
- **The live view was nearly quadratic.** The daemon's first `agent_event` was
  the core event as-is, whose `message_update` carries the whole cumulative
  message on every chunk. It is the RPC wire's projection now, bounded deltas
  and all (§1.2).
- **A busy cursor queues.** `enqueue` is the core's own strategy for "run this
  after the current turn"; it replaced `reject` (§4).
- **The image is τ and a directory.** `ffwf-tau` from PyPI (0.18.0), or from
  `--build-context tau-wheels=DIR` before a release is on PyPI, plus the built
  web client, served by `tau serve --web-root` on `0.0.0.0:8256` with
  `--allow-network` and `--allow-origin` for the published address
  (`TAU_CODE_ORIGINS`). Its verify stage runs the entrypoint, says hello at the
  protocol `generated.ts` names, checks origins and fetches the page.
- **The runtime payload carries `tau serve`.** It installs `ffwf-tau` (its
  native `tau._core` is an abi3 wheel; `websockets` is the second compiled
  package in the closure) for the released targets. Its build verifies by
  starting `tau serve -d` from the payload and saying hello over the HTTP edge
  with the payload's own interpreter.
- **The runtime payload carries every provider SDK.** τ imports the anthropic
  and google SDKs, and Pillow for image input, lazily, on the first request
  that needs them. The first live test with a real model found the payload
  passing every build check and failing its first Claude prompt with
  `ModuleNotFoundError`. `tauSpec` is now a list adding `ffwf-tau-llm[anthropic,google]`
  and `ffwf-tau-agent-core[images]`: what the image's `ffwf-tau` meta-package
  adds, without its Textual. The build imports each module on the host target
  and checks each is present on the others. `linux-armhf` goes `without:
  ['images']`, because Pillow publishes no armv7l wheel; reading an image there
  is τ's own error naming the extra. The payload roughly doubled, to about
  100 MB on disk and a 34 MB `.vsix` for linux-x64.
- **A payload can be built before τ is on PyPI.** `TAU_WHEELS=DIR` adds
  `--find-links` and `TAU_SPEC` replaces the pin, as the Dockerfile's build
  args do. The manifest records what pip installed, so a payload built this way
  says so.
- **The smoke scripts start a throwaway daemon** (`scripts/lib/daemon.mjs`):
  a temp HOME, a free port, and nothing of `~/.tau` opened.


---

## 16. Phase R: the extension on protocol 2 (2026-11-24)

The extension is ported to τ ≥ 0.17.0 (protocol 2, the HTTP edge of D29). It mounts the web
client's `TauApp` (`@ffwf/tau-code-ui`) in its webview; what is editor-specific is the host.
§2.0–§2.3 above describe the 0.11 daemon and are superseded by this section for the extension.

- **One tab, one session, one server.** τ serves one session per `tau serve` process, so a panel
  is a session. `tau: Open Agent` opens the workspace folder's newest session (`-c`), or a new one
  in a folder that has none; `tau: New Session` opens a new one. Both run `tau serve -d --json
  <flags>` in the folder (`packages/vscode/src/serve.ts`). `-d` is idempotent per session: a
  session already served (another tab, another window, a terminal) is reused, not served twice.
  The serve record gives the edge's `url` and bearer `token`. The extension reads no τ config and
  knows no port.
- **The host relays; the page never dials** (`relay.ts`, HE-14's preferred design). The extension
  host opens the edge with the same `HttpTransport` the browser uses (Node's `fetch`, which sends
  no `Origin`), and moves whole JSON-RPC messages to and from the page by `postMessage`, one
  numbered connection per `SessionLink` connection. So the token never enters the page, τ needs no
  `--allow-origin vscode-webview://…`, and under Remote SSH, WSL or a devcontainer the server and
  its loopback edge stay on the remote, next to the files, with the panel local. The page's CSP
  has no `connect-src`.
- **Refusals keep their meaning across the relay.** The page's `Relay.open()` resolves when the
  host has the stream open, and rejects with the host's `EdgeError` kind otherwise. A new kind,
  `unavailable` (final), is a host with nothing to dial: no τ found, `tau serve` refusing to start,
  a τ that speaks another protocol, or a server running `--no-http`. `SessionLink` stays failed on
  it with the host's sentence until "Reconnect", as it does on a 401 in the browser.
- **A server that went away is started again.** A detached server exits after ten idle minutes,
  and a restarted one has a new token. When the record's edge is unreachable or refuses the token,
  the host runs `tau serve -d --session <id>` once more and opens the new edge. A session that was
  never written (τ saves a session at its first node) cannot be reopened by id; the host then
  starts a new session and says so.
- **A reload keeps the session.** The page keeps `{session, client}` in webview state; the panel
  serializer and the sidebar read it back and reopen that session. The client id
  (`vscode@user@host:<random>`) is stable per tab, so a question addressed to it still reaches it.
- **Which τ** is still `runtime.ts` (§14.3): `tau-code.binary`, `TAU_BIN`, the runtime companion,
  then PATH. The serve record names the serving τ's version, so the "this tab is served by another
  τ" notice compares against the server, not the τ that would have started it. Notices are editor
  notifications now, with their action as a button, since `TauApp` has no host-notice slot.
- **Gone:** `tau-code.token` (the record carries the token) and `tau-code.model` (`tau serve` takes
  no model; a cursor's model is changed with `/model`). "Restart the tau Daemon" is "Restart This
  Session's tau Server": `tau serve --stop --session <id>`, then a reconnect, which starts it again.
- **The runtime payload is one wheel.** `tauSpec` is `ffwf-tau==0.18.0` (a cp312-abi3 wheel with
  τ's native `tau._core`, plus pure-Python httpx, websockets, h11, textual) and, since 0.9.1,
  `ffwf-tau-web==0.18.0`: τ asks for the web client by range, so without the pin the payload would
  carry whichever one was newest on PyPI at build time. The build fails if any `==` pin installs
  at another version, and the manifest records `tauWebVersion` beside `tauVersion`. The provider
  SDKs and Pillow are gone from τ's closure, and with them §15's lazy-import list; the build imports
  `tau._core`, httpx, websockets, h11 and `tau_web`, starts `tau serve -d --json` in a folder and says `hello`
  over the HTTP edge with the payload's own standard library. The shim and the manifest run
  `python -I -m tau`.
- **Tested in a real VSCodium** (`npm run smoke:vscode`): the packaged `.vsix` is installed with
  `codium --install-extension` into throwaway dirs, VSCodium runs under Xvfb with a debugging port,
  and Playwright drives the command palette and the webview: a chat round trip, `/model` and an
  image result labelled `[image 1x1 image/png]`, a window reload restoring the tab's session, and
  a server restart; the token is checked absent from every webview document.

## 17. Images in a user's message: protocol 3 (2026-11-25)

τ 0.18 (its D31) lets a person send images with a message. The wire is protocol 3: `Body.User` is
the bare text, or `{text, images}` once there are images; an `Input` item has `images` (left out
when empty); `send` and `input` take `images: [ImageInput]`, at most 20, each `{data}` (the file's
bytes in strict, padded base64) or `{sha256}` (an image the session already holds); `image(sha256)`
gives an image's bytes back. A τ of protocol 2 meets a shape it cannot decode, so 3 is not
additive, and `hello` naming 2 is refused.

- **The tray is the composer's** (`packages/ui/src/composer.tsx`, logic in `attachments.ts`). A
  picker (`accept` the four formats, `multiple`), a paste (`clipboardData.files`) and a drop of files anywhere on
  the page (`dataTransfer.files`; a browser would otherwise open a missed drop as a page of its own)
  all go through `attach`, which sniffs the bytes as τ does, holds each
  image to 20 MiB and the tray to 20, keeps the request under the edge's 64 MiB body cap (a 413
  would close the connection: the transport cannot tell which call it lost), skips an image
  already attached, and computes its SHA-256 (`@noble/hashes`, pinned: one implementation everywhere; `crypto.subtle` is
  withheld from a page that is not a secure context, such as plain http on a LAN address) and a
  `data:` URL for its thumbnail. These checks are courtesy: the server owns every limit, and its refusal is shown as
  it is. A paste or a drop that carries no files is left to the text box, so text and an editor's
  URI drops behave as before.
- **Images go only with a plain `send`.** A `/command` line with images is refused in the client:
  the server reads a command line and runs it, and a command's text has nowhere to put an image.
- **A refused send keeps everything.** `Refused` (the model takes no images, or not these) and
  `InvalidParams` (an image the server would not read, or too many) queue nothing, so the tray and
  the line stay, with τ's sentence above them. On success, the sent images leave the tray; any
  added while it was sending stay.
- **Drawing images.** A node names an image by `{mime, sha256, width, height}`, never its bytes.
  The page keeps the `data:` URL of each image it sends, by SHA-256 (`images.tsx`), so its own
  messages draw them; keyed by content, an entry can never draw the wrong image. Every other image
  (another tab's, an `@path` image, anything after a reload) is labelled `[image WxH mime]`.
  Fetching those with `image()` is the next slice. The pages' CSPs (τ's web root, the webview)
  allow `img-src data:`, not `blob:`, which is why the thumbnails are `data:` URLs.
- **VS Code** needs nothing new: the relay moves whole JSON-RPC messages, images included, and
  the token stays in the host. The stale-τ guard (`compat.ts`) now reads a τ before 0.18.0 that
  names no protocol as protocol 2, so the 0.9 runtime companion (τ 0.17.1) is refused before
  anything is spawned. The "Attach file" host command and Explorer drops are a later slice.
- **Tested** by `attachments.test.mjs` (sniffing, base64 at 20 MiB, paste and drop hand-over,
  remove, every limit, a refused send that keeps the tray), `npm run smoke` (the wire against τ's
  mock with `images: true`: the `User` node, the echo, `image()`, a send by `sha256`, and each
  refusal), `npm run smoke:browser` (pick, paste, drop, remove, the refusals, the send, and another
  tab's labels) and `npm run smoke:vscode` (a picked and a pasted image through the relay).

## 18. Protocol 3 as frozen: τ's D32 (2026-11-25)

τ's D32 adds to protocol 3 before it is tagged; the schema pinned here is τ `origin/master`'s
(49cc6872), and `check:protocol` holds it to the τ you run.

- **Completion items.** `complete` and `complete_line` answer `[{value, label?, detail?}]`, not
  strings. The composer inserts `value` (`complete(line, value)` is unchanged: a whole word,
  quoted if it needs to be) and lists `label ?? value` with `detail` dimmed beside it. One item is
  inserted at once; several are listed.
- **Notices say who, about which cursor, how loud.** `HeardNotice` keeps `cursor`, `extension`
  and `level`. The footer shows the extension before the text, and styles by level with the design
  system's tokens only: info is `ink-muted` (●), warning `caution` (▲), error `redline` (✕, and
  `role="alert"`); `trace` stays the one accent. A notice with a `cursor` shows only while that
  cursor is followed (`SessionModel.noticesFor`); the others are kept (50 in all) for when it is.
  The client's own lines (`note`) are about the followed cursor, and a command line that was sent
  as text is a warning.
- **`Commands` is a state event.** It is first in the snapshot and again whenever the forms change;
  `SessionModel.commands` is the latest, and `commandsVersion` counts them. This client has no
  command palette and never polled `commands()`: a `/command` is read by `parse_line`, which
  always answers with the forms as they are. What it does take from `Commands` is the rule that
  an options form it holds is stale: an open `/config <extension>` form is read again with
  `options()` when a `Commands` arrives.
- **No `crypto.subtle`, no `crypto.randomUUID`.** Neither exists in a page that is not a secure
  context, and the tab's id used the second. The image hash is `@noble/hashes`' SHA-256 and the id
  is `crypto.getRandomValues` (`randomId`); neither branches on what the browser has.
  `smoke:browser` drives a page at a non-loopback name (Chrome's `--host-resolver-rules`, with
  `--allow-origin` on the server) and attaches and sends an image there.

## 19. Protocol 4: τ 0.19's unset config and a cursor's reference (τ's D39)

τ 0.19 (its D39) lets a branch configure nothing. The wire is protocol 4, and `hello` naming 3 is
refused: the change is small, but a protocol-3 client would meet a `Config` whose `data` is null
and a cursor whose `model` is null, neither of which 3 allowed.

- **A session's shape.** Every new session's root, node 0, is an unset `Config` (`data` null or
  absent: the schema makes it optional and nullable). The config the session started with, if
  any, is node 1, and then the system prompt: node 2 in a session started with a model, where it
  was node 1. Nothing in the client counted on the system prompt's id; the views read the walk.
- **An unset `Config` is drawn as one** (`rows.ts`, `transcript.tsx`, `tree.ts`): a dim row,
  `config #0: unset`, with nothing to open, and `config (unset)` in the tree. A `Config` whose
  `data` is anything but a string, null or absent is a server bug, and `rows()` throws on it
  rather than drawing it.
- **A cursor with no model.** τ 0.19 starts with no model configured; `CursorView.model` is then
  null, and the header says `model unset` (with `/model` to set one). The composer still offers
  images: with no catalog entry it cannot know, and τ refuses a send it cannot take.
- **A cursor's reference.** `CursorView.reference` (a node, or null) and the call
  `set_reference(cursor, node)` are in the protocol package, and `SessionModel` keeps the
  `CursorView` whole. **No view shows a reference yet**, and nothing in the clients sets one;
  `npm run smoke` sets and clears one to prove the wire, and `smoke:browser` is unaffected by
  another client's.
- **VS Code.** `compat.ts` knows protocol 4's first τ is 0.19.0, so a τ 0.18 (the 0.10 runtime's,
  or one on `PATH`) is refused before it is spawned. The release pins (the runtime's `tauSpec`, the
  Dockerfile's `TAU_SPEC`, `ffwf-tau-web`'s version) move to 0.19.0 only when τ 0.19.0 is on PyPI.
- **The web wheel.** τ serves whichever `tau_web` is installed and reads nothing from it but
  `dist/`; it does not compare protocols. A protocol-3 `ffwf-tau-web` beside τ 0.19 loads, says
  `hello` at 3, and is refused in the page. `python -m tau_web` is the check before that.
