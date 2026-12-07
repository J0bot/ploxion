# Ploxion v0 Specification (draft, 2026-12-07)

A ploxion is an isolated service of a xerboxion: its core and the bions it composes. This document is for engineers who write ploxions or
hosts. It specifies the contract between a ploxion and its host, the **PLC** (PL0XI0N Link Contract), as it is implemented today in the
core (not yet public), and marks with **(proposed)** everything that is not decided or not implemented yet. Rule of evolution: backward
compatible, always.

Versions: this document is revision **v0** of the ploxion specification. It describes **PLC ABI 1.1** (major 1, minor 1). The two numbers
are independent: a document revision clarifies, an ABI version changes what a module or a host sees.

## 0. Status words

| status | meaning |
|---|---|
| **implemented** | exists and runs in the core today; new work must follow it |
| **decided** | settled by the project; not yet ratified, but new work must follow it |
| **(proposed)** | an idea written down to be discussed; not a rule yet |
| **frozen** | ratified (v1.0 and up); only additive, backward compatible changes are allowed, forever |

The PLC v1 ABI (§ 5) is **treated as frozen within v1** by the reference host and its SDK: names and shapes do not change inside major 1,
and minor versions are additive only. Its formal ratification is (proposed). Nothing else in this document is frozen.

---

## 1. Definition

A **ploxion** is defined by **its bion, not by its interface**: what it keeps, what it listens to, what it says, and the bions it is made
of. Concretely, a ploxion is up to three things that share one id:

| part | what | required |
|---|---|---|
| **module** | a WebAssembly module that follows the PLC ABI (§ 5): the running logic, on the bus | no (a ploxion may be pages and a core only) |
| **core** | `core.json` (§ 4): its state, its ports on the bus, its store collections | no, but every new ploxion should have one (decided) |
| **pages** | web pages (§ 6.1): one view of the ploxion among others | no |

A ploxion with only pages is the weakest form; a ploxion with a module and a core is the full form. The data of a ploxion lives in the
host's store (§ 8), never in its pages, so that every interface (a xer, a page, a cube with a screen, a command line) shows the same data.

### 1.1 Place in the grammar (decided)

```
bion        one function, a pure block                         J0bot/bion
 └ cubion   a wiring of bions: one object                     J0bot/cubion
   └ ploxion  an isolated service: its core and its bions     this document
     └ xer      an interface that composes ploxions
       └ xerboxion  the whole
```

- A ploxion **composes bions**; it does not copy them. Shared code goes into a bion and every ploxion imports it
  ([J0bot/bion](https://github.com/J0bot/bion)).
- **Mitosis:** a ploxion that does two jobs is split into two ploxions, each with its own id and core. **Craft:** two ploxions that do the
  same job are merged into one; the other id stays as an alias (procedure: proposed, § 12).
- **Plugion** (plug + ion): a ploxion in the form the host hot-plugs. Today that form is a PLC module (§ 5). Porting a ploxion to Rust
  means porting all of its bions to Rust and packaging the result as a plugion.

### 1.2 The five obligations (from the paper, § 3.8)

A ploxion:

1. **MUST run standalone**, with no other ploxion loaded. `requires` is never blocking: a topic nobody emits simply never arrives.
2. **MUST support a clean shutdown**: nothing of it survives an unload (§ 5.4).
3. **MUST expose its health and its manifest** (`plc_health`, `plc_manifest`).
4. **MUST NEVER send data without consent**: it emits only on the topics it declares in `provides`, and reaches outside the host only
   through a capability it declares (§ 5.3).
5. **MUST NEVER listen when it is off**: an unloaded ploxion receives nothing.

On the reference host, obligations 2 and 5 are enforced structurally (§ 5.4); obligation 4 is enforced for capabilities, and enforcing
`provides` on every emit is (proposed).

---

## 2. Identity and the package

### 2.1 The id (implemented)

- One id per ploxion, shared by its module, its core and its pages: a bare token, no `/`, no `\`, no `..`.
- The host also derives a deterministic UUID from the id and accepts it wherever the id is accepted in a page path (§ 6.1). The
  derivation is not part of v0; (proposed) it becomes part of the contract.
- (proposed) ids match `[a-z0-9][a-z0-9-]{0,63}`, and a published id never changes meaning.

### 2.2 The package

**Implemented (the reference host's layout):**

```
<pages directory>/
└── web-<id>/
    ├── index.html       the main page
    ├── core.json        the core (§ 4)
    └── ...              any other file the pages use (scripts, styles, images, data)

<modules directory>/
└── <id>.wasm            the module, staged for POST /load {"id":"<id>"}
```

A module can also be sent inline to `POST /load` as base64 (§ 7.1); the host then keeps it so that it survives a restart.

**(proposed):** one signed archive per ploxion version, carrying the module, the core and the pages, installed in its own directory (one
version per directory), with `xb plug <package>` and `xb unplug <id>` on the command line; a host loads only packages whose signature it
trusts.

---

## 3. The PLC manifest

The manifest is what the module says about itself. The host reads it once, right after instantiation, through `plc_manifest` (§ 5.1). It is
JSON.

| field | type | required | default | meaning |
|---|---|---|---|---|
| `id` | string | yes | | the ploxion id (§ 2.1) |
| `version` | string | yes | | semantic version of the ploxion |
| `provides` | string[] | no | `[]` | topics this ploxion may emit |
| `requires` | string[] | no | `[]` | topics it wants delivered; the host subscribes it to each |
| `children_types` | string[] | no | `[]` | ploxion kinds allowed below it in the tree |
| `parent_types` | string[] | no | `[]` | ploxion kinds allowed above it |
| `capabilities` | string[] | no | `[]` | scoped host powers it consents to use (ABI 1.1, § 5.3) |

- **implemented:** a manifest with only `id` and `version` is valid. Unknown fields are ignored. A manifest that declares an **unknown
  capability is rejected** at load (fail closed: the host never grants a power that does not exist). A second module with an id already
  loaded is rejected.
- **implemented:** `children_types` and `parent_types` are carried and shown, not yet used by the bus.
- **(proposed):** the host refuses an emit on a topic missing from `provides`.
- **(proposed):** a `bions` field listing the bions the ploxion composes, by name ([J0bot/bion](https://github.com/J0bot/bion)), so the
  registry can show which ploxions share which blocks without reading their source.

### 3.1 Topics

A topic is a UTF-8 string, dot-separated by convention: `<ploxion-id>.<thing>[.<verb>]` (`counter.add`, `counter.total`). Topics that
start with `store.` are emitted by the host itself (§ 8.3). (proposed) Reserve `host.`, `store.` and `tsoin.` for the host.

---

## 4. The core: `core.json`

The core is the definition of a ploxion: the part that stays when its pages change. It is a JSON file served with the pages
(`GET /px/<id>/core.json`). **Implemented as a convention:** the host serves it and the registry reads it; the host does not check it at
load. A schema and a check are (proposed).

| field | type | meaning |
|---|---|---|
| `id` | string | the ploxion id |
| `kind` | string | `"core"` |
| `title` | string | a human title |
| `doc` | string | what this ploxion is, where its truth lives, which interfaces show it |
| `state` | object | the shape of its state (§ 4.1) |
| `ports` | object | `in` and `out`: lists of `{ "topic", "payload"?, "doc" }` on the bus |
| `store` | object | `{ "base": "/store/<ns>", "collections": [...], "write_header": "<header name>" }` (§ 8) |
| `tsoin` | object | `{ "stream": "<prefix>" }`: the topic prefix whose events form this ploxion's history |
| `presets` | object | optional named states |

Readers ignore unknown fields.

### 4.1 The state shape

`state` maps a name to a type, or to a collection:

- scalar types: `string`, `text`, `int`, `float`, `bool`, `json`, `ts` (a timestamp), `enum:a|b|c`, `ref:<collection>`; a trailing `?`
  marks an optional value (`string?`);
- a nested object groups fields;
- a **collection** is `{ "key": "id", "fields": { "<name>": "<type>", ... } }`, or `{ "collections": { "<name>": { ... } } }` for
  several.

These are the same type names a bion uses for its ports ([J0bot/bion `spec/BION-v0.md` § 4.2](https://github.com/J0bot/bion/blob/main/spec/BION-v0.md)).

---

## 5. The WebAssembly ABI (PLC v1)

A ploxion module targets `wasm32-unknown-unknown` (core WebAssembly, no WASI). All `(ptr, len)` pairs are `i32` offsets and lengths into
**the module's own linear memory**. Strings are UTF-8.

### 5.1 Exports (the module provides)

| export | signature | when | required |
|---|---|---|---|
| `memory` | the linear memory | always | yes |
| `alloc` | `(len: i32) -> i32` | before the host copies bytes in: returns a pointer to `len` writable bytes, `0` on failure | yes |
| `plc_manifest` | `() -> i64` | once, after instantiation | yes |
| `plc_init` | `()` | once, after the manifest is accepted | yes |
| `plc_health` | `() -> i32` | periodically; `0` = ok, anything else = degraded | yes |
| `plc_on_event` | `(topic_ptr: i32, topic_len: i32, payload_ptr: i32, payload_len: i32)` | for each event on a topic in `requires` | if `requires` is not empty |
| `plc_goodbye` | `()` | once, before unload | yes |

**Packing** (`plc_manifest`, and every `i64` that carries bytes): `ret = (ptr << 32) | len`, so `ptr = (ret >> 32) as u32`,
`len = (ret & 0xffff_ffff) as u32`.

**Memory:** the host owns nothing inside the module. To pass bytes in, it calls `alloc`, copies the bytes there, then makes the call. The
module may leak those buffers: the whole memory is dropped at unload.

### 5.2 Imports (the host provides, module `"xerboxion"`)

| import | signature | what |
|---|---|---|
| `plc_emit` | `(topic_ptr: i32, topic_len: i32, payload_ptr: i32, payload_len: i32)` | send an event on the bus (§ 7.2) |
| `plc_log` | `(ptr: i32, len: i32)` | write one UTF-8 line to the host journal |

### 5.3 Capabilities (ABI 1.1)

A capability is consent to a scoped host power, declared in the manifest; the host links the matching import **only** for a module that
declares it (least authority).

| capability | import | signature | what |
|---|---|---|---|
| `net.fetch` | `plc_fetch` | `(method_ptr, method_len, url_ptr, url_len, body_ptr, body_len: i32) -> i64` | an HTTP request performed by the host, with a timeout and a size limit; returns packed `(ptr, len)` of `{"status": <u16>, "body": "<string>", "error"?: "<string>"}` written into the module's memory through its `alloc`; `status` is `0` when no response came back; `0` as the packed value means no result |

A module that imports `plc_fetch` without declaring `net.fetch` is rejected at instantiation. (proposed) Further capabilities (store
access from a module, a clock, a device) follow the same pattern: a manifest token, a gated import, rejected if unknown.

### 5.4 Lifecycle

```
staged ─ load ─▶ instantiated ─ plc_manifest ─▶ checked ─ plc_init ─▶ running ─ plc_goodbye ─▶ dropped
                      │                            │                    │  ▲
                      └── missing export ──────────┴── bad manifest ──▶ rejected (nothing kept)
                                                                        └──┘ plc_on_event, plc_health
```

1. **load:** the host compiles the module and checks the required exports.
2. **manifest:** the host reads and parses the manifest; unknown capability, duplicate id or malformed JSON: rejected.
3. **init:** `plc_init` is called once; the module may emit right away (on its `provides`).
4. **running:** the host subscribes the module to its `requires`, delivers events through `plc_on_event`, sweeps `plc_health`. The
   reference host runs modules with execution interruption enabled, so a module stuck in a loop can be stopped without stopping the host.
5. **goodbye:** `plc_goodbye` is called; then the host **drops the module's whole instance and memory** and removes its subscriptions.
   Nothing of it keeps running or listening: this is how obligations 2 and 5 are enforced.

---

## 6. The host interface

The host is reached over HTTP. Paths are relative to the host's base URL; this specification never assumes an address. All bodies are
JSON unless stated.

### 6.1 Pages and cores

| request | answer |
|---|---|
| `GET /px` | `{"ploxions": ["<id>", ...], "index": [{"slug": "<id>", "uuid": "<uuid>"}, ...]}`: every ploxion that has pages |
| `GET /px/<id>/<path>` | the file `<path>` from the ploxion's pages; `404` if missing, `400` on a path that leaves the directory |
| `GET /px/<id>/index.html` | the main page; **always request it by name**: `/px/<id>/` is not guaranteed |
| `GET /px/<id>/core.json` | the core (§ 4) |

`<id>` may also be the ploxion's UUID. The reference host serves the same files under `/cb/<id>/` and `/xer/<id>/` (aliases for cubion and
xer interfaces; informative, not part of v0).

A page talks to the host **on the same origin**, only through § 7 and § 8. A page never holds the truth: it reads the store, listens to
the bus, and sends events.

### 6.2 Host health (informative)

`GET /healthz` returns the host's own health. Other routes exist on the reference host (a snapshot of loaded ploxions, an ecosystem view);
they are informative and not part of v0.

---

## 7. Plugging and the bus

### 7.1 Load and unload

| request | body | answer |
|---|---|---|
| `POST /load` | `{"id": "<id>"}`: load the staged `<id>.wasm` | `200` + the accepted manifest |
| `POST /load` | `{"wasm": "<base64>", "id"?: "<fallback id>"}`: load an uploaded module | `200` + the accepted manifest |
| `POST /unload` | `{"id": "<id>"}` | `200` when unloaded |

Errors are clean, never a crash of the host: `400` malformed body, `404` no staged module or no such loaded ploxion, `413` body over
8 MiB, `422` invalid module, missing export, rejected manifest, or id already loaded.

### 7.2 Emit

| request | body | answer |
|---|---|---|
| `POST /emit` | `{"topic": "<topic>", "payload": "<string>"}` | `202` emitted; `400` empty topic or bad body; `413` over 64 KiB |

From a module, `plc_emit` does the same. The bus **routes** an event to every ploxion that `requires` its topic and **traces** it; it never
reads, changes or filters the payload. The payload is opaque bytes (by convention, JSON text).

### 7.3 Events

`GET /events` is a server-sent events stream of the live bus (the same journal the host traces). `GET /events?topic=<prefix>` keeps only
hops whose topic starts with `<prefix>`.

Each message:

```
id: <seq>
event: <kind>
data: {"seq":<n>,"kind":"<kind>","from":"<id>","topic":"<topic>","payload":"<string>","note":"<string>"}
```

| `kind` | meaning |
|---|---|
| `emit` | something was emitted on `topic` by `from` |
| `route` | the bus delivered it to a subscriber (`note` names it) |
| `log` | a `plc_log` line (`topic` empty) |
| `life` | a lifecycle step of `from` (`note`: load, init, goodbye, unload, ...) |
| `fetch` | a brokered `plc_fetch` (`note`: the HTTP status) |
| `lagged` | the reader was too slow; `{"kind":"lagged","dropped":<n>}`; the stream goes on |

Readers ignore kinds they do not know.

### 7.4 Access

The control routes (`/load`, `/unload`, `/emit`) may require a bearer credential (`Authorization: Bearer ...`) when the host is configured
with one; a page on the host's own origin gets it from the device it runs on. This specification never carries a credential.

---

## 8. The store

The store keeps the data of ploxions as JSON documents, grouped by **namespace** (usually the ploxion id) and **collection**.

### 8.1 Routes

| request | answer |
|---|---|
| `GET /store/<ns>/<coll>` | `[ {doc}, ... ]` |
| `GET /store/<ns>/<coll>/<docid>` | `{doc}`, or `404` |
| `POST /store/<ns>/<coll>` | create: `{doc}` (a JSON object); the host sets `id` if missing; `201` + the stored doc |
| `PUT /store/<ns>/<coll>/<docid>` | create or replace the document with that `id`; `200` + the stored doc |
| `DELETE /store/<ns>/<coll>/<docid>` | `{"removed": true\|false}` |

- `<ns>` and `<coll>`: 1 to 64 characters of `[A-Za-z0-9_-]`; anything else is `400`. A document is a JSON object with a string `id`.
  A body is at most 512 KiB.
- **Writes** need the store write credential, sent in a header (`X-Xer-Token` on the reference host, named in the core's
  `store.write_header`); without it: `401`.
- **Reads** are public by default. A namespace may declare **private collections**, and for each one a list of **public fields**: a reader
  without the owner's credential then gets `401`, or a projection that contains only the listed fields (a new document built from the
  whitelist, never the full one with parts removed).

### 8.2 Privacy (decided direction)

Data is private by default in the xerboxion ([J0bot/boxion](https://github.com/J0bot/boxion), sharing levels). The v0 store keeps
"public unless declared private" for backward compatibility; (proposed) new namespaces start private, and the five sharing levels (bion,
zion, xerion, xerboxion, xeroction) become the store's access model.

### 8.3 Store events

Every successful write emits `store.<ns>.<coll>.changed` on the bus, with the document's `id` as payload. A page or a module that
`requires` that topic stays in sync without polling.

(proposed) A module reads and writes the store through a capability (`store.read`, `store.write`) instead of only through the bus.

---

## 9. Hot plug

**Implemented:**

- **Pages** are read from disk on every request: a `web-<id>/` directory dropped in place is served at once; changing a file changes the
  next answer. No restart.
- **Modules** are loaded and unloaded while the host runs (§ 7.1). Other ploxions keep running.
- **The set survives a restart:** a module loaded at runtime is loaded again after a restart; a module unloaded stays unloaded.
- **Unplugging is silent:** after `POST /unload`, the module receives nothing and emits nothing (§ 5.4); its topics cease to be routed.

**(proposed):** a host watches the modules directory and loads a new `<id>.wasm` by itself; replacing a module with a newer version is
one operation (load the new one, move the subscriptions, goodbye to the old one) with no event lost in between.

---

## 10. Profiles and the road to Rust

The host is meant to become a hypervisor and a host of plugins written in any language, all in Rust. The research behind it follows a
funnel for every ploxion: does it exist already? is there a Rust crate? does it run in WebAssembly? does it run on a microcontroller?

| profile | what | runs on | status |
|---|---|---|---|
| **core** | a PLC v1 module (§ 5): plain WebAssembly, a small memory ABI | the host (`wasmtime`); a browser; (proposed) a microcontroller through an interpreter such as `wasmi` | implemented on the host; the browser and microcontroller paths are (proposed), not measured yet |
| **full** | a WASI component, interface `xerboxion:ploxion` in WIT (PLC v2): Rust, C, Go, Python, JavaScript compile to it | CPUs only | (proposed) |
| **legacy** | an older program wrapped: a PHP script through a WebAssembly PHP runtime, or a binary in a micro virtual machine | CPUs, with virtualisation for the VM | (proposed) |

The core profile stays the base, because it is the only one that can go down to a microcontroller: "the same plugin everywhere" depends on
it. A PLC v1 module must keep loading on every later host (§ 13).

**Porting a ploxion to Rust** (decided): port each of its bions to Rust ([J0bot/bion](https://github.com/J0bot/bion)), keep their other
language versions usable, then build the module in the core profile: the ploxion becomes a plugion.

---

## 11. A complete example

A ploxion `counter`: a module that adds up the steps it receives and announces the total, a core, a page, and one store document.

### 11.1 The module (`src/lib.rs`)

Written against the raw ABI, with no SDK, so that it depends on nothing but this document. It builds with
`cargo build --release --target wasm32-unknown-unknown` and exports exactly `memory`, `alloc`, `plc_manifest`, `plc_init`, `plc_health`,
`plc_on_event`, `plc_goodbye`, and imports `xerboxion.plc_emit`, `xerboxion.plc_log`.

`parse_step` is the bion this ploxion composes: pure, testable on its own, and the only part that would move to a shared bion crate.

```rust
//! `counter`: a complete ploxion written against the raw PLC v1 ABI, with no SDK.
//! It counts the `counter.add` events it receives and emits `counter.total`.

use std::alloc::{alloc as rust_alloc, Layout};
use std::sync::atomic::{AtomicBool, AtomicI64, Ordering};

// --- Host imports: module "xerboxion" -----------------------------------------
#[link(wasm_import_module = "xerboxion")]
extern "C" {
    fn plc_emit(topic_ptr: i32, topic_len: i32, payload_ptr: i32, payload_len: i32);
    fn plc_log(ptr: i32, len: i32);
}

fn emit(topic: &str, payload: &str) {
    unsafe { plc_emit(topic.as_ptr() as i32, topic.len() as i32, payload.as_ptr() as i32, payload.len() as i32) }
}
fn log(line: &str) {
    unsafe { plc_log(line.as_ptr() as i32, line.len() as i32) }
}

// --- The bion this ploxion composes (pure, testable on its own) ---------------
/// Parse a payload like `{"n":3}` (or a bare `3`) into an integer; anything else counts as 1.
pub fn parse_step(payload: &str) -> i64 {
    let digits = payload
        .split(|c: char| !(c.is_ascii_digit() || c == '-'))
        .find(|s| !s.is_empty() && *s != "-");
    digits.and_then(|d| d.parse().ok()).unwrap_or(1)
}

// --- State --------------------------------------------------------------------
static TOTAL: AtomicI64 = AtomicI64::new(0);
static READY: AtomicBool = AtomicBool::new(false);

const MANIFEST: &str = r#"{"id":"counter","version":"1.0.0","provides":["counter.total"],"requires":["counter.add"],"children_types":[],"parent_types":[],"capabilities":[]}"#;

// --- Exports: the PLC v1 surface ----------------------------------------------
#[no_mangle]
pub extern "C" fn alloc(len: i32) -> i32 {
    if len <= 0 {
        return 0;
    }
    let layout = Layout::from_size_align(len as usize, 1).unwrap();
    unsafe { rust_alloc(layout) as i32 }
}

#[no_mangle]
pub extern "C" fn plc_manifest() -> i64 {
    (((MANIFEST.as_ptr() as u64) << 32) | MANIFEST.len() as u64) as i64
}

#[no_mangle]
pub extern "C" fn plc_init() {
    READY.store(true, Ordering::Relaxed);
    log("counter: init");
    emit("counter.total", "{\"total\":0}");
}

#[no_mangle]
pub extern "C" fn plc_health() -> i32 {
    if READY.load(Ordering::Relaxed) { 0 } else { 1 }
}

#[no_mangle]
pub extern "C" fn plc_on_event(tp: i32, tl: i32, pp: i32, pl: i32) {
    let read = |p: i32, l: i32| -> &'static str {
        if p == 0 || l <= 0 {
            return "";
        }
        let b = unsafe { std::slice::from_raw_parts(p as *const u8, l as usize) };
        std::str::from_utf8(b).unwrap_or("")
    };
    if read(tp, tl) != "counter.add" {
        return;
    }
    let step = parse_step(read(pp, pl));
    let total = TOTAL.fetch_add(step, Ordering::Relaxed) + step;
    emit("counter.total", &format!("{{\"total\":{total}}}"));
}

#[no_mangle]
pub extern "C" fn plc_goodbye() {
    log("counter: goodbye");
}
```

`Cargo.toml`:

```toml
[package]
name = "ploxion-counter"
version = "1.0.0"
edition = "2021"
license = "MIT"

[lib]
crate-type = ["cdylib"]

[profile.release]
opt-level = "s"
lto = true
strip = true
panic = "abort"
```

### 11.2 The core (`web-counter/core.json`)

```json
{
  "id": "counter",
  "kind": "core",
  "title": "Counter",
  "doc": "Adds up steps. The running total lives in the module and is announced on counter.total; the last total is kept in the store under /store/counter/state/main so any interface can show it after a restart.",
  "state": {
    "collections": {
      "state": { "key": "id", "fields": { "total": "int", "at": "ts" } }
    }
  },
  "ports": {
    "in":  [ { "topic": "counter.add",   "payload": { "n": "int" },     "doc": "add n (1 if absent)" } ],
    "out": [ { "topic": "counter.total", "payload": { "total": "int" }, "doc": "the total after each step, and 0 at init" } ]
  },
  "store": { "base": "/store/counter", "collections": ["state"], "write_header": "X-Xer-Token" },
  "tsoin": { "stream": "counter." }
}
```

### 11.3 The page (`web-counter/index.html`)

One view among others. It holds no truth: it sends `counter.add`, listens to `counter.total`, and keeps the last total in the store.

```html
<!doctype html>
<meta charset="utf-8">
<title>Counter</title>
<output id="total">?</output>
<button id="add">+1</button>
<script type="module">
  const out = document.getElementById('total');
  const credential = localStorage.getItem('store.credential'); /* set on this device, never in the page */

  const last = await fetch('/store/counter/state/main').then(r => r.ok ? r.json() : null);
  if (last) out.textContent = last.total;

  document.getElementById('add').onclick = () =>
    fetch('/emit', { method: 'POST', headers: { 'Content-Type': 'application/json' },
                     body: JSON.stringify({ topic: 'counter.add', payload: JSON.stringify({ n: 1 }) }) });

  const bus = new EventSource('/events?topic=counter.total');
  bus.addEventListener('emit', (e) => {
    const { total } = JSON.parse(JSON.parse(e.data).payload);
    out.textContent = total;
    if (credential) fetch('/store/counter/state/main', { method: 'PUT',
      headers: { 'Content-Type': 'application/json', 'X-Xer-Token': credential },
      body: JSON.stringify({ total, at: new Date().toISOString() }) });
  });
</script>
```

### 11.4 Plug it in

```
1. build             cargo build --release --target wasm32-unknown-unknown
2. stage             copy ploxion_counter.wasm to <modules directory>/counter.wasm
                     copy web-counter/ to <pages directory>/web-counter/
3. load              POST /load    {"id":"counter"}
                     ← 200 {"id":"counter","version":"1.0.0","provides":["counter.total"],"requires":["counter.add"],
                            "children_types":[],"parent_types":[],"capabilities":[]}
4. watch             GET  /events?topic=counter.
                     ← event: emit   data: {"seq":…,"kind":"emit","from":"counter","topic":"counter.total","payload":"{\"total\":0}","note":""}
5. use               POST /emit    {"topic":"counter.add","payload":"{\"n\":3}"}            ← 202
                     ← event: emit   data: {…,"topic":"counter.add",…}
                     ← event: emit   data: {…,"from":"counter","topic":"counter.total","payload":"{\"total\":3}",…}
6. open              GET  /px/counter/index.html
7. unplug            POST /unload  {"id":"counter"}                                         ← 200
                     a later counter.add reaches nothing; the page still shows the last total from the store
```

(Between steps 5 and 6 the stream also carries `route` hops: the host delivering `counter.add` to `counter`.)

---

## 12. What must never break, what can evolve

Nothing is ratified yet. The PLC v1 surface is already kept stable by the reference host and SDK.

- **Must never break** (PLC v1, and candidates for ratification):
  - the import module name `"xerboxion"`, and the names and signatures of `plc_emit`, `plc_log`, `plc_fetch`;
  - the export names and signatures `alloc`, `plc_manifest`, `plc_init`, `plc_health`, `plc_on_event`, `plc_goodbye`;
  - the `(ptr << 32) | len` packing; `plc_health` returning `0` for ok;
  - the manifest fields and their meaning; a manifest with only `id` and `version` stays valid;
  - capabilities are opt-in: a power is linked only if declared; an unknown capability is refused;
  - unload drops everything: no ploxion survives its goodbye;
  - the bus routes and traces, and never changes a payload;
  - store writes emit `store.<ns>.<coll>.changed` with the document id.
- **Can evolve:**
  - new capabilities and their gated imports (an ABI minor version);
  - new optional manifest fields, new `core.json` fields, new event kinds on `/events`;
  - new host routes; the package format (§ 2.2); the store's access model (§ 8.2);
  - new profiles (§ 10), as long as the core profile keeps loading.
- **Procedures (proposed):** mitosis keeps the old id as a ploxion that composes the two new ones until its users move; craft keeps the
  absorbed id as an alias that the host resolves to the merged ploxion.

## 13. Backward compatibility rules

1. **Every v1 module plugs into every v1 host.** A module built for ABI 1.0 loads on a 1.N host; a 1.N module that uses no 1.N feature
   loads on a 1.0 host.
2. **Minor versions are additive only:** a new optional field, a new capability, a new import that is linked only when declared.
3. **Ignore what you do not know:** unknown manifest fields, unknown `core.json` fields, unknown event kinds, unknown topics.
4. **Fail closed on powers:** an unknown capability is refused; a missing capability means the import is not there.
5. **A major version (PLC v2) never replaces v1:** a host that speaks v2 keeps loading v1 modules (proposed: through an adapter that wraps
   a v1 module as a v2 component).
6. **Never break a stored document:** a host may add fields to what it stores, never remove or rename the ones a ploxion wrote.

## 14. Open questions

1. **Enforcing `provides`:** refuse an undeclared emit, or only trace it?
2. **Store from a module:** a capability (`store.read`, `store.write`), or always through the bus?
3. **Signed packages:** which key signs, and how a host learns to trust it (the owner's key, a zone's key)?
4. **The UUID of a ploxion:** freeze its derivation, or keep it an implementation detail?
5. **A microcontroller host:** the memory floor of a core-profile module under an interpreter, measured on an ESP32-C3.
