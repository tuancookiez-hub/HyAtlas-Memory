> [!IMPORTANT]
> **This project is no longer maintained.** If anybody wants to take it over, feel free: fork it and carry on, or open an issue to let me know.

![HyAtlas Memory 5.0: memory you can take back](assets/hyatlas-v5.0.0-hero.png)

# HyAtlas Memory: memory you can take back

> **One binary. Eight layers. Three extraction modes.** One Go binary (the embedded release build is about 160 MB because it carries the BGE model), no Python at runtime, in-process BGE embeddings. Release binaries: **Linux amd64 · macOS arm64 · Windows amd64**. Other platforms build from source.

HyAtlas is a complete rewrite of the HyAtlas memory system in pure Go (since v4.0). It replaces the Python floor (venv, zvec, Kuzu, FastAPI, HTTP embed subprocess) with a single binary: an embedded Chromem vector store, in-process BGE-small embeddings via onnxruntime-go, and LLM fact extraction, where `HYATLAS_MODE` sets how much the server reasons and `HYATLAS_SYNC_EXTRACT` sets whether a write waits for extraction. The 8-layer memory model (Profile · Raw · Fact · Summary · Knowledge · Schema · Intention · Entity) is implemented in full.

**Current release:** [v5.0.0](https://github.com/tuancookiez-hub/HyAtlas-Memory/releases/tag/v5.0.0), the stable floor; what it changes is in [CHANGELOG.md](CHANGELOG.md).

**What it does, in short:**
- **Writing.** Each conversation turn goes through one LLM call that extracts dated facts, updates or replaces older ones, open intentions with due dates, entity pages and reusable task experiences.
- **Remembering in the background.** Summaries are written per episode of work. A background pass merges and retires stale facts (with a reason, reversible), and builds a knowledge graph and patterns that record the facts behind them.
- **Recall.** Search understands dates ("last week") and the entities you name, finds long facts by any of their sentences, and shows what a fact replaced.
- **Reversible by design.** Replaced, merged, dropped and forgotten memories are retired with a reason, not erased, and can be restored; a note you replace or remove with Hermes's memory tool is forgotten here too. Rows are deleted only when you ask: a delete by id, a bulk delete with `HYATLAS_ADMIN=on`, or opt-in raw retention.
- **Credentials.** HyAtlas uses only the extraction key you give it (`llm_key`, or `HYATLAS_LLM_KEY`); it never reads another application's credentials or takes Hermes's sign-in token. The last Python release was [v3.5.0](https://github.com/tuancookiez-hub/HyAtlas-Memory/releases/tag/v3.5.0) (Zvec/Kuzu); it is no longer maintained. [CHANGELOG.md](CHANGELOG.md) has the full history.

![What's new in HyAtlas 5.0](docs/images/whats-new-5.png)

![Three modes across an eight-layer memory: Lite 1/8, Pro 6/8, Ultra 8/8](docs/images/modes.png)

![How HyAtlas works: remember, reflect, remind](docs/images/how-it-works.png)

---

## Architecture

```mermaid
flowchart TD
  H["Hermes turn (plugin)"] --> A["POST /api/v1/add"]
  A --> RAW["Embed + store L2 raw"]
  RAW --> CTX["Gather context: 5 related facts (>= 0.70),<br/>open intentions, entity pages"]
  CTX --> X["Extract (LLM, one call): facts with dates,<br/>replaces / updates, intention with due date,<br/>intentions done, entity pages, task experiences"]
  X -.-> RC["Reconcile (LLM, opt-in, local models):<br/>update / replace / link similar stored facts"]
  X --> P["Promote: L3 facts (0.92 restatement fold),<br/>L1 mirror, L7 intention, L8 pages"]
  P --> NOW["Now page (LLM),<br/>at most every 15 min"]
  P --> EP["Episode summary (LLM),<br/>after a 30-min gap"]
  P --> ST[("chromem vectors L1-L8,<br/>long-fact clauses, doc index")]
  EP --> ST
  KEY["Plugin hands over its own key<br/>(loopback only, memory only)"] -.-> X
  CU["Catch-up every 10 min:<br/>turns not yet extracted"] -.-> X
  FG["Hermes memory replace / remove<br/>-> POST /api/v1/forget"] --> RET["Retire matching rows<br/>(reversible, with a reason)"]
  RET --> ST

  T["Ticker: 6h, catch-up while due"] --> CL["Topic clusters (0.55),<br/>only changed clusters"]
  CL --> C["Consolidate (LLM, per cluster): merges,<br/>drops + reason, schemas, L5 edges, arc"]
  C --> G["Guards: merge >= 0.65, schema dup >= 0.92,<br/>schemas keep their evidence, restore"]
  G --> ST
  C --> KG["L5 graph with evidence"]
  C -.-> XS["Cross-topic pass (LLM, daily):<br/>patterns that span topics"]
  XS --> G

  Q["POST /api/v1/search"] --> F["Vector (+ long-fact clauses) and stemmed keyword,<br/>fused by rank, weighted by the kind of query"]
  F --> F2["Dates in the query, entity boost,<br/>graph-assisted recall, idle-time recency,<br/>usage feedback, near-duplicate demotion, MMR diversity"]
  F2 --> OUT["Now -> pages -> profile (+ schemas behind the facts)<br/>-> proactive -> experiences -> normal,<br/>with event dates and replaced versions"]
```

Lite mode keeps only the raw write and search: no LLM call at all. Pro adds extraction,
episodes and the Now page. Ultra adds consolidation, which is what fills L5 and L6.
Every LLM step goes to the endpoint you configure; nothing else leaves the machine.

| Layer | What it holds |
|---|---|
| **L1 Profile** | User preferences, style, constraints (mirrors L3 facts labelled `user_preferences`) |
| **L2 Raw** | Every incoming memory as-is |
| **L3 Fact** | LLM-extracted factual atoms |
| **L4 Summary** | One summary per episode of work (writes with no gap over `HYATLAS_EPISODE_GAP`), plus one rolling arc per owner from consolidation |
| **L5 Knowledge** | Entity/relation graph (JSON-persisted). Built by the ultra slow path from relations corroborated across at least two turns, each with evidence citations |
| **L6 Schema** | Recurring patterns generalised by the ultra slow path |
| **L7 Intention** | LLM-extracted current goal / next step |
| **L8 Entity** | One page per thing that matters (a project, tool, person, place): its current state plus a dated history. Written by each extraction; a changed value moves the old one into history |

### Stack

- **Vector store:** [Chromem-go](https://github.com/philippgille/chromem-go) v0.7.0 — embedded, disk-persisted, no server process
- **Embeddings:** `bge/bge.go` — BGE-small-en-v1.5 (384-dim) via onnxruntime-go (cgo). WordPiece tokenizer, mean-pool, L2-normalize. No Python.
- **LLM extraction:** Via any OpenAI-compatible endpoint. One structured call per write (pro, ultra) fills L3 Fact, L7 Intention, L8 entity pages and, for user preferences, L1 Profile from the L2 Raw entry. The call is given today's date and shown the owner's few nearest existing facts and open intentions, so it can date a fact (`event_at`) or an intention (`due_at`), mark a fact whose value changed as replaced, fold new detail or a repeat of the same event into an existing fact as updated (with a count), and mark an intention as moved on or done; those rows are superseded, not deleted, and record how (`superseded_how`). An intention is written only for a goal beyond the one exchange, and not again for a turn that just continues an open one. The plugin shows each recalled memory with its date. Blocking or background follows `HYATLAS_SYNC_EXTRACT`. L5 and L6 come from the separate ultra consolidation pass.
- **Graph:** `graph/graph.go` — exact-match traversal over JSON-persisted nodes and relations, scoped per owner
- **HTTP:** Standard Go `net/http`. No framework.

### Differences from v3.5 (historical)

This table lists differences that the code in this repository shows. It does not
include benchmark numbers.

| | v3.5 (Python) | v4 and later (Go) |
|---|---|---|
| Runtime | venv, zvec, Kuzu, FastAPI, HTTP embed subprocess | One binary, no Python |
| Release binary | — | About 160 MB, embedded (model included). A plain build is small and needs a model folder |
| Listening port | `19527` | `19528` by default |
| L4 Summary | Dormant | Active |
| Restart | — | Reloads the doc index and graph from the data directory |

### Repository layout

```
cmd/hyatlas-go/   the server (package main): HTTP API, extraction, consolidation, search;
                  dashboard/dist is the embedded web dashboard
bge/              in-process BGE-small embedder (onnxruntime-go)
graph/            the L5 knowledge graph store
memory/           layer and mode definitions
plugins/hyatlas/  the Hermes plugin (memory provider, CLI, Desktop pane, dashboard tab)
scripts/          the one-line installer and the ONNX export script
docs/             images and infographic sources
```

---

## Quick start (Linux / macOS / Windows)

### The one-liner (recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/tuancookiez-hub/HyAtlas-Memory/main/scripts/install.sh | bash
```

The script looks for a prebuilt release asset for your platform
(`hyatlas-go-<tag>-<os>-<arch>`). Release assets exist for Linux amd64, macOS
arm64 and Windows amd64. On any other platform it builds from source, which needs
Go 1.26+ and a C compiler. The installer refuses an older `go` instead of switching
toolchains. It installs the binary to a directory on your `PATH`, and verifies the
install by starting the server and probing `/healthz`.

- **Release binaries** are embedded builds and already carry the BGE-small model
  and onnxruntime, so the script downloads nothing else for them.
- **Source builds** fetch the model (~133 MB) and the onnxruntime 1.28.1 library
  that matches your CPU (Linux x64 or aarch64, macOS arm64, Windows x64 or arm64). Intel macOS has no
  onnxruntime package for this version, so the installer stops there with a clear error.
- If the model fetch fails (for example HuggingFace is blocked), the binary is still
  installed, the manual steps are printed, and the script exits with status 1.
  A missing Go or C compiler, or a failed source build, stops the script before
  anything is installed.
- **Source builds clone the tag** named by `HYATLAS_VERSION`. The default branch is
  built instead only when that tag is missing and `HYATLAS_VERSION` is not set, and
  the installer warns about it. If you set `HYATLAS_VERSION` and the tag is missing,
  the install fails.
- **Go 1.26 or newer** is required for source builds. A plain `go build` with an
  older Go and the default `GOTOOLCHAIN=auto` fetches the toolchain that `go.mod`
  names (1.26.5). The installer does not do that: it stops on an older `go`.
- **Verification** starts the server on a free loopback port and waits about 15
  seconds for `/healthz`. The last line says which of four outcomes happened:

  | Final line | Exit | Meaning |
  |---|---|---|
  | `installed and verified` | 0 | The server answered `/healthz` with the BGE embedder (an embedded release binary, or a source build with its model). |
  | `binary verified, model missing` | 1 | The server answered `/healthz` only with the stub embedder (`HYATLAS_EMBED_BASE=local`). That shows the binary runs, not that embeddings work. The exit code is the model step's. |
  | `NOT verified` | 1 | The server did not answer `/healthz`. Start `hyatlas-go` by hand to see its error. |
  | `skipped, not verified` | 0 | A source build with `HYATLAS_NO_MODEL=1`. Without the model the server cannot start, so nothing was probed. |

- **Setup questions.** The installer asks for the mode, the LLM endpoint and the key
  on the terminal. Under `curl | bash` it asks on `/dev/tty`. With no terminal at all
  it asks nothing. Any `HYATLAS_MODE`, `HYATLAS_LLM_BASE`, `HYATLAS_LLM_MODEL` or
  `HYATLAS_LLM_KEY` already exported are saved to `$HERMES_HOME/.env` (default
  `~/.hermes/.env`), which is created with mode 0600.

Useful env vars (installer only):

| Variable | Purpose | Default |
|---|---|---|
| `HYATLAS_VERSION` | Release tag to install. A source build clones this tag (see above) | `v5.0.0` |
| `HYATLAS_INSTALL_DIR` | Where the binary goes | `~/.local/bin` (Windows: `%LOCALAPPDATA%\hyatlas`) |
| `HYATLAS_MODEL_DIR` | Where the installer caches the model (source builds) | `~/.hyatlas/models` (Windows: `%LOCALAPPDATA%\hyatlas\models`) |
| `HYATLAS_MODE` | Extraction mode written to the Hermes `.env`: `lite` \| `pro` \| `ultra`. Any other exported value stops the installer with an error and nothing is written | `ultra` (asked interactively) |
| `HYATLAS_LLM_BASE`, `HYATLAS_LLM_MODEL`, `HYATLAS_LLM_KEY` | LLM endpoint, model and key (asked interactively if unset) | *(none)* |
| `HYATLAS_NO_MODEL=1` | Skip the model download on source builds | (downloads) |

The server's own variables (`HYATLAS_SYNC_EXTRACT`, `HYATLAS_CONSOLIDATE_*`,
`HYATLAS_RAW_RETENTION`, and the rest) are listed in the configuration table below.

---

### Manual install (3 steps)

<details>
<summary><strong>Step 1 — Prerequisites</strong> (click to expand)</summary>

| OS | What's needed | Install command |
|---|---|---|
| **Linux** | Go 1.26+, gcc (for cgo) | `apt install golang-go gcc` (or distro equivalent) |
| **macOS** | Go 1.26+, Xcode CLI tools | `xcode-select --install` + install Go 1.26+ from [go.dev](https://go.dev/dl/) |
| **Windows** | Go 1.26+, MinGW-W64 (for cgo) | `winget install BrechtSanders.WinLibs.POSIX.UCRT` then restart terminal |

> **cgo is required** — onnxruntime-go links against the platform's C runtime via cgo. You need a C compiler (gcc, clang, or MinGW-W64).

</details>

<details>
<summary><strong>Step 2 — Build</strong></summary>

```bash
git clone https://github.com/tuancookiez-hub/HyAtlas-Memory.git
cd HyAtlas-Memory
go build -o hyatlas-go ./cmd/hyatlas-go                     # plain build (small; reads the model from a models/ folder at runtime)
go build -tags embedded -o hyatlas-go ./cmd/hyatlas-go       # embedded build (about 160 MB, model and onnxruntime bundled in)
```

> **For the embedded build to compile**, `cmd/hyatlas-go/models/` must contain four files, because
> `go:embed` lists them by name:
> `bge-small-en-v1.5.onnx`, `bge-small-en-v1.5.onnx.data` (an empty file is fine),
> `vocab.txt`, and the onnxruntime library for your platform: `libonnxruntime.so`
> on Linux, `libonnxruntime.dylib` on macOS, `onnxruntime.dll` on Windows. See
> [Model assets](#model-assets) for where to get them.

</details>

<details>
<summary><strong>Step 3 — Run</strong></summary>

```bash
# Local BGE embeddings (the "no Python" path) are the default. Set HYATLAS_MODEL_DIR
# only for a plain build whose model is not in one of the search-order folders in
# "Model assets" below. An embedded build ignores it.
export HYATLAS_EMBED_BASE=bge
export HYATLAS_MODEL_DIR=/path/to/models

# Required for LLM extraction in pro/ultra. No endpoint is assumed: without all
# three the server stores the raw trace only and reports llm=unconfigured.
# Any OpenAI-compatible API works, including a local one.
export HYATLAS_LLM_BASE="https://inference-api.nousresearch.com/v1"   # example
export HYATLAS_LLM_MODEL="poolside/laguna-s-2.1:free"                 # example
export HYATLAS_LLM_KEY="your-nous-agent-key"

./hyatlas-go
```

The server listens on `127.0.0.1:19528` (loopback only by default). It has no
authentication, so keep it on loopback. Use `HYATLAS_GO_HOST` to change the bind
address only if you understand the exposure.

**Who may talk to it.** The server refuses requests that a web page could make on
your behalf, on every bind address:

- A `Host` header that names a DNS name is refused with 403, including on
  `/healthz`. Only `localhost` and IP literals pass. This blocks DNS rebinding.
  To accept a hostname, such as a LAN name or a reverse proxy, list it in
  `HYATLAS_ALLOWED_HOSTS`. Entries are hostnames (no scheme, and any port in an
  entry is ignored). Then the server accepts that name.
- An `Origin` header that is not loopback, not the request's own host, and not in
  the allowlist is refused with 403. A `null` or non-http(s) origin is refused too.
- A request with `Sec-Fetch-Site: cross-site` is refused with 403.
- Requests with no `Origin` header (curl, the Hermes plugin) are not affected by the
  `Origin` rule, and the server's own `/dashboard/` pages are not affected.

Each write returns an `extraction_status`: `pending` (extraction runs in the
background), `done` or `failed` (the write waited for extraction), `unconfigured`
(no LLM endpoint, model or key), or `skipped` (lite mode).

### Privacy — what leaves your machine

The server binds loopback only, but **loopback is not the whole story**, and the
default configuration is not fully local:

| What | Goes where | Default | How to keep it local |
|---|---|---|---|
| **Memory text** (each write's text, sent for extraction) | The extraction LLM. Each write is one request, and a failed call or unparseable reply is retried once. From the Hermes plugin, a write is one turn: the user's message and the assistant's text only. Tool calls, tool output, system messages and Hermes compaction summaries are not sent. Each message is capped at 4,000 characters and the turn at 12,000. One extraction call sends at most 16,000 bytes of the write's text (the stored raw row keeps the full text) | **Nowhere** — no endpoint is shipped, so an unconfigured server makes no LLM call and reports `unconfigured` | Already opt-in: set `HYATLAS_LLM_BASE`/`_MODEL`/`_KEY` to choose where it goes. Point them at a local OpenAI-compatible server to keep it on-machine, or use `HYATLAS_MODE=lite` |
| **Stored facts and schema patterns** (ultra only) | The same LLM, by the consolidation pass. One request per owner (`user_id`/`agent_id` pair) that is due: one of its topic clusters has changed members since the cluster's last successful call. An owner with one fact, or with nothing due, makes no request. Each request covers one cluster and carries up to `HYATLAS_CONSOLIDATE_BATCH` (50) facts of that owner, each cut to 400 characters with its fact and turn IDs, plus up to 20 existing schema patterns cut to 200 characters. Facts that a pass merges or drops are superseded: kept and hidden from search, not deleted. Each drop is stored with its reason. Once a day at most per owner (`HYATLAS_CROSS_SCHEMA_EVERY`, `off` to disable), one more request sends that owner's schema texts (up to 40, each cut to 300 characters) to look for patterns that span topics | Nowhere until an endpoint is configured | Use `pro` or `lite` |
| **Embeddings** (each memory's text, and each search query) | In-process BGE-small (onnxruntime-go) | **Local** — `HYATLAS_EMBED_BASE=bge`, no network | Already local. If you set `HYATLAS_EMBED_BASE` to a URL, the text goes there instead, in every mode, including `lite` |
| Stored memories, vector index, graph | `HYATLAS_GO_DATA` (default `./data`) | **Local** | Already local |
| Telemetry / usage reporting | — | **None.** The only outbound HTTP the server makes is to the LLM and embedding endpoints you configure | — |

So out of the box: **embeddings and storage are local, and extraction stays off
until you configure an endpoint.** Once `HYATLAS_LLM_BASE`, `HYATLAS_LLM_MODEL`
and `HYATLAS_LLM_KEY` are all set, every write in `pro` or `ultra` is sent to that
endpoint to derive facts, summaries and intentions. That is the point of the
feature, and it means choosing the endpoint is choosing where the text goes. The
endpoint is yours to choose: any OpenAI-compatible API, including one on your own
machine. To keep conversation text on the machine, set `HYATLAS_MODE=lite`: no LLM
call is made at all, so only the raw trace and local embeddings are stored.
(`lite` keeps text local only while `HYATLAS_EMBED_BASE` is `bge` or `local`; an
HTTP embedder receives the text too.)

The three modes form a ladder of reasoning scope, not of latency:

| Mode | LLM calls | Reasoning scope | Layers | Consolidation |
|---|---|---|---|---|
| `lite` | none | — | **1 / 8** — L2 Raw only | no |
| `pro` | one per write, plus one per episode summary | within one turn | **6 / 8** — L1, L2, L3, L4, L7, L8 | no |
| `ultra` *(default)* | one per write **+** periodic batch | **across memories and time** | **8 / 8** at steady state (7 / 8 with `HYATLAS_CONSOLIDATE_GRAPH=off`) | **yes** |

The two systems own disjoint layers:

- **System1 (per turn)** — L1 Profile, L2 Raw, L3 Fact, L7 Intention, L8 Entity pages.
  What one turn can actually evidence. L4 Summary comes from **episodes**: the
  writes of one owner with no gap longer than `HYATLAS_EPISODE_GAP` (30 minutes)
  form one stretch of work, which gets one summary when it ends. That costs one LLM
  call per episode, not per write.
- **System2 (slow path)** — L5 Knowledge, L6 Schema. A relation worth keeping is
  corroborated by more than one turn, and a schema is a *recurring* pattern, so
  neither can come from a single turn. Ultra is the only mode that runs System2,
  which is why it is the only one that fills L5 and L6. `HYATLAS_CONSOLIDATE_GRAPH=off`
  stops L5 (and the arc).

Whether a write *blocks* on its extraction is a separate knob
(`HYATLAS_SYNC_EXTRACT=on|off`), not part of the mode. Pro blocks by default and
ultra does not, but either can be overridden — capability follows the mode,
latency follows the knob.

| `HYATLAS_SYNC_EXTRACT` | Effect |
|---|---|
| *(unset)* | follow the mode: `pro` blocks, `ultra` returns immediately |
| `on` | the write waits for extraction and reports `done` / `failed` |
| `off` | the write returns `pending`; extraction runs behind it |

Ultra-only tuning:

| Variable | Default | Meaning |
|---|---|---|
| `HYATLAS_CONSOLIDATE_EVERY` | `6h` | how often the slow path runs |
| `HYATLAS_CONSOLIDATE_BATCH` | `50` | max facts per owner per consolidation call |
| `HYATLAS_CONSOLIDATE_GRAPH` | on | `off` (also `false`, `0`, `no`) stops consolidation writing L5 knowledge edges and the cross-session arc; the prompt then does not ask for them. Each edge is also stored as a searchable L5 memory ("Foxtrot uses Postgres 16") |
| `HYATLAS_CONSOLIDATE_PARALLEL` | `2` | calls run at once (1 to 4) |
| `HYATLAS_CONSOLIDATE_CATCHUP` | `20m` | interval between passes while clusters are still due |
| `HYATLAS_CONSOLIDATE_RECLUSTER` | *(unset = never)* | rebuild an owner's clusters after this long |
| `HYATLAS_RAW_RETENTION` | *(unset = never delete)* | age after which uncited L2 Raw is deleted |

Durations are Go durations (`30m`, `6h`, `2160h`) or a plain number of seconds.
Go has no `d` unit, so write 90 days as `2160h`. A value that does not parse is
logged and treated as unset, so raw decay stays off.

`HYATLAS_CONSOLIDATE_BATCH` caps the facts one owner sends per call. An owner with
more facts than the cap is split into several clusters, each its own call.

`HYATLAS_RAW_RETENTION` is opt-in because it deletes. An L2 raw row is kept if a
live graph edge cites it (as its primary source or any of its sources), or if a
live fact (L1 or L3) was extracted from it. Only raw rows that are old and cited by
nothing are removed. The decay pass runs once per consolidation pass, so raw rows
can age out only when a pass runs.

Facts that the ultra pass merges or drops are superseded, not deleted: they keep
`invalid_at` and `superseded_by`, and `GET /api/v1/list` returns them only with
`include_superseded=true`.

The `8 / 8` above is steady state, not the first minute. A fresh ultra install
sits at 6/8 until the slow path first runs, which is up to `6h` away by default. L5
is filled only when a pass finds relations corroborated by at least two turns, and L6 only when a pass finds recurring patterns. To run a pass now, instead of waiting for the tick:

```bash
curl -X POST http://127.0.0.1:19528/api/v1/digest
```

The response wraps the pass in `report`: `digest_ok: true`, then `report` with
`facts_in`, `owners_run`, `owners_unchanged`, `skipped_owners`, `clusters_run`,
`clusters_pending`, `merged`, `edges`, `dropped`, `schemas`, `arc`, `pruned_raw`,
`protected_raw`, `duration_ms` and `errors`. `edges` counts distinct L5 edges created. Re-citing an existing edge adds
evidence and is not counted.

`/api/v1/status` carries `consolidations` (the number of completed passes) and
`last_consolidated` (the last report), so "the slow path ran" is checkable rather
than something you have to take on faith. Both reset when the server restarts, so
they count passes since the current process started. `consolidations` is `-1` when
the mode has no slow path (`lite` and `pro`). A pass that finds nothing to reconcile
still reports as run with zero changes, which is what distinguishes it from a pass
that never happened. An owner whose facts have not changed since its last successful
pass counts under `owners_unchanged` and is not sent to the LLM again.

At the end of a pass, an owner with at least 4 live schemas from at least 2 topics also gets
a **cross-topic pass**, at most once per `HYATLAS_CROSS_SCHEMA_EVERY` (24h; the last run is kept
in `consolidate_state.json`, so a restart does not repeat it). One extra LLM call, at most once a
day per owner, sends that owner's schema texts (newest 40) and asks for up to 3 patterns that hold
across two or more of them. Each is written as a new L6 schema marked `cross_topic`, with the
facts behind the schemas it generalises as evidence, unless the owner already has a schema that
says the same (the 0.92 duplicate guard). Existing schemas are never retired or edited by it.
The report counts them under `cross_schemas`.

Facts are consolidated in **topic clusters** of up to `HYATLAS_CONSOLIDATE_BATCH`
facts, built once per owner and kept in `consolidate_state.json`. An owner here is a
person: user IDs grouped by `HYATLAS_USER_ALIASES` are consolidated together, so a
contradiction between facts written under two of their IDs meets in one call. A new fact joins the
cluster of its nearest neighbour (similarity 0.55 and up) when that cluster has room,
otherwise the newest time-ordered cluster. A cluster is due only when its members
changed since its last successful call, so after the first full coverage a pass
handles just the clusters that received new facts. A pass runs due clusters across
owners, up to `HYATLAS_CONSOLIDATE_PARALLEL` (2) calls at once, and starts no call
when less time is left in its 10-minute budget than a call takes: 1.25 times the
median of recent successful calls, at least 3 minutes. While clusters are still due
(`clusters_pending` > 0) the next pass runs after `HYATLAS_CONSOLIDATE_CATCHUP` (20m)
instead of `HYATLAS_CONSOLIDATE_EVERY`, and a server started with work pending begins
with a catch-up pass. How long the first coverage takes depends on the model: on a
free model with 25-fact clusters a pass ran 7 clusters in 9 minutes, about half a
day for ~150 clusters. Progress is saved after every cluster. A cluster that fails
three passes in a row is skipped until its members change or 24 hours pass, and the
skip is listed in `errors`; when two or more calls of a pass fail and none succeeds,
the provider is taken to be down and no cluster is charged. A failed LLM call, merge or supersede makes the cluster
retry on the next pass. A failed arc, schema, L5 edge or L1 mirror
write is listed in `errors` but does not cause a retry, because the facts were
already reconciled.

Otherwise the endpoint is yours to choose per the tier you are on — set
`HYATLAS_LLM_BASE`, `HYATLAS_LLM_MODEL` and `HYATLAS_LLM_KEY` to any
OpenAI-compatible API, or point `HYATLAS_LLM_BASE` at a server you host
(ollama, vLLM, llama.cpp, LM Studio) and leave `HYATLAS_EMBED_BASE=bge`.

**Nothing is transmitted until all three are set.** There is no default endpoint,
so a fresh install makes no LLM call at all: writes store the raw trace plus
local embeddings, status reports `llm: "unconfigured"`, and each write reports
`extraction_status: "unconfigured"`. Once you configure an endpoint, extraction
runs on every write in `pro` and `ultra` and your turn text goes there — so
choosing the endpoint is choosing where memory text leaves the machine. Set
`HYATLAS_MODE=lite` to opt out entirely regardless of configuration.

When the Hermes plugin spawns this server it passes an explicitly allowlisted
environment — OS essentials plus `HYATLAS_*` only — rather than a copy of the
agent's environment, so provider API keys the agent holds do not reach the
server process. The plugin forwards only the non-secret LLM endpoint and model
settings, and only when you have set them in the plugin config. It forwards no
LLM key at spawn time. A key reaches the server only if you
provide it: your own `HYATLAS_LLM_KEY`, a plain-text `HYATLAS_LLM_KEY_FILE`, the
`llm_key` secret saved by `hermes memory setup`, or a launcher or tool you run that
posts it to `POST /api/v1/llm/key` from the same machine (kept in memory only). A
Nous Portal API key, or the key of any OpenAI-compatible provider, works. Until a key
arrives,
`/api/v1/status` reports `llm: "awaiting_key"` and writes are stored without
extraction; once a key arrives the catch-up loop extracts them (see
`HYATLAS_CATCHUP_EVERY`), and `/api/v1/status` shows how many are still waiting
as `unextracted`.

**Neither the server nor its launcher reads another program's credential file.**
Earlier versions of the sample launcher read Hermes' `auth.json`; a program that
opens another application's credentials and then calls the internet is what
credential stealers do, and behaviour-based antivirus (Bitdefender, for one) can
quarantine it together with every file it wrote. The extraction key is your own. `HYATLAS_LLM_KEY_FILE` takes a plain-text token file only, so it cannot be pointed at a JSON credential file.

**Optional: a local memory model (Hy-Memory-30B-A3B).** If you want extraction
and consolidation to stay on your machine, Tencent's
[Hy-Memory-30B-A3B](https://huggingface.co/tencent/Hy-Memory-30B-A3B) (Apache-2.0)
is a good fit. It is trained for exactly this job, writing long-term memory:
deciding what to keep and how new facts update old ones. Tencent's model card
scores it level with large general models as a memory writer. It is a
mixture-of-experts model with about 30B parameters in total and about 3B active
per token, so it runs faster than its size suggests. **It is heavy**, though:

| Setup | Build | Needs |
|---|---|---|
| **Minimum** | Q4_0 / Q4_K_M GGUF (17–18 GB) | 24 GB of RAM and a modern 6-core CPU with AVX2. No GPU needed: with about 3B parameters active per token it runs on the CPU, roughly 8–15 tokens/s on DDR4 |
| Comfortable | Q4_K_M GGUF | 32 GB of RAM plus a 6–8 GB GPU, with the experts kept in system RAM (about 1.5–2× faster) |
| Full speed | Q4_K_M GGUF | 24 GB+ of VRAM, with the whole model on the GPU |
| Higher precision | Q8_0 GGUF (about 32 GB) | 48 GB of VRAM, or 64 GB of RAM |
| Full weights | BF16 (vLLM, SGLang), about 60 GB | Data-centre GPUs |

The model stays loaded the whole time, so on a 24–32 GB machine it takes most of
the memory. Builds below 4 bits (Q2, Q1, TQ1, 4–9 GB) load on 12–16 GB of RAM, but
they lose too much accuracy for memory writing: wrong facts and broken JSON.

Serve it from any OpenAI-compatible server and point HyAtlas at it. For example,
with llama.cpp and a community GGUF:

```bash
llama-server -m Hy-Memory-30B-A3B-Q4_K_M.gguf --port 8080 -c 32768 --n-cpu-moe 48 --jinja --chat-template-kwargs '{"reasoning_effort":"no_think"}'
```
```bash
export HYATLAS_LLM_BASE="http://127.0.0.1:8080/v1"
export HYATLAS_LLM_MODEL="hy-memory"
export HYATLAS_LLM_KEY="local"   # any non-empty value; a local server ignores it
```

Notes:
- `--n-cpu-moe` keeps that many layers' experts in system RAM. Raise it until
  the model fits your VRAM, and lower it for speed.
- The model card runs it with `reasoning_effort: "no_think"`. Set that on the
  server as shown, because HyAtlas does not send it per request.
- To try it without giving up a hosted model, set it as the fallback instead
  (`HYATLAS_LLM_FALLBACK_BASE`, `HYATLAS_LLM_FALLBACK_MODEL`). It then answers
  only when the primary fails.
- Consolidation prompts are several thousand tokens. On a mid-range desktop
  with the experts in RAM, expect minutes per consolidation call. That is fine
  for a background pass, but slower than a hosted model.
- It was trained on the Mem0, MemOS and Hy-Memory prompt formats. HyAtlas uses
  its own, so check a few consolidation passes before relying on it.

**All configuration is via environment variables** — the binary reads no settings from its command line:

| Variable | Default | Purpose |
|---|---|---|
| `HYATLAS_GO_PORT` | `19528` | HTTP listen port |
| `HYATLAS_GO_HOST` | `127.0.0.1` | Bind address (loopback only by default). IPv6 literals work with or without brackets |
| `HYATLAS_ALLOWED_HOSTS` | *(empty)* | Comma-separated hostnames the server accepts in `Host` and `Origin`, in addition to localhost and IP literals. A DNS name not listed here gets 403 on every route, including `/healthz`. Entries are hostnames; a port in an entry is ignored. Add a name only if you reach the server through it, such as a reverse proxy or a LAN hostname. |
| `HYATLAS_GO_DATA` | `./data` | Data directory (relative paths resolve against the working directory): chromem collections, `doc_index.json`, `consolidate_state.json`, and by default `graph.json` |
| `HYATLAS_GRAPH_PATH` | `<data>/graph.json` | L5 graph store location |
| `HYATLAS_EMBED_BASE` | `bge` | `bge` = local in-process BGE embedder (no network). Set to a URL for an OpenAI-compatible embedder, or `local` for a deterministic stub that is not semantic. |
| `HYATLAS_EMBED_MODEL` | `text-embedding-3-small` | Model name sent to an OpenAI-compatible embedder. Used only when `HYATLAS_EMBED_BASE` is a URL. |
| `HYATLAS_EMBED_KEY` | (empty) | Bearer token for that embedder. Used only when `HYATLAS_EMBED_BASE` is a URL. |
| `HYATLAS_MODEL_DIR` | *(unset: search order below)* | Where the BGE model lives, for a plain build. When set, it is the only directory searched. When unset, the server looks in `<cwd>/models`, then `<exe dir>/models`, then `~/.hyatlas/models` (Windows `%LOCALAPPDATA%\hyatlas\models`). An embedded build ignores this variable. |
| `HYATLAS_MODE` | `ultra` | `lite` \| `pro` \| `ultra`. An unrecognised value is fatal at startup. See the mode table above. |
| `HYATLAS_SYNC_EXTRACT` | *(follows the mode)* | `on` \| `off`. Whether a write waits for extraction. An unrecognised value is fatal at startup. |
| `HYATLAS_CONSOLIDATE_EVERY` | `6h` | Ultra only: interval between slow-path passes. Must be positive in ultra: `0`, `off`, `false`, `no` or a negative value is fatal at startup; use `pro` to run without the pass. |
| `HYATLAS_CONSOLIDATE_BATCH` | `50` | Ultra only: max facts per owner per consolidation call. Larger owners are split into several clusters, one call each. |
| `HYATLAS_CONSOLIDATE_GRAPH` | on | Ultra only: `off` (also `false`, `0`, `no`) stops consolidation writing L5 knowledge edges and the cross-session arc, and the prompt then does not ask for them. Each edge is stored in the graph (drawn by the dashboard and the Desktop starmap) and as a searchable L5 memory; edges from older versions are indexed for search at startup. |
| `HYATLAS_CONSOLIDATE_PARALLEL` | `2` | Ultra only: how many consolidation calls run at once (1 to 4) |
| `HYATLAS_CONSOLIDATE_CATCHUP` | `20m` | Ultra only: the interval between passes while clusters are still due |
| `HYATLAS_CONSOLIDATE_RECLUSTER` | *(unset = never)* | Ultra only: rebuild an owner's topic clusters after this long; clusters whose members are unchanged keep their progress |
| `HYATLAS_CROSS_SCHEMA_EVERY` | `24h` | Ultra only: the least time between two cross-topic schema passes for one owner; `0` or `off` disables it. The pass makes one extra LLM call, sending that owner's schema texts, only for an owner with at least 4 schemas from at least 2 topics |
| `HYATLAS_RAW_RETENTION` | *(unset = never delete)* | Ultra only: age after which an L2 raw row cited by no live edge or fact is deleted |
| `HYATLAS_USER_ALIASES` | *(unset = no aliases)* | Groups of user IDs that are one person, for search: groups separated by `;`, IDs in a group by `,`, e.g. `"221727702992945152,default,hermes-memory-archive"`. A search for any ID in a group covers the whole group, and so do list, write-time de-duplication, the related facts shown to extraction, consolidation, forget, episodes and the Now page. Episodes and Now pages are kept under the first ID of the group |
| `HYATLAS_MIN_SCORE` | `0.60` | Search drops vector hits below this cosine similarity. `0` disables the floor. A request may override it with `min_score` |
| `HYATLAS_DEDUPE_SCORE` | `0.92` | Write-time de-duplication: a new L3 fact at or above this similarity to the owner's nearest live fact supersedes it. `0` disables it |
| `HYATLAS_ADMIN` | off | `on` enables the two `/api/v1/admin/*` maintenance endpoints (see *Maintenance (admin)* in the API Reference), and bulk delete (`/api/v1/delete_all` by layer, user, agent or `all`). Otherwise they return 403. Deleting one memory by `id` needs no switch |
| `HYATLAS_CATCHUP_MAX_AGE` | `168h` (7 days) | Pro and ultra: how old a raw memory may be and still be caught up. Older rows, and rows written in lite mode, are never re-extracted automatically (`/api/v1/reprocess` still can). `0` or `off` means no age limit |
| `HYATLAS_CATCHUP_EVERY` | `10m` | Pro and ultra: how often the server re-extracts raw memories that extraction never reached (written while no key was set, or whose extraction call failed). Up to 20 per run, oldest first, one at a time; a row under 2 minutes old is left alone, and the run stops at the first model error. A reply that cannot be parsed counts a try on that row and the run goes on; after 3 tries the row is left alone. Only rows written in pro or ultra, and younger than `HYATLAS_CATCHUP_MAX_AGE`, are taken. A key arriving also triggers a run. `0`, `off`, `false` or `no` turns it off |
| `HYATLAS_LLM_BASE` | *(unset)* | OpenAI-compatible LLM endpoint. **Memory text is sent here once you set it** — see *Privacy* above. Unset means no LLM call at all. |
| `HYATLAS_LLM_MODEL` | *(unset)* | LLM model name. Base, model and key must all be set for extraction to run. |
| `HYATLAS_LLM_KEY` | (empty) | LLM bearer token |
| `HYATLAS_LLM_KEY_FILE` | (empty) | Read the key live from this file on every call, for a rotating key file of your own. The file must hold the token as plain text. A file whose content starts with `{` (JSON, such as another program's credential file) is refused with one warning in the log, and the key from `HYATLAS_LLM_KEY` is used instead. Wins over `HYATLAS_LLM_KEY`, which is the fallback if the file cannot be read or is refused. A key posted to `POST /api/v1/llm/key` wins over both. |
| `HYATLAS_RECENCY` | on | `off` stops newer memories winning close calls in search (see *Search*) |
| `HYATLAS_MMR_LAMBDA` | 0.75 | Relevance weight of the diversity pass in search, in (0, 1]; `1` turns it off (see *Search*) |
| `HYATLAS_INTENTION_TTL` | `168h` (7 days) | How long an L7 intention without a due date stays in search results. Older intentions are kept but not returned. `0`, `off`, `false` or `no` means no limit: they are all returned. An intention with a due date stays until a day after it is due, then drops out |
| `HYATLAS_SNAPSHOT_EVERY` | `24h` | How often the server zips its data directory (first one a minute after start). `0` or `off` turns snapshots off |
| `HYATLAS_SNAPSHOT_KEEP` | `7` | How many snapshots to keep; older ones are deleted |
| `HYATLAS_SNAPSHOT_DIR` | `<data>-snapshots` | Where snapshots go: a folder next to the data directory by default; do not point it inside the data directory |
| `HYATLAS_RECONCILE` | `off` | `on`: after extraction, one more LLM call compares the new facts with similar stored ones (cosine 0.70 or more) and merges repeats (UPDATE, which keeps a recurring event as a series), retires facts that are no longer true (SUPERSEDE), or links related facts without retiring them (LINK). Doubles the LLM calls per write: meant for a local model, not a hosted free tier |
| `HYATLAS_EPISODE_GAP` | `30m` | pro and ultra: a gap between an owner's writes longer than this ends an episode of work, which then gets one L4 summary. `0` or `off` writes no episode summaries |
| `HYATLAS_NOW_EVERY` | `15m` | How often an owner's Now page may be rebuilt after writes (pro and ultra only). `0` or `off` rebuilds after every write |
| `HYATLAS_USAGE_LEARNING` | on | `off` stops search learning from which recalled memories replies actually used |
| `HYATLAS_LLM_FALLBACK_MODEL` | *(unset)* | A second model, tried only when a call to the primary fails (error, empty reply or timeout). The primary then gets two thirds of the call's time. Unset means no fallback |
| `HYATLAS_LLM_FALLBACK_BASE` | *(the primary's)* | OpenAI-compatible endpoint for the fallback model |
| `HYATLAS_LLM_FALLBACK_KEY` | *(see purpose)* | Key for the fallback endpoint. Unset reuses the primary key or key file only when the fallback is on the primary's host; a fallback on another host gets no key rather than the primary's |
| `HYATLAS_EXTRACT_TIMEOUT` | `300s` | How long one extraction call may take |

The binary reads no settings from the command line. It answers only `--version`
and `--help`; any other argument is refused instead of starting a second server.

**Durations.** Every duration setting (the `HYATLAS_CONSOLIDATE_*` intervals, `HYATLAS_RAW_RETENTION`, `HYATLAS_CATCHUP_EVERY`, `HYATLAS_EPISODE_GAP`, `HYATLAS_NOW_EVERY`, `HYATLAS_INTENTION_TTL`, `HYATLAS_SNAPSHOT_EVERY`) reads a value the same way. `15m` or `6h` is a Go duration, a bare number is seconds, and `0`, `off`, `false` or `no` turns the feature off. An empty value uses the default. A value that is none of these logs a line and uses the default, so a typo never changes the schedule silently.

**Snapshots.** The server backs itself up: every `HYATLAS_SNAPSHOT_EVERY` it writes
`hyatlas-<UTC time>.zip` of the whole data directory to `HYATLAS_SNAPSHOT_DIR`,
pausing writes while it copies, and keeps the newest `HYATLAS_SNAPSHOT_KEEP`. To
restore, stop the server, replace the data directory with a snapshot's contents,
and start it again.

**Stopping.** Ctrl-C or SIGTERM stops the server cleanly: it finishes the requests in
progress, waits up to 10 seconds for background extractions that writes just served,
then writes the doc index and usage counts. Whatever extraction is still left is
picked up by the catch-up loop on the next start. A hard kill skips all of this, so
the Windows launcher (`hyatlas-go.ps1 stop`) and the Hermes plugin's stop on Windows
call `POST /api/v1/flush` before they stop the process.

---

## Model assets

The BGE-small model + the platform-matching onnxruntime shared library live in `models/` (gitignored). For a plain build, the server reads them at runtime. For an embedded build, `go:embed` bundles them into the binary at compile time from `cmd/hyatlas-go/models/` (copy the same files there before building), so the release binary (built with `-tags embedded`) needs no model folder at all.

**Where a plain build looks** (when `HYATLAS_MODEL_DIR` is unset), in order:

1. `<cwd>/models` (a checkout run from the repo root)
2. `<exe dir>/models` (the folder the binary sits in)
3. the installer's default: `~/.hyatlas/models`, or `%LOCALAPPDATA%\hyatlas\models` on Windows

If `HYATLAS_MODEL_DIR` is set, that directory is the only one searched. A plain build without a model in the searched places refuses to start and names every directory it checked. An embedded build never searches these places: it unpacks the bundled model into a temporary directory at startup.

**Directory layout (per platform):**

| OS | Models dir contents |
|---|---|
| Windows | `bge-small-en-v1.5.onnx` + `.onnx.data` + `vocab.txt` + `onnxruntime.dll` |
| Linux | `bge-small-en-v1.5.onnx` + `.onnx.data` + `vocab.txt` + `libonnxruntime.so` |
| macOS | `bge-small-en-v1.5.onnx` + `.onnx.data` + `vocab.txt` + `libonnxruntime.dylib` |

**Where to get them:**
- Model: `https://huggingface.co/Xenova/bge-small-en-v1.5/resolve/main/onnx/model.onnx` (saved as `bge-small-en-v1.5.onnx`) and `.../resolve/main/vocab.txt`. The release workflow and the installer use these URLs.
- onnxruntime 1.28.1: the release archives that `.github/workflows/release.yml` downloads, `onnxruntime-<platform>-1.28.1` from [microsoft/onnxruntime releases](https://github.com/microsoft/onnxruntime/releases). Take the `lib/` file for your platform (`onnxruntime.dll`, `libonnxruntime.so` or `libonnxruntime.dylib`).

**To regenerate the ONNX from the HuggingFace model**, see `scripts/export_bge_onnx.py`.

### Version pins (critical)

- `onnxruntime_go` **v1.32.0** — declares ONNX API 28
- `onnxruntime` **1.28.1** shared library — must expose API 28
- The `.data` external weights resolve relative to the process **CWD**. The embedder `chdir`s to the model dir while it loads the model, then changes back.

---

## What changed since v3.5.0

- **Pure Go rewrite** — single binary (about 160 MB embedded release), no Python venv, no zvec, no Kuzu, no FastAPI
- **In-process BGE embeddings** via onnxruntime-go (cgo) — no HTTP embed subprocess
- **L4 Summary enabled** — was dormant in v3.5
- **L5 bitemporal graph (v4.1.0+)** — every L5 relation carries its source L2 memory IDs plus a bitemporal timestamp; the `/api/v1/graph-as-of?ts=<unix>` endpoint lets you rewind the graph to any past moment.
- **Mind Palace (v4.1.0+)** — a temporal visualization of the L5 knowledge graph in the Hermes Desktop `hyatlas` pane. Its design is in [`plugins/hyatlas/desktop/SPEC.md`](plugins/hyatlas/desktop/SPEC.md). The Desktop app itself is not part of this repository.
- **Living memory (v4.6.0–v4.7.x)** — the Now page, L8 entity pages, usage learning, topic-clustered consolidation with drop reasons, guards and restore.
- **Precision per fact (v4.8.0)** — event dates and date-aware search, updates with counts, intention due dates, episode summaries, history on read, near-duplicate demotion, idle-time recency, and the localhost key hand-over that replaced reading `auth.json`.
- **A stable floor (v5.0.0)** — turns that were never extracted are caught up, forgetting mirrored from Hermes's memory tool, linked facts and recurring events under `HYATLAS_RECONCILE`, the current session's intentions first, one alias rule everywhere, a clean shutdown, and a faster, inverted-index search.
- **Smarter recall (v4.9.0)** — task experiences, schemas with evidence, long facts found by their sentences, an entity boost and graph-assisted recall, query-kind weighting, and an opt-in second reconcile call for local models.

## API Reference

Base URL: `http://127.0.0.1:19528`

Method notes: the handlers read their parameters from the query string, the JSON
body, or both. Where a method is shown, that is the one the Hermes plugin and the
docs use. Some handlers also accept other methods, so check `routes()` in `cmd/hyatlas-go/server.go`
if you depend on that. Every route is behind the Host/Origin guard described above.

| Method | Path | Parameters and response |
|--------|------|-------------------------|
| `GET` | `/healthz` | Liveness. Returns `{"status":"ok"}`. |
| `GET` | `/api/v1/status` | `status`, `version`, `vdb`, `embed`, `llm` (`ok` \| `unconfigured` \| `unused`), `llm_model`, `llm_base`, `mode`, `mode_detail`, `uses_llm`, `extract_sync`, `write_pipeline` (`ok` or `degraded: …`), `writes`, `searches`, `layers` (per layer, live rows; L5 = graph node count), `graph_nodes`, `graph_edges`, `unextracted` (live raw rows that extraction has not reached; the catch-up loop works through them, and lite always reports 0), `consolidations` (`-1` without a slow path; resets on restart), `last_consolidated` (last report; omitted until a pass has run). `graph_nodes` and `graph_edges` count all owners. |
| `GET` | `/api/v1/metrics` | `layers`, `total`, `graph_nodes`, `graph_edges` (all owners). |
| `POST` | `/api/v1/add` | Body: `text` (or `data`, required), `user_id`, `agent_id`, `session_id`, `metadata`. Returns `success`, `memory_id`, `extraction_status` (`done` \| `failed` \| `pending` \| `unconfigured` \| `skipped`). A missing text returns 400. |
| `POST` | `/api/v1/search` | Body: `query` (required), `limit`, `layer`, `user_id` and `agent_id` (strings, as the Hermes plugin sends them), `user_ids` and `agent_ids` (arrays; only the first entry of each is used), `min_score` (float, overrides `HYATLAS_MIN_SCORE`; `0` disables the floor), `reader` (ranking: `legacy`, `hybrid_tag` or hybrid by default; see *Search*), `session_id` (the caller's session: its own L7 intentions rank above other sessions'). Returns `memories`: `pages`, `profile`, `proactive`, `experiences` and `normal` lists, each item with `memory_id`, `content`, `score`, `layer`, `gmt_created`, `user_id`, `agent_id`; `order`, the channel names in the order to show them (`now` first, then the channels); and `now` when the owner has a Now page. |
| `GET` or `POST` | `/api/v1/list` | Query or body: `layer`, `user_id`, `agent_id`, `limit` (default 20), `offset`, `include_raw` (default on; `false` hides L2 rows when no layer is given), `include_superseded` (`true` also returns rows the ultra pass merged or dropped, with `invalid_at`, `superseded_by` and `superseded_how`, how the row was retired: `replaced`, `updated`, `merged`, `restated`, `dropped`, `done` or `forgotten`; `drop_reason` is added when there is one). A `user_id` lists the rows of every ID in its alias group. The string `all` is not special here. Returns `total`, `offset`, `limit`, `memories`, `layers`, `graph_nodes`, `graph_edges`. |
| `GET` or `POST` | `/api/v1/graph` | `node` (the L5 node ID), `user_id`, `agent_id`. Read from the query string or the JSON body; the body wins when both are set. `all` or empty means no owner filter. Returns `node`, `neighbors`, `node_count`, `edge_count` (for that owner), `extract_err`. |
| `GET` | `/api/v1/edges` | Query: `n` (default 500), `k_semantic` (default 3), `user_id`, `agent_id` (`all` = no filter). Returns `nodes`, `knowledge` (L5 relations, each with `sources`), `co_session`, `semantic`, `total_edges`. |
| `GET` | `/api/v1/learning/graph` | Query: `n`, `k_semantic`, `user_id`, `agent_id`. Returns the starmap feed: `nodes`, `edges`, `memory`, `stats`. |
| `GET` | `/api/v1/graph-as-of` | Query: `ts` (unix seconds, default now), `n` (default 500), `user_id`, `agent_id`. Returns `nodes`, `relations` and `as_of`, as they were at `ts` (world validity and recording axes). |
| `POST` or `DELETE` | `/api/v1/delete_all` | Query or body: `id`, `layer` (`*` = all), `user_id`, `agent_id`, `all` (`true`), `confirm` (`wipe-all`, the older spelling of `all`). Other methods return 405. A call with no scope (no `id`, `layer`, `user_id`, `agent_id`, or `all`) returns 400. Deleting one memory by `id` always works; a scoped delete (`layer`, `user_id`, `agent_id`) or `all` returns 403 unless the server runs with `HYATLAS_ADMIN=on`. Returns `deleted_count`. |
| `POST` | `/api/v1/flush` | Writes the buffered doc index and usage counts to disk now and returns `{"ok": true}`. A clean stop does this itself; a launcher calls it before a hard kill. It changes no data, so it needs no admin switch. Other methods return 405. |
| `POST` | `/api/v1/forget` | Body: `text` (required), `user_id`, `agent_id`, `reason`. Retires the owner's memory-tool raw rows with that text, and the rows derived from them, as `forgotten`. Returns `forgotten`, `derived`, `pages` and `edges` counts. See *Forget* below. |
| `POST` | `/api/v1/reprocess` | Body: `ids` (explicit raw IDs; extracted rows are re-extracted too), or `max` (default 200). Without `ids`, takes up to `max` raw rows that extraction has not reached, oldest first (by `ts`, then `id`). Extracted rows are dropped before the cut, so they do not use up `max`. Returns `reprocessed`, `failed`, `skipped`. `skipped` is 0 on both paths. In `lite` it extracts nothing: `skipped` is the number of rows it would have processed, and `note` says so. |
| `GET` | `/api/v1/digest` | Slow-path state. Returns `digest_ok: true`, `runs`, `last`, `last_at`, `graph_nodes`, `graph_edges`. In `lite` or `pro` it returns `digest_ok: false` with a `reason`. |
| `GET` | `/api/v1/now` | Query: `user_id`, `agent_id`. Returns `now`: the owner's Now page (`text`, `updated`) or `null`. |
| `POST` | `/api/v1/feedback` | Body: `recalled_ids` (the memory IDs a recall returned), `reply` (the assistant's reply), `query` (optional: the recall's query, whose words do not count as use), `user_id`, `agent_id`. Counts which recalled memories the reply used. Returns `ok`, `shown`, `used`. The Hermes plugin sends this after every turn. |
| `POST` | `/api/v1/digest` | Runs one slow-path pass now (ultra only). Returns `digest_ok` and `report` (fields in *Ultra-only tuning* above). A pass already running returns `digest_ok: false` with a `reason`. The pass is bounded by a 10-minute timeout, and a client that disconnects does not cancel it. |

**Stubs.** These endpoints exist for the v3.5-shaped dashboard and return fixed values:

| Path | Returns |
|---|---|
| `/api/quality-metrics` | `{"available": false, "reason": "quality scoring not ported to v4 yet"}` |
| `/api/coding-count` | `{"count": 0}` (the coding layer does not exist in v4) |
| `/api/coding-memories` | `{"memories": [], "total": 0}` |

**Dashboard adapter endpoints.** The web dashboard at `/dashboard/` reads these,
which return v3.5-shaped data built from the v4 store:
`/api/info`, `/api/memories`, `/api/layer-counts`, `/api/storage`,
`/api/metrics`, `/api/graph-counts`, `/api/layer-health`, `/api/l6-schemas`,
`/api/l5/graph`, and the three stubs above. `/api/graph-counts` reports
`l5_knowledge` and `relation_count` as totals over all owners.

### Add a memory

```bash
curl -X POST http://127.0.0.1:19528/api/v1/add \
  -H "Content-Type: application/json" \
  -d '{
    "text": "The user prefers concise responses and pushes back on hype",
    "user_id": "default",
    "agent_id": "default",
    "session_id": "session-001"
  }'
```

### Search

```bash
curl -X POST http://127.0.0.1:19528/api/v1/search \
  -H "Content-Type: application/json" \
  -d '{
    "query": "user communication style",
    "user_ids": ["default"],
    "agent_ids": ["default"],
    "limit": 5
  }'
```

`user_ids` and `agent_ids` are arrays; the server scopes by the first entry of
each. `user_id` and `agent_id` are single strings, the form the Hermes plugin
sends; search reads them as well as the arrays. With `HYATLAS_USER_ALIASES` set, a
search for any ID in an alias group covers the whole group.

Request fields beyond the example:

- `min_score`: a float that overrides `HYATLAS_MIN_SCORE` for this request. `0`
  disables the floor.
- `reader`: picks the ranking.
  - `legacy` (also `semantic`, `vector`): vector search only.
  - `hybrid_tag` (also `keyword`): keyword search only.
  - Anything else, or absent: hybrid. Hybrid fuses the vector ranking with a BM25
    keyword ranking (reciprocal rank fusion, k 60) over live memories other than L2
    raw. A keyword hit must contain all terms of a query of up to 3 terms, or three
    quarters (rounded up) of a longer one. Terms are runs of letters and digits,
    lower-cased; stopwords and 1-character terms are dropped.
  - The score floor applies to vector hits only.

In `lite` mode the keyword ranking also covers the raw (L2) rows, which are all
`lite` stores, so a query with an identifier (`19528`, `HYATLAS_SYNC_EXTRACT`) finds
the turn that mentions it. In `pro` and `ultra` an all-layer search leaves raw rows
out, as before.

Results are hybrid by default, floor-filtered, and free of repeated text. Vector
hits scoring below the floor are dropped, so an off-topic query can return nothing.
Hits whose text repeats another hit's (case and whitespace ignored) are dropped. Of
an L3 fact and its L1 Profile copy, the L1 copy is kept.

**Time counts.** Newer memories win close calls: each hit's ranking weight fades with
age (counted from the later of when it was written and when a reply last used it, so
an old memory still in use does not sink) to no less than 92% of its value (enough to move it about five places), on a half-life that follows how fast that kind of
memory goes stale — 3 days for intentions, 30 days for project state, summaries, raw
turns and graph relations, 180 days for preferences, decisions and lessons, and never
for L1 Profile and L6 Schema. Relevance still decides anything that is not close.
`HYATLAS_RECENCY=off` turns this off. L7 intentions older than
`HYATLAS_INTENTION_TTL` (7 days) are left out of results altogether: an intention
is what the user is doing now, and weeks later it is history. An intention with a
due date ("the interview next Tuesday") stays until a day after it is due instead.

**Dates in the query.** A query that names a time is read for it: `today`,
`yesterday`, `N days ago`, `last 3 days` / `past 2 weeks`, `this week`, `last week`,
`this month`, `last month`, `last monday`, `oct 5` / `5 october`, `in november` /
`november 2026`, `2026-10-05` and `2026-10`. Facts dated in that window (by the
`event_at` extraction gives them, or else by when they were written) that the
search did not find yet are added, and hits outside the window move down a few
places. Extraction gives a fact `event_at` when the input says or implies when it
happened ("yesterday" is resolved against the write date).

**Fewer repeats.** Of two hits that say the same thing (cosine 0.95 or more and the
same numbers), the lower one moves to the end of the results. Only the first twice
`limit` hits are compared.

**Different aspects.** After that, the first twice `limit` hits are reordered with
Maximal Marginal Relevance: each next hit is the one that is still ranked high and least
like what was already chosen, so five phrasings of one fact do not fill the results.
`HYATLAS_MMR_LAMBDA` (0 to 1, default 0.75; `1` turns it off) sets the balance. It runs
for all-layer and L3-only searches, not for a raw-only query; entity pages, schemas and
intentions keep their places.

**Long facts.** A fact over 300 characters (consolidation merges make many) is also
indexed by its sentences, up to 6, in a separate search-only collection. A query about
one part of it finds the whole fact at that sentence's score, instead of losing to
shorter facts. Existing facts are indexed in the background at start.

**The kind of query.** A query with an identifier (`HYATLAS_SYNC_EXTRACT`, `19528`)
leans on keyword search; a "how / why / prefer" question leans slightly on meaning.

**Entities and the graph.** A query naming one of the owner's entity pages (by name or
alias) moves hits about it up a few places, and up to 3 facts that mention something
the knowledge graph links to it may pass a floor 0.10 lower.

**The current session's intentions first.** A search that sends `session_id` ranks an
L7 intention written in that session slightly above the same intention from another
session (weight x1.08 against x0.95), because what the user is doing now outranks a
plan from another session. An intention with no session, and every other layer, is
unchanged. Without `session_id` nothing changes.

**Linked facts.** With `HYATLAS_RECONCILE=on`, a new fact can be linked to stored
facts without retiring them (`related`, `contrasts` or `same_series`, up to 8 links a
fact). Up to 2 facts that the top hits link to, and that the query missed, are added
to a search of L3 facts. They need no score floor, take at most a third of the visible
slots, and sit after the query's own best hits.

**Schemas and intentions get a slot.** Consolidation records which facts support each
schema (`evidence`). When the results include such facts, the schema behind them gets
a place in the profile channel. An open intention that ranked just below the cut gets
a place in the proactive channel.

With an owner filter (`user_id`, aliases included), memories that have no owner at
all are also returned: rows written before owners were recorded, which in an older
store is most of the knowledge graph. The graph endpoints already show them under
every owner.

In a search over all layers, L5 knowledge takes at most 40% of the result slots (2
of 5). Graph relations are short restatements of facts ("X runs on Y") and score
high, and an older graph holds many near-identical ones, so without the cap they
push out the facts and rules they summarise. A search with `"layer": "l5_knowledge"`
is not capped.

Response shape:
```json
{
  "order": ["now", "pages", "profile", "proactive", "experiences", "normal"],
  "now": {"text": "...", "updated": "2026-10-12T06:10:00Z"},
  "memories": {
    "pages": [...],
    "profile": [...],
    "proactive": [...],
    "experiences": [...],
    "normal": [...]
  }
}
```

`experiences` holds task experiences: reusable lessons extraction records when a
turn shows a task actually solved, as "Task: … Solution: … Environment: …", with a
`confidence` (high, medium, low). They are L3 facts labelled `experience`; a repeat
of the same lesson updates the stored one.

`order` is the order the server wants the channels shown in; the Hermes plugin follows it, and uses its built-in order when talking to a server that sends none. Task experiences are never offered to extraction or reconcile as facts to update or replace; only a repeat of the same lesson updates one, and the searches for those candidates leave experiences out before they fill the limit.

`now` is present when the search names an owner who has a Now page (the freshest
page among the owner's aliases). `pages` holds L8 entity pages, at most 2 in a
search over all layers.

Each hit has `memory_id`, `content`, `score`, `layer`, `gmt_created` (when it was
written, unix seconds) and the owner. Two fields appear only when they apply:

- `event_date`: when the fact happened or is due (`YYYY-MM-DD` or `YYYY-MM`).
- `history`: up to two older versions this fact replaced, newest first, each
  `{"content", "date", "how": "replaced"}`. Only contradictions are listed: a fact
  that extended or restated an older one already carries what it said.

### Working memory, entity pages and learning

Three parts of 4.7.0 change what recall is made of, not only how it is ranked.

- **Now page.** One short page per owner (at most 12 lines: active work, open
  threads, what is blocked, recent decisions), rebuilt in the background from the
  owner's open intentions, recent summaries and newest facts at most every `HYATLAS_NOW_EVERY`
  (15 minutes) after writes. The plugin puts it first in every recall, so the agent
  always knows what is going on. pro and ultra only.
- **Entity pages (L8).** One page per thing that matters, with its current state and
  a dated history. Extraction is shown the owner's 3 most related pages and can set
  attributes and add events; a changed value moves the old one into history
  (`extraction model: poolside → stepfun step-5-preview`), so two contradicting
  statements cannot both be current. A page is matched by name with version labels
  ignored ("HyAtlas v4" is "hyatlas"). Each update re-indexes the page and
  supersedes its previous version.
- **Usage learning.** After a turn the plugin sends what it recalled, the query it
  recalled with, and the reply. A recalled memory whose distinctive words (or an
  identifier such as `19528`) appear in the reply counts as used; words that were
  already in the query do not count, because a reply naturally repeats the
  question. Memories written under an alias of the caller's user ID count too. Once a memory has been recalled 3 times, its
  ranking weight moves within ±6% by how often it was used, so memories the agent
  never uses sink and the ones it relies on rise. `HYATLAS_USAGE_LEARNING=off`
  turns it off.

The slow path also groups facts by topic (see *Ultra-only tuning*): each cluster is a
fact and its nearest neighbours (similarity 0.55 and up), so two statements about the
same thing meet in one call however far apart in time they were written, and only
clusters that changed are sent again. Graph edges that restate
an edge between the same entities (one endpoint equal, the other the same name with
extra words, similarity 0.80 and up, same numbers) are not indexed again.

### LLM key hand-over

`POST /api/v1/llm/key` with `{"key": "..."}` gives the server the key for its LLM
endpoint, kept in memory only and never logged or echoed. It wins over
`HYATLAS_LLM_KEY` and `HYATLAS_LLM_KEY_FILE`; `{"key": ""}` clears it. It is for a
launcher or tool you run on the same machine, and any caller that is not a loopback
address is refused (403). The Hermes plugin uses it to hand its own key to a local server that is waiting
for one. A restarted server has
no key until it is handed over again (or `HYATLAS_LLM_KEY` is set) and reports
`llm: "awaiting_key"` meanwhile. A key with spaces or line breaks is refused (400).

`POST /api/v1/llm/test` makes one tiny call with the configured model and returns
`{"ok", "model", "base_host", "latency_ms", "error"}`. The error is short and holds no key
or URL. Loopback callers only (403 otherwise), at most one call per 10 seconds (429 with
`retry_after`). Lite makes no call, and a server waiting for its key answers
`awaiting_key`. `hermes hyatlas doctor` uses it.

### Forget (Hermes memory replace and remove)

`POST /api/v1/forget` with `{"text": "...", "user_id": "...", "agent_id": "...",
"reason": "..."}` retires what Hermes's memory tool wrote with that text. It matches
the owner's raw rows whose `write_origin` is `memory_tool` and whose content equals
the text after trimming spaces, then retires each one and every live row derived from
it, as `forgotten`. It also clears the same raw ids from entity pages (state entries and
history events; a page left empty is retired) and from graph edges (an edge with no
other source is removed), and refreshes the Now page. The response is
`{"forgotten": n, "derived": n, "pages": n, "edges": n}`. Restore brings the rows back,
but not page entries or edges. The Hermes
plugin sends it on a memory `replace` or `remove`, with the replaced entry as the
text. It is not admin-gated because the retirement is reversible through
`/api/v1/admin/restore` for the rows. The owner's alias IDs count: a row written under any ID of the
person matches. Empty text is a 400, and a method other than POST is a 405.

### Maintenance (admin)

**Backlog pass** (4.7.0): `POST /api/v1/admin/backlog` with `{"dry_run": true}` (the
default) starts a background job over every owner's facts, grouped by topic: one LLM
call per group finds facts that a newer fact contradicts and proposes entity pages.
It writes `<data>/backlog_plan.json` and changes nothing. `GET /api/v1/admin/backlog`
reports progress and, when done, a summary with sample pairs. `{"dry_run": false}`
applies the saved plan without any LLM call: each planned fact is checked to still be
live, then superseded by its newer fact (reversible), and the pages are written. The
plan is then renamed so it cannot be applied twice. Groups whose LLM call failed are
listed in the plan; after an apply, `{"dry_run": true, "only_failed": true}` retries
just those groups (refused while an unapplied plan exists).

Two `POST` endpoints for stores written before 4.5.0. Both are refused with 403
unless the server runs with `HYATLAS_ADMIN=on`. Both are dry runs unless the body
says `{"dry_run": false}`.

- `POST /api/v1/admin/compact_raw` rewrites every live L2 raw row to user and
  assistant text only. Tool output and compaction summaries are removed, and each
  message is capped at 4,000 bytes and the turn at 12,000 (UTF-8, cut on a character
  boundary). IDs, metadata and the extracted flag
  are kept. Response: `rows_checked`, `rows_changed`, `bytes_before`, `bytes_after`,
  `sample`, and when applied, `rows_rewritten`.
- `POST /api/v1/admin/dedupe_facts` works per owner, newest first. It supersedes
  each older live L3 fact at or above `threshold` (a body field; default
  `HYATLAS_DEDUPE_SCORE`) by the newer one. Superseded facts are kept and hidden,
  so this is reversible. With `"layer": "l5_knowledge"` it does the same for the L5
  search documents of graph relations (an older graph holds many near-identical
  ones); the graph itself is not changed. With `"layer": "l6_schema"` it merges
  schemas that restate each other. Response: `layer`, `owners`, `facts`,
  `duplicates`, `sample`, and when applied, `rows_superseded`.
- `POST /api/v1/admin/restore` makes superseded rows live again, undoing a merge
  or drop the model got wrong. The body names them: `{"ids": ["m…", "m…"]}`. Each
  restored row loses `invalid_at`, `superseded_by` and `drop_reason` and gets
  `restored_at`. Response: `requested`, `superseded`, `rows` (what would be or was
  restored), and when applied, `restored`.

**Warning: `compact_raw` is irreversible. The removed text is gone.** Read the dry
run's `sample` before you apply it.

Dry run (default):
```bash
curl -X POST http://127.0.0.1:19528/api/v1/admin/compact_raw -H "Content-Type: application/json" -d '{}'
```
```bash
curl -X POST http://127.0.0.1:19528/api/v1/admin/dedupe_facts -H "Content-Type: application/json" -d '{}'
```

---

## Dashboard

The web dashboard is served by the server at `/dashboard/`, on the server's own
address (for example `http://127.0.0.1:19528/dashboard/`). It is same-origin with the
API, so it follows `HYATLAS_GO_HOST` and `HYATLAS_GO_PORT`. It reads the `/api/v1`
and dashboard adapter endpoints listed above, and refreshes every 30 seconds. Its
pages are Overview, Today, Layers, Explore, L5, Observatory (the starmap canvas),
Quality and System.

- **Owner selector.** The selector lists the `(user_id, agent_id)` pairs seen in the
  most recent 1000 memories (`/api/memories?limit=1000`). An owner whose memories are
  older than those 1000 rows does not appear. The default is "All owners". The choice
  is kept in the browser's `localStorage`.
- **Global numbers.** The layer counts, `/api/graph-counts` (`l5_knowledge`,
  `relation_count`) and `graph_nodes` / `graph_edges` in `/api/v1/status` count all
  owners, whatever the selector shows. Per-owner graph counts are in `/api/v1/graph`
  (`node_count`, `edge_count`).
- **Explore.** Search posts the query, the owner scope and an optional layer to
  `/api/v1/search`. The day filter is applied in the browser. The Semantic, Keyword
  and Hybrid tabs send `reader` as `legacy`, `hybrid_tag` and `hybrid_v2`, which the
  server reads, so the three tabs return different rankings.
- **External hosts.** The page loads a stylesheet from `fonts.googleapis.com` and the
  Chart.js 4.4.0 script from `cdn.jsdelivr.net`, in the browser. No other external
  host is referenced in the page.

## Hermes Integration

HyAtlas v4 is the **backend HTTP server** (`127.0.0.1:19528`). The
`hyatlas` plugin in [`plugins/hyatlas`](plugins/hyatlas) *is* a native Hermes
memory provider — it subclasses `agent.memory_provider.MemoryProvider` and
registers through `ctx.register_memory_provider()` in `register(ctx)`, so
`memory.provider: hyatlas` works directly. The plugin is a thin HTTP client
over this server; the server does the vector store, embeddings, extraction and
graph work.

The plugin installs as a normal Hermes plugin
(`<HERMES_HOME>/plugins/hyatlas/` — `AppData\Local\hermes\plugins\` on
Windows, `~/.hermes/plugins/` elsewhere), not under a `memory/` subdirectory.

### How it works

```
┌─────────────────────┐     HTTP/JSON      ┌──────────────────────┐
│  Hermes Agent       │ ─────────────────► │  hyatlas-go (v4)     │
│  (Python)           │   /api/v1/*        │  127.0.0.1:19528     │
│                     │ ◄───────────────── │  Pure Go binary      │
│  hyatlas plugin     │   JSON responses   │  chromem-go + BGE    │
│  (plugins/hyatlas/  │                    │  in-process          │
│   client.py)        │                    └──────────────────────┘
└─────────────────────┘
```

The `hyatlas` plugin (Python, in your Hermes install) calls HyAtlas v4's HTTP API.

### Wire it up

**1. Run HyAtlas v4** (see Quick start above).

**2. Install the plugin and select the provider.** The install identifier must
include the plugin's subdirectory, so Hermes scans only `plugins/hyatlas`:

```bash
hermes plugins install tuancookiez-hub/HyAtlas-Memory/plugins/hyatlas
hermes plugins enable hyatlas
hermes memory setup        # then choose "hyatlas"
hermes hyatlas doctor      # then check that everything works
```

Then run `hermes hyatlas doctor` to check everything works. It checks the server, the
mode, the key, the model and a write-search-delete round trip, and prints a `Fix:` line
for anything that is wrong.

The bare name `hermes plugins install hyatlas` works once the plugin is in the
Hermes catalog. Equivalent spellings, all resolving to the same clone plus
`plugins/hyatlas`:

```bash
hermes plugins install "tuancookiez-hub/HyAtlas-Memory#plugins/hyatlas"
hermes plugins install "https://github.com/tuancookiez-hub/HyAtlas-Memory.git#plugins/hyatlas"
```

The GitHub forms install the repository's default branch as it is at that moment.
To install from a local clone, use the `file://` form above.

Two forms do **not** work as intended:

- `tuancookiez-hub/HyAtlas-Memory` on its own (no subdirectory) clones the
  repository *root*, which has no plugin manifest at its top level, so it does not
  install the plugin.
- A bare relative path such as `./HyAtlas-Memory/plugins/hyatlas` is not treated
  as a filesystem path — `owner/repo[/subdir]` parsing turns it into
  `https://github.com/./HyAtlas-Memory.git`. To install from a local clone, use
  a `file://` URL with an explicit `#subdir` fragment:
  `file:///C:/path/to/HyAtlas-Memory#plugins/hyatlas`.

Installing and enabling alone does **not** activate memory — `hermes memory
setup` is what writes `memory.provider: hyatlas`:

```yaml
memory:
  memory_enabled: true
  provider: hyatlas
```

On a real terminal, `hermes memory setup` asks five questions:

1. **How much should HyAtlas think?** A menu: `ultra` (recommended), `pro` or `lite`.
   Enter takes `ultra`. Your memories and embeddings stay on this machine in every mode;
   only `pro` and `ultra` send memory text to the AI endpoint in question 2.
2. **AI endpoint.** Any OpenAI-compatible API. Enter takes the Nous Portal
   (`https://inference-api.nousresearch.com/v1`). Not used in `lite`.
3. **API key for that endpoint.** Entered masked and saved in Hermes's `.env` as
   `HYATLAS_LLM_KEY`. Enter skips it, which is right for `lite`.
4. **Model.** Enter takes a free Nous Portal model (`meituan/longcat-2.5-preview:free`).
   Not used in `lite`.
5. **Auto-start the HyAtlas server with Hermes? (y/N)** Enter means no. Answer `y`
   unless you start the server yourself, for example with the launcher or a service.

That's it. Run `hermes hyatlas doctor` to check everything works. Advanced settings: `hermes hyatlas settings` or Desktop → Settings → Plugins → hyatlas.

Everything else is an advanced setting and is not asked during setup:
`hermes hyatlas settings` lists them all, and `hermes hyatlas settings set KEY VALUE`
changes one.

Without a terminal it only selects the provider. The key goes to `.env` as
`HYATLAS_LLM_KEY`; the plugin passes it to a server it starts, or hands it over
localhost to a server on this machine that is waiting for a key. The other answers go to `$HERMES_HOME/hyatlas.json`,
added to what is already there. Plugin settings also live under
`plugins.entries.hyatlas.settings` in `<HERMES_HOME>/config.yaml`, and are editable in
**Desktop → Settings → Plugins → hyatlas**. An environment variable named in the
plugin README's settings table overrides them. The defaults (`127.0.0.1:19528`,
`auto_start: false`) work with no config at all.

`auto_start` is opt-in and off by default. With `auto_start: true`, the plugin starts the server as soon as Hermes loads it (in
the background, so loading never waits), as well as when a session begins. A Hermes
gateway that starts at logon therefore brings the server up after a reboot without
anything else to set up.

**Starting HyAtlas on its own at logon (recommended).** A server started by Hermes is a
child of the Hermes process, so whatever stops Hermes (a crash, an update, an antivirus
action on the Hermes process tree) stops HyAtlas too. Starting it yourself at logon keeps
the two independent. HyAtlas never creates a scheduled task, service or startup entry on its
own; you choose one:

- **Windows:** press Win+R, open `shell:startup`, and create a shortcut whose target is
  `powershell.exe -NoProfile -WindowStyle Hidden -File "C:\path\to\hyatlas-go.ps1" start`.
- **Linux:** a systemd user unit (`~/.config/systemd/user/hyatlas.service`) with
  `ExecStart=/path/to/hyatlas-go` and your `HYATLAS_*` settings as `Environment=` lines, then
  `systemctl --user enable --now hyatlas`. `systemctl --user stop` sends SIGTERM, which
  stops it cleanly.
- **macOS:** a LaunchAgent plist in `~/Library/LaunchAgents` that runs `hyatlas-go` with
  `RunAtLoad`, loaded with `launchctl load`.

Leave `auto_start` off when you do this; the plugin then only connects to the running server.

If `server_host` is a DNS name, the server refuses it with 403 unless the server's
`HYATLAS_ALLOWED_HOSTS` lists that name. See *Who may talk to it* above.

The `hermes hyatlas` CLI appears only while `memory.provider` is `hyatlas`.

> There is no `memory.providers.hyatlas` block — the plugin does not read one.

**3. Restart Hermes.**

### Building a native `MemoryProvider` plugin

This is what [`plugins/hyatlas`](plugins/hyatlas) already is, so there is no
wrapper left to write — see *Hermes Integration* above. If you want to build
your own, that plugin is the reference: subclass
`agent.memory_provider.MemoryProvider`, implement the HTTP calls it makes (status,
add, search, list) against the API above, and call `ctx.register_memory_provider(provider)`
from `register(ctx)`.

---

## Migration from v3.5

HyAtlas v4 is a **binary replacement** for the Python v3.5 floor. The memory data formats are incompatible (zvec → Chromem, Kuzu → JSON graph). The HTTP routes are not identical: v4 adds endpoints (`/api/v1/digest`, `/api/v1/graph-as-of`, `/api/v1/learning/graph`) and changes some defaults, such as owner scoping on graph reads. The API table above is the reference.

**If you need to keep v3.5 running while testing v4**, use different ports. v3.5 listened on `19527`; v4 listens on `localhost:19528` by default (`HYATLAS_GO_PORT` changes it). v3.5 is no longer maintained, and there is no tool that converts its data, so memories stored by v3.5 must be written again through v4's `/api/v1/add` if you want them.

---

## Known gaps (honest)

- The slow path runs on a timer, not at startup: a fresh ultra server shows 6/8 layers until the first pass (8/8 after a pass that finds relations and patterns) (up to `HYATLAS_CONSOLIDATE_EVERY` later). `POST /api/v1/digest` runs one on demand.
- Without an extraction key the server reports `llm: "awaiting_key"`; nothing is lost, since the catch-up pass extracts the stored turns once a key is set.
- How well extraction follows the rules (explicit subjects, which items are intentions, entity names) depends on the model. On free models, check a few days of real extractions after changing models.
- `HYATLAS_RECONCILE` has been tested with a mock model only; it is meant for a local model and is off by default.
- `/api/quality-metrics` returns `{available: false}` (v3.5-only feature; the dashboard adapter's quality endpoint, not a `/api/v1/` route)
- Upscaling and codemode are not implemented (those were v3.5 features)
- The coding layer is not in v4; the `/api/coding-*` endpoints return empty results

---

## License

Apache 2.0 — see [LICENSE](LICENSE)

---

## Repository

```
https://github.com/tuancookiez-hub/HyAtlas-Memory
```

## Support

<a href="https://ko-fi.com/tuandev"><img src="https://raw.githubusercontent.com/tuancookiez-hub/.github/main/assets/kofi.png" width="640" alt="Buy me a coffee: scan the code or click to open ko-fi.com/tuandev"></a>
