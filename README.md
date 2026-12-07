# Ploxion

> **A ploxion is not defined by its interface, but by its bion.**

A **ploxion** is an isolated service of a xerboxion: its core (what it keeps, what it listens to, what it says) and the bions it composes.
It plugs into a host while the host runs, talks to other ploxions only through the host's bus, keeps its data in the host's store, and
leaves nothing behind when it is unplugged. Its web pages are only one view of it: any interface (a xer, a cube with a screen, a command
line) can show the same ploxion, with the same data.

MIT License. Open standard, open implementation.

---

## The grammar: size makes the type

| level | what it is | repository |
|---|---|---|
| **bion** | one function, a pure block | [J0bot/bion](https://github.com/J0bot/bion) |
| **cubion** | a wiring of bions: one object (in hardware, one cube of N × 16 mm) | [J0bot/cubion](https://github.com/J0bot/cubion) |
| **ploxion** | an isolated service: its core and the bions it composes | this repository |
| **xer** | an interface that composes ploxions | no public repository yet |
| **xerboxion** | the whole | [J0bot/xerboxion](https://github.com/J0bot/xerboxion) (the paper) |

Around the grammar: [J0bot/xion](https://github.com/J0bot/xion) carries the communication between devices, and
[J0bot/boxion](https://github.com/J0bot/boxion) keeps a full replica and serves the ploxions through the local core.

Everything is divisible (mitosis: a ploxion that does two jobs becomes two) and fusable (craft: two ploxions that do the same job become
one). Porting a ploxion to Rust means porting all of its bions, then packaging it as a **plugion** (plug + ion): the form the core
hot-plugs, today a WebAssembly module that follows the PLC.

---

## The PLC: the software CFC

The paper ([J0bot/xerboxion](https://github.com/J0bot/xerboxion), § 3.8) defines the **PL0XI0N Link Contract (PLC)**: to software what the
Cubion Face Connector is to hardware. A minimal interface contract, frozen once ratified, that says nothing about the language, the
framework, the database or the interface inside.

| | CFC (cubion) | PLC (ploxion) |
|---|---|---|
| contract | dimensions, pins, voltage, protocol | manifest, lifecycle, bus |
| discovery | `HELLO` opened by π | the manifest, read at load |
| silence | no contact, no current | unloaded = no memory, no listener, nothing left |
| free inside | the PCB, the parts | the language, the framework, the storage |
| compatibility | v(N+1) works with v(N) | v(N+1) works with v(N) |

The PLC v1 is implemented in the core (not yet public): a WebAssembly module exports six functions and imports two (three with a consented
capability). See [`spec/PLOXION-v0.md`](spec/PLOXION-v0.md).

---

## A minimal ploxion

A ploxion module, in Rust, compiled to `wasm32-unknown-unknown`. Its manifest says what it may emit and what it wants to receive:

```rust
// A sketch: `alloc` is elided. The full module, which compiles, is in spec/PLOXION-v0.md § 11.
#[link(wasm_import_module = "xerboxion")]
extern "C" {
    fn plc_emit(topic_ptr: i32, topic_len: i32, payload_ptr: i32, payload_len: i32);
    fn plc_log(ptr: i32, len: i32);
}

const MANIFEST: &str = r#"{"id":"hello","version":"1.0.0","provides":["hello"],"requires":[]}"#;

#[no_mangle] pub extern "C" fn alloc(len: i32) -> i32 { /* reserve len bytes, return a pointer */ }
#[no_mangle] pub extern "C" fn plc_manifest() -> i64 { ((MANIFEST.as_ptr() as i64) << 32) | MANIFEST.len() as i64 }
#[no_mangle] pub extern "C" fn plc_init() { let t = "hello"; unsafe { plc_emit(t.as_ptr() as i32, 5, t.as_ptr() as i32, 5) } }
#[no_mangle] pub extern "C" fn plc_health() -> i32 { 0 }
#[no_mangle] pub extern "C" fn plc_goodbye() {}
```

Hot-plug it into a running host, without a restart, then watch the bus:

```
POST /load      {"id":"hello"}          the host reads the staged hello.wasm, checks it, calls plc_init
GET  /events                            server-sent events: the "hello" emitted at init, every hop after it
POST /unload    {"id":"hello"}          plc_goodbye, then the host drops everything the module had
```

A complete ploxion (module, core, page, store) is in [`spec/PLOXION-v0.md` § 11](spec/PLOXION-v0.md#11-a-complete-example).

---

## Status

| part | status | where |
|---|---|---|
| PLC v1.1: the WebAssembly ABI (6 exports, 2 imports, 1 gated import) | implemented; treated as frozen within v1 by the core and its SDK; ratification (proposed) | [§ 5](spec/PLOXION-v0.md#5-the-webassembly-abi-plc-v1) |
| The PLC manifest (`id`, `version`, `provides`, `requires`, `children_types`, `parent_types`, `capabilities`) | implemented | [§ 3](spec/PLOXION-v0.md#3-the-plc-manifest) |
| `core.json`: the core of a ploxion (state, ports, store, tsoin stream) | implemented as a convention; no schema check at load | [§ 4](spec/PLOXION-v0.md#4-the-core-corejson) |
| The host interface: pages, load and unload, the bus, the store | implemented | [§ 6 to § 9](spec/PLOXION-v0.md#6-the-host-interface) |
| Hot plug: pages on disk served at once, modules loaded and unloaded live, the set kept across restarts | implemented | [§ 9](spec/PLOXION-v0.md#9-hot-plug) |
| Signed packages, one version per directory, `xb plug` / `xb unplug` | (proposed) | [§ 2.2](spec/PLOXION-v0.md#22-the-package) |
| Enforcing `provides` (a module may emit only what it declared) | (proposed) | [§ 3](spec/PLOXION-v0.md#3-the-plc-manifest) |
| PLC v2: a WASI component profile (`xerboxion:ploxion` in WIT) for any language | (proposed) | [§ 10](spec/PLOXION-v0.md#10-profiles-and-the-road-to-rust) |
| The same module on a microcontroller through an interpreter (`wasmi`) | (proposed), not measured yet | [§ 10](spec/PLOXION-v0.md#10-profiles-and-the-road-to-rust) |

Nothing is frozen by ratification yet. Everything marked (proposed) is open for discussion.

---

## Repository

```
ploxion/
├── README.md
├── LICENSE             MIT
└── spec/
    └── PLOXION-v0.md   the ploxion specification: package, manifest, core.json, ABI, bus, store, hot plug, compatibility
```

## Contributing

Open an issue tagged `[PLC]` for the ABI or the manifest, `[CORE]` for `core.json`, `[HOST]` for the host interface. Say which section it
touches and **what an existing ploxion sees**: does a module built today still load, run and unload the same way? If not, the change is
rejected.

## License

[MIT](LICENSE). Anyone can write ploxions, anyone can write a host; the contract stays open, so every ploxion plugs into every host.

---

*Ploxion is the service layer of the [Xerboxion](https://github.com/J0bot/xerboxion) ecosystem: each ploxion is a sovereign block, the
PLC is the contract between them and their host.*
