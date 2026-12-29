# Hemoglobin 0.6.1 — Complete Architecture Guide

**Hemoglobin** (`hemo`) is a full web browser built completely from scratch in [Blood](https://blood-lang.org) (`0.0.25`), targeting Linux (Wayland & X11), macOS, and Windows. Zero code is copied, translated, or linked from Blink, WebKit, Gecko, Servo, V8, SpiderMonkey, JSC, QuickJS, Skia, FreeType, or HarfBuzz. Its HTML/CSS/layout/font/paint/PDF/SVG/WebGL/JS/Wasm/media/audio/WebRTC/TLS/HTTP2/windowing/UI/accessibility stacks all compile into a single ~30 MB self-contained native binary (`./hemo`).

> [!NOTE]
> Scope and scale verified on this checkout (`3f518345`, `hemo 0.6.1`): **1,102 `.blood` files / 434,155 lines** across 5 workspace packages declared in [workspace.blood](workspace.blood) (`.`, `engine`, `desk`, `cocoa`, `user32`), plus 1 tiny Windows linker helper ([stack.c](stack.c)).

---

## 1. Overview & Subsystem Map

| Package / Folder | Namespace | Files | Lines | Responsibility |
|---|---|---:|---:|---|
| `.` (root) | `hemo` | 112 | 30,516 | Browser coordinator, tabs/frames/BFCache, OS sandboxes, IPC/shmem, persistence, ad blocker, hardware |
| `net/` | `hemo.net` | 39 | 12,504 | HTTP/1.1, HTTP/2, TLS 1.3/1.2 + ML-KEM-768, AIA, CORS/CORP/CORB/SRI, partitioned cookies, disk cache |
| `window/` | `hemo.window` | 41 | 12,426 | Native Linux Wayland & X11 wire clients, XKB/IME, D-Bus, PipeWire, keyring, MPRIS2, `desk` host |
| `ui/` | `hemo.ui` | 6 | 9,588 | Self-hosted browser chrome (tabs/sidebar/spaces/split view/omnibox/settings/print) & DevTools |
| `agent/` | `hemo` | 10 | 6,303 | CLI daemon/sessions, `hemo mcp`, diffing, stable `eN` refs, shared-tab & behind-window security |
| `access/` | `hemo.access` | 11 | 3,833 | Unified chrome + page accessibility tree for AT-SPI2 (Linux), VoiceOver (macOS), UIA (Windows) |
| `driver/` | `hemo.driver` | 16 | 3,780 | WebDriver Classic (HTTP), WebDriver BiDi (WS + CDDL), virtual WebAuthn authenticators |
| `sound/` | `hemo.sound` | 6 | 2,181 | 48 kHz mixer & mic capture (PulseAudio, AudioToolbox, WASAPI) + SIMD Kalman echo canceller |
| `fido/` | `hemo.fido` | 5 | 721 | Sandboxed USB CTAP2/CTAP1 FIDO2 security-key worker (`hemo --key`) |
| `plugin/` | `hemo.plugin` | 1 | 177 | `plugin.json` + `page.js` + sandboxed `main.js` command/request hooks |
| `desk/` | `desk` | 2 | 554 | Pure `caps: []` IPC protocol between browser process and isolated native window toolkits |
| `cocoa/` | `cocoa` | 19 | 3,713 | Isolated macOS AppKit/`IOSurface`/AVFoundation/ScreenCaptureKit process (`hemo --cocoa`) |
| `user32/` | `user32` | 17 | 3,901 | Isolated Windows USER32/DWM/OLE/WinRT/UIA process (`hemo --user32`) |
| `engine/package.blood` | `engine` | 1 | 8 | Zero-capability (`caps: []`) pure engine package boundary |
| `engine/web/` | `web` | 116 + 81 `script/` | 84,657 | Two-tier Web APIs: Blood builtins + 94 lazy embedded JS parts + 45 reverse hooks |
| `engine/js/` | `js` | 118 + 10 `script/` | 44,655 | NaN-boxed register VM, generational+full GC, ICs, RegExp, Intl, Temporal, Iterator/`using` |
| `engine/layout/` | `layout` | 79 | 39,863 | Incremental box tree, block/inline/flex/grid/subgrid/table/anchor/multicol/vertical/MathML/print |
| `engine/css/` | `css` | 85 | 36,425 | Tokenizer, 64-bit cascade rank, `@layer`/`@scope`/`@container`/`@property`, math, motion, DevTools |
| `engine/page/` | `page` | 72 | 32,986 | `page.In`/`page.Out` protocol, `Page` event loop, frame pipeline, realms, snapshot, audit, PDF viewer |
| `engine/media/` | `media` | 54 | 27,571 | MP4/WebM/Ogg/FLAC/WAV/AVIF/VTT, AV1/VP9/VP8/H.264, VP8/H.264/Opus encoders, AAC/MP3/Vorbis, WSOLA |
| `engine/font/` | `font` | 49 | 15,344 | SFNT/WOFF/WOFF2/variable fonts, auto-hinter, 3× LCD, COLR v1, GSUB/GPOS/`morx`/Indic/BiDi/Thai |
| `engine/gl/` | `gl` | 22 | 13,199 | Software WebGL 1/2: GLSL compiler, 64-lane SIMD/SIMT shader VM, rasterizer, textures, FBOs |
| `engine/paint/` | `paint` | 31 | 12,991 | SIMD exact-area analytic rasterizer, shadows, filters, SVG renderer, parallel bands, PDF 1.7 writer |
| `engine/pdf/` | `pdf` | 22 | 8,586 | ISO 32000-2 parser, RC4/AES-256, CCITT/JBIG2/JPEG2000, Type 1, AcroForms (no JS), incremental save |
| `engine/rtc/` | `rtc` | 18 | 6,912 | WebRTC: ICE/STUN/TURN, DTLS 1.2, SCTP/DCEP, SRTP/SRTCP, TWCC, RTX/simulcast, jitter buffer + PLC |
| `engine/dom/` | `dom` | 17 | 5,945 | Flat generational arena, word interning, 64-bit attr bloom filter, Shadow DOM, `base-select`, Ranges |
| `engine/wasm/` | `wasm` | 10 | 5,408 | Wasm 3.0 validating single-pass register compiler, WasmGC, 128-bit SIMD, JSPI, JS Strings, Threads |
| `engine/html/` | `htm` | 13 | 5,338 | Streaming 22-state HTML5 tokenizer, 21-mode tree builder, preload scout, sanitizer, legacy encodings |
| `engine/audio/` | `audio` | 6 | 1,799 | 20-node Web Audio graph, 128-frame quantums, partitioned FFT convolver, `AudioWorklet` |
| `engine/crypto/` | `crypto` | 5 | 951 | Constant-time bitsliced SIMD AES-128/192/256, Montgomery math, P-256/384/521, RSA |
| `engine/spell/` | `spell` | 4 | 782 | Zero-capability Hunspell `.aff`/`.dic` parser, suggester, and word extractor |
| `engine/url/` | `url` | 4 | 538 | WHATWG URL wrapper, IDNA visual check, `data:`/MIME decoder, public-suffix eTLD+1 matcher |
| **Total** | | **1,102** | **434,155** | **285 browser/platform files (90,197 lines) + 817 engine files (343,958 lines)** |

---

## 2. The Blood Language & How It Enables Hemoglobin

Blood (`anomalyco/blood`) is a self-hosted, pre-alpha systems language compiling via LLVM/Clang to native code and WebAssembly.

### Compiler & Package Model
- **Pipeline:** `syntax/` → `ingest/` → `resolve/` → `check/` & `derive/` & `comptime/` (compile-time `const` and `@deriver` execution run on an internal **BIR VM**) → `cfg/` & `own/` & `prove/` → `codegen/` & `llvm/` / `emit/` / `link/`.
- **Definition-addressed incremental store:** Pure tracked queries keyed by 256-bit canonical digests (`~/.cache/blood/v1/ws/...`). Unchanged definitions are never rechecked, and `blood test` skips tests whose reachable definitions did not change.
- **Supply-chain pinning:** [workspace.blood](workspace.blood) pins `toolchain: "0.0.25"` and lists workspace-wide `Grant`s (`Grant { via: ["http", "schedule"], caps: [.Clock] }`). [package.lock](package.lock) pins all 7 first-party Blood packages (`brotli`, `html`, `http`, `image`, `schedule`, `tls`, `tls.io`) to commit `427981f4...` with `blake3:` hashes.

### Ownership, Types & Error Semantics
- **Zero-GC, lexical single ownership (no `'a` lifetimes):** Every value has one lexical owner dropped deterministically on scope exit (immediately after last use — hence `AGENTS.md` reminds keeping C-referenced values alive). Loans (`view T`, `view str`, slices) use lexical origin tracking; returned borrowed views declare `from { param }`.
- **Call-site passing modes:** `x: T` (read borrow), `mut x: T` (exclusive mutable borrow, automatic on dot-call receivers), `move x: T` (ownership transfer). Values are moved out of mutable containers with `std.mem.take(mut x)` / `std.mem.replace`.
- **Indexed pools instead of mutable enum payloads:** Because Blood enum payloads cannot be mutated in place, Hemoglobin keeps mutable objects in flat arena pools referenced by `Copy` ID enums (e.g., `js.Kind` → `js.Pool<T>`, `dom.NodeId`, `dom.Control`).
- **Linear types (`linear`):** Resources like `Fd`, `Task<T, E>`, `Mutex<T>`, `Shared<T>`, and `Channel<T>` must be consumed exactly once (`Vec.new_linear()` stores spawned worker handles in [child.blood](child.blood)).
- **Explicit capabilities (`needs`/`provide`/`caps`):** Side effects are resolved statically (zero vtable overhead). Root entrypoints in [main.blood](main.blood) construct a tailored `provide { ... }` block per process mode (`--page`, `--cocoa`, `--user32`, `--key`, browser). Tests swap in `std.sys.MemFs` and `std.sys.Env.Test` cleanly.
- **Typed failures vs traps:** Checked arithmetic traps on overflow (hash/bit code uses `@overflow(wrap)`). Recoverable errors declare `fails { ... }` (e.g., `fails { js.Throw }` across JS/Web/Page functions, `fails { Bad }` in CSS), handled via `?`, `??`, `try`, `try { ... } catch`, `defer`/`errdefer`. Function pointers cannot declare `fails` or capture, so dispatch uses `Copy` enums + `match` (`web.Fn`, `js.Native`).
- **No `dyn` trait objects / `@derive(Hash)` 255-field cap:** Polymorphism uses enums, monomorphized generics, or static `service`/`layer`. Structs deriving `Hash` cap at 255 fields, shaping `css.Style`'s sub-struct and side-table decomposition.
- **Metaprogramming & serialization:** `@derive(bind.Pack)` generates nameless binary codecs for both IPC (`page.In`/`page.Out`, `desk`) and on-disk profile formats (guarded by [kept_tests.blood](kept_tests.blood)). Custom BIR-VM `@deriver`s generate CSS property inheritance (`css.Held` in [apply.blood](engine/css/apply.blood)) and JS builtin tables (`js.derive_builtins` in [builtins.blood](engine/js/builtins.blood)).
- **Structured concurrency:** `std.tasks` provides `scope { fork { ... } }`, `par_map_dynamic`, `par_for_chunks_mut`, `Channel<T>`, `Mutex<T>`, `Shared<T>`, and cooperative cancellation.

### Why Blood Uniquely Fits Hemoglobin
In [engine/package.blood](engine/package.blood), `caps: []` combined with zero `needs { ... }` and zero `ffi` means **the compiler itself** guarantees the entire 344k-line browser engine (HTML, CSS, JS, Wasm, fonts, layout, paint, PDF, media, WebRTC) is pure bytes-in / messages-out — adding a compile-time security boundary directly inside the OS-level process sandbox. Similarly, [desk/package.blood](desk/package.blood) is `caps: []`, and [cocoa/package.blood](cocoa/package.blood) and [user32/package.blood](user32/package.blood) declare `caps: []` with minimal audited `ffi.symbols` allowlists.

---

## 3. Multi-Process Topology, OS Sandboxing & IPC

Hemoglobin compiles to a single binary (`hemo`) that re-execs itself into specialized process roles based on `args[0]` in [main.blood](main.blood).

```mermaid
flowchart LR
    CLI["CLI / MCP / Driver Client"] <-->|"Unix socket / Named pipe / stdin"| B
    subgraph Browser["hemo (Trusted Browser Process)"]
        B["Browser Coordinator\n(browser.blood / hear.blood)"]
        NET["net/ (HTTP/2, TLS, Cookies, Cache)"]
        DISK["Profile, IDB WAL, Cache, Vaults"]
        SND["sound/ (PulseAudio/AudioToolbox/WASAPI + AEC)"]
        B --- NET
        B --- DISK
        B --- SND
    end

    B <-->|"socketpair / pipe + Sheet(fd 3) + Trays(fd 4)"| P1["--page (Tab / Cross-Origin Frame)\nSandbox: seccomp / Seatbelt / LPAC"]
    B <-->|"Multiplexed In.For / Out.From"| P2["--page (Same-Origin Group / Isolated Worker)"]
    B <-->|"Opening.trusted = true"| UI["--page (about:interface Chrome & DevTools)"]
    B <-->|"Opening.trusted = true"| PL["--page (Plugin main.js)"]
    B <-->|"--driver stdin/stdout"| DRV["--driver (Per-Session WebDriver)"]

    B <-->|"desk/ IPC + Sheet"| WIN["macOS --cocoa / Windows --user32\n(Linux uses native Wayland/X11 in Browser)"]
    B <-->|"CTAPHID / CTAP2"| KEY["Linux --key (Sandboxed USB FIDO2)"]
    B <-->|"XDG Portal"| AUX["Linux --files / --place / --share\nmacOS --sense / --share / --keep-key"]
```

### Browser Coordinator & Process Assignment
- **[browser.blood](browser.blood)** owns `tabs`, `fronts`, `pages`, `Poller`, `net`, `profile`, `databases`, `caches`, `services`, `shared`, `lines` (`MessagePort`s), `locks`, `plugins`, `captures`, `speaker`, `fonts`, `vault`, `purse`, and `ceremonies`. `with_browser` spawns scoped background threads: network runner, font scanner, `Unpacker` ([packed.blood](packed.blood)), download `Writer` ([downloads.blood](downloads.blood)), 2× parallel read `chores`, and 1× serialized ordered write `keeper` ([chores.blood](chores.blood)).
- **Fairness & backpressure:** `Browser.wait` polls all sockets/fds; outbound writes pause network delivery for a host process on `EAGAIN` (`net.hold(n, true)`) and kill it past `MAX_WAITING = 512 MiB`. Inbound messages dispatch with a `PAGE_TURN = 4 ms` budget per page; every `page.Out` is validated as attacker input in [hear.blood](hear.blood) (`ACTIVATION = 5s`).
- **BFCache ([resting.blood](resting.blood)):** Eligible navigated-away pages enter `Role.Resting(tab_id)` with `In.Sleep(true)` (max 3/tab, 6 global; TTL 600s, or 180s for `no-store` invalidated on `HttpOnly` cookie changes).
- **Pre-warmed spare:** `keep_spare` maintains one idle `Role.Spare` `--page` process for instant navigation.

| Web Construct | Process Assignment |
|---|---|
| Top-level tab | Dedicated `--page` process (unless same-origin `window.open` with compatible COOP/COEP) |
| Cross-origin / sandboxed opaque iframe | Dedicated `--page` process (`MAX_DEPTH = 8`, `MAX_CHILDREN = 1000`, `MAX_HOSTS = 100` in [frames.blood](frames.blood)) |
| Same-origin iframe / popup | Co-located in host process via [near.blood](near.blood) (`MAX_NEAR = 200`, `In.For`/`Out.From` multiplexing, aliases `>= 0x8000_0000`) |
| Dedicated Worker | Dedicated process, **except** same-origin workers under `crossOriginIsolated` share parent's process for `SharedArrayBuffer` |
| `SharedWorker` | Always its own process ([shared.blood](shared.blood)), keyed by partitioned `(circle, url, name)` |
| Service Worker | Dedicated tabless `Role.Service` process ([service.blood](service.blood)); exits after 30s idle / 300s event max |
| UI Chrome / Plugin `main.js` | Sandboxed `--page` process with `Opening.trusted = true`, routed to `serve_trusted` |

### OS-Level Sandboxing

| Platform | File | Key Mechanisms Applied Before Reading Untrusted Input |
|---|---|---|
| **Linux** | [sandbox.blood](sandbox.blood) | `PR_SET_PDEATHSIG(SIGKILL)`, `PR_SET_DUMPABLE(0)`, `RLIMIT_AS = 8 GiB`, `RLIMIT_STACK = 64 MiB`, `PR_SET_NO_NEW_PRIVS`, **seccomp-BPF**: checks native arch (`x86_64`/`aarch64`, else `KILL`), **W^X** (`mmap`/`mprotect` with `PROT_EXEC` → `KILL`), blocks `write`/`writev`/`sendto` to `fd 3` (`SHEET`) & `fd 4` (`TRAYS`), `clone` restricted to exact glibc thread flags `0x3D_0F00` (`clone3` → `ENOSYS`), **strict 29-syscall allowlist** (default `EPERM`). Also reused by `hemo --key`. |
| **macOS** | [seatbelt.blood](seatbelt.blood) | `pthread` `kqueue` `EVFILT_PROC`/`NOTE_EXIT` parent-death watcher (`_exit(0)`), `RLIMIT_CORE = 0`, `RLIMIT_AS + 8 GiB` + `100 ms` `ITIMER_PROF`/`SIGPROF` RSS watchdog (`hemo_weigh`), `csops` `CS_HARD\|CS_KILL\|CS_ENFORCEMENT`, Seatbelt SBPL `(deny default)` + explicit deny rules for every Unix syscall in `1..=557` outside a 56-call allowlist. |
| **Windows** | [appcontainer.blood](appcontainer.blood), [win32.blood](win32.blood), [stack.c](stack.c) | **Job Object** (1 active proc, 8 GiB cap, kill-on-close, full UI restrictions `0xFF`), unique zero-capability **LPAC** (Less-Privileged AppContainer, `ALL APPLICATION PACKAGES` removed, deleted immediately after spawn), **Restricted Token** (`DISABLE_MAX_PRIVILEGE`, strips user/group SIDs), strict handle allowlist, no child processes, **13 process mitigation policies** (`0x1111_1111_1111_1105`: DEP, HEASLR, ACG dynamic-code prohibit, CFG, Win32k disable, MS-signed-only, non-system font block, strict handles). Child self-verifies (`find_locks`). `stack.c` sets `/STACK:67108864`. |

### IPC & Shared-Memory Buffers
- **Transport ([process.blood](process.blood), [pipes.blood](pipes.blood)):** Length-prefixed `bind.Pack` frames (`MAX_MESSAGE = 256 MiB`). Unix uses nonblocking `AF_UNIX` `socketpair` (1 MiB buffers); Windows bridges 3 anonymous-security unidirectional named pipes to a port-verified localhost TCP socketpair via two Win32 carry threads (`hemo_carry_in`/`out`) so `Poller` works uniformly. Session IPC pipes use strict user/integrity SDDLs verified via `GetSecurityInfo`.
- **Page Pixel Surface ([sheet.blood](sheet.blood), [coast.blood](coast.blood)):** ~3 GiB virtual reservation (`WHOLE_SHEET`, `fd 3` / `HEMO_SHEET`: Linux `memfd_create` + `F_SEAL_SHRINK`; macOS unlinked `shm_open`; Windows `SEC_RESERVE` section committed via `VirtualAlloc`). Uses a circular row buffer (`Lies { across, high, from, first, spare }`) so vertical scrolling shifts `first` without copying pixels; old buffers are reclaimed via `MADV_REMOVE` / `MADV_FREE_REUSABLE` / `MEM_RESET` after `In.Taken`. `coast.blood` continues scrolling against pre-painted `spare` rows for up to 3s if JS stalls > 30 ms.
- **Video Overlay Ring ([below.blood](below.blood)):** 512 MiB virtual reservation (`fd 4` / `HEMO_TRAYS`) with 16 `page.Tray` slots (RGBA or planar YUV) decoded directly by child threads, composited beneath a page `Hole` or software-blitted.
- **Off-screen RLE Compression ([packed.blood](packed.blood)):** Compresses hidden/resting tabs after 60s idle (or 2s under pressure) with RLE + identical-row deduplication (~44 MiB 5K → ~2 MiB), returning OS pages and decompressing on up to 8 threads on tab switch.
- **Cross-Process Web State ([ports.blood](ports.blood), [windows.blood](windows.blood), [shared.blood](shared.blood)):** Routes `MessagePort`s (`MAX_LINES = 10k`/page, `MAX_MAIL = 64 MiB`), opaque window handles (`FAR`/`ELSEWHERE`, COOP enforcement), `BroadcastChannel`, Web Locks, `SharedWorker`s, cross-page `blob:` URLs, and opaque client UUIDs.

---

## 4. Zero-Capability Engine Core (`engine/`, `caps: []`)

### `page.In` / `page.Out` Protocol ([protocol.blood](engine/page/protocol.blood))
Because `engine` has zero ambient capabilities, the host supplies `now: f64` on every `hear`/`work` call and initial CSPRNG entropy via `In.Start.seed`. All IPC types derive `bind.Pack` and multiplex realms with `In.For(u32)` / `Out.From(u32)`.
- **`page.In` (Browser → Page):** Lifecycle/routing (`Start`, `Open`, `Sleep`, `Leave`, `Follows`, `Cast`), network/fonts (`Head`, `Body`, `Failed`, `Sent`, `Font`), viewport/compositing (`Resize`, `Shown`, `InView`, `Paint`, `Room`, `Taken`, `Trays`), input/editing (`Mouse`, `Wheel`, `Pinch`, `TapTwice`, `Key`, `Paste`, `Compose`, `Files`, `Picked`, `Chosen`, `Login`, `Card`, `Spelled`, `Keep`), navigation/history (`MoveWithin`, `Traverse`, `Entries`, `WindowAt`, `Frames`), storage/IDB (`Cookies`, `Stored`, `DbRecords`, `DbYours`, `DbClose`), media/RTC/sockets (`Captured`, `Heard`, `Seen`, `Socket*`, `Call`), child-frame forwarding (`Child*`), messaging/SW/Cache/OPFS/Locks/WebAuthn (`Posted`, `Port*`, `Event`, `Serviced`, `Cached`, `Filed`, `Lock`, `Credential`), and automation/a11y/DevTools (`Told`, `Do`, `Access`, `Tools`).
- **`page.Out` (Page → Browser):** Lifecycle/security (`Reached`, `Close`, `Threw`, `Policies`, `ReferrerPolicy`, `Minds`, `Left`), network/fonts (`Fetch`, `Abort`, `Preconnect`, `Font`, `Blob`), navigation/chrome (`Navigate`, `Go`, `History`, `Title`, `Icon`, `Cursor`, `Console`, `Save`), paint (`Shift`, `Frame`, `Coast`, `Beyond`, `Below`, `Runs`, `Painted`, `Drawn`), input/clipboard/pickers (`Copy`, `Dialog`, `Menu`, `Pick`, `Login`, `SignedIn`, `WantsCard`, `Choose`, `Took`, `Drags`, `Caret`, `FullScreen`, `Spell`), children (`Child*`, `Focus`, `Reveal`), storage/IDB (`SetCookie`, `Store`, `Db*`), messaging/SW/Cache/OPFS/Locks/WebAuthn, audio/capture/sockets/RTC (`Sound`, `Capture`, `Notify`, `Locate`, `Media`, `Socket*`, `Call`), and `Ask`/`Reply`/`Access`/`Tools`.

### `page.Page`, Realms & Event Loop ([page.blood](engine/page/page.blood), [turn.blood](engine/page/turn.blood), [near.blood](engine/page/near.blood))
- **Pure-data worker offloads:** `child.blood` runs helper threads outside `engine` over plain data structs returned by `engine/page/`: `aside.blood` (parallel video decode), `bands.blood` (parallel band paint), `loader.blood` (off-thread JS parse/compile for scripts `>= 8 KB`), `resources.blood` (image decode), `calls.blood` (WebRTC loop), and `recorder.blood` (MediaRecorder/WebCodecs).
- **Same-process realms (`near.blood`):** Co-located iframes, openers, and `crossOriginIsolated` Workers share one `js.Vm`. `turn_to(mut p, realm)` swaps active `Page` with `near.away[place]` while unifying `vm`, Wasm stores, and shared font tables. Cooperative Workers run on VM `Strand`s balanced with `±50 ms` lead credit and `Atomics.wait` pausing.
- **Event loop priority (`work_own`):** (1) fuel setup & paused script resume (sync XHR / modal / system-font wait / `Atomics.wait`), (2) `thrown` (`window.onerror`), (3) microtask checkpoint (`js.run_job` + `unhandledrejection`), (4) `first` queue (script load/error, `Leave`, media queries), (5) `next_thing()` interleaving `OffscreenCanvas`, in-progress frames, WebRTC/media/audio, starvation-guarded overdue frames (`50 ms`) & timers (`4 ms`/`50 ms`), coalesced user input (`MOST_PLACES = 500`), animations/lookahead rows, tasks, incremental HTML parsing, due timers (4 ms nesting clamp after depth 5; 1s/60s background throttle), idle frames, PDF sheets, accessibility, DevTools, and background prerender.
- **9-step rendering pipeline ([frame.blood](engine/page/frame.blood)):** `Focus` → `Size` (`pagereveal`, viewport fit, smooth scroll, `resize`, media queries) → `Scroll` (snap, scroll/scrollend, scroll timelines, snapshot `rAF`) → `Calls` (1 `rAF`/turn) → `Layout` (up to 300 ms system font wait, iterative `@container` up to 100 rounds, scroll anchoring, CSS animations) → `Observe` (`ResizeObserver`/`IntersectionObserver`) → `Move` (re-layout up to 4 rounds if observers dirtied layout) → `Turn` (View Transitions) → `Paint` (dirty rects via `Parts`, 64px row tile hashes via `Prints`, scroll `Shift`/`Coast`/`Beyond`, parallel bands, Houdini `paint()` worklets, video holes, `In.Taken` backpressure).
- **Streaming HTML & scripts ([loader.blood](engine/page/loader.blood), [scripts.blood](engine/page/scripts.blood), [policy.blood](engine/page/policy.blood)):** Supports `Html`/`Xml`/`Text`/`Picture`/`Film`/`Sheets`/`Script` shapes, preload scout during parser-blocking scripts, `<head>` stylesheet prioritization, parser-blocking/async/`defer`/ordered/module-graph script queues, Import Maps, JSON/CSS/Text module assertions, first-paint suppression (up to 3s for render-blocking assets / `<link rel=expect>`), `document.write`, `multipart/x-mixed-replace`, and CSP (`upgrade-insecure-requests`, nonces, Trusted Types).
- **Idle tidying:** After 3s idle and 100 ms work, packs JS bytecode, runs GC, releases parser/layout/image caches, and trims the heap.

### DOM, HTML5 & URL (`engine/dom/`, `engine/html/`, `engine/url/`)
- **DOM ([dom.blood](engine/dom/dom.blood), [shadow.blood](engine/dom/shadow.blood), [live.blood](engine/dom/live.blood), [picker.blood](engine/dom/picker.blood)):** Flat `Vec<Node>` arena (`NodeId`, freelist + monotonic generation `turn: u32` for stale handle detection), intrusive linked-list pointers, `Words` ID/class/tag interning (`Copy` `u32` IDs), 142-tag `Tag` enum, 64-bit `Node.named` attribute bloom filter, `Dom.ids` index, 3 version counters + granular `Dirty` propagation, state-preserving `moveBefore`, cross-realm `take_over`, `Dom.top` top layer, named + imperative Shadow DOM slots, customizable `<select>` (`base-select` + `<selectedcontent>`), pooled `Control`s (all 22 `<input>` types + segmented date/time `Moment`), live UTF-16 `Range`/`NodeIterator` adjustment, scoped custom-element registries, XML parser/serializer, and XPath 1.0.
- **HTML5 ([html.blood](engine/html/html.blood), [tokenizer.blood](engine/html/tokenizer.blood), [tree.blood](engine/html/tree.blood), [scout.blood](engine/html/scout.blood), [entities.blood](engine/html/entities.blood)):** Resumable streaming parser (yields `Hungry`/`Script`/`Custom`/`Placed`/`Done`) supporting re-entrant `document.write`, 22 WHATWG tokenizer states (`MAX_ATTRS = 1024`), full sorted named entity table, 21 tree-builder insertion modes (adoption agency, foster parenting, declarative shadow roots, SVG/MathML foreign content, quirks mode, `MAX_OPEN = 512`), inline Sanitizer (`cleaner.blood`), preload `Scout`, iterative serializer (`getHTML()`), and WHATWG streaming decoders including CJK tables (`GBK`, `GB18030`, `Big5`, `EUC-JP`, `ISO-2022-JP`, `Shift_JIS`, `EUC-KR`).
- **URL ([url.blood](engine/url/url.blood), [data.blood](engine/url/data.blood), [site.blood](engine/url/site.blood)):** Built on `std.url` with IDNA visual-validity check (`font.makes_host`), nested `blob:` origin unwrapping, `data:`/MIME parsing, and public-suffix eTLD+1 matching.

### Two-Tier Web APIs (`engine/web/` — 197 files), `engine/crypto/` & `engine/spell/`
- **Tier 1 (116 Blood files):** Hot-path DOM/CSSOM/Events/Layout/Canvas/WebGL/Audio/Wasm/Storage/Timers/Observers/Ranges/structuredClone, dispatched via `Copy` enum `web.Fn` (no function pointers) with identity-preserving `Node.wrapper: u32` → `js.Kind.Host` cells across ~190 `Interface` prototypes.
- **Tier 2 (81 `engine/web/script/*.blood` files, 94 `PARTS`):** Async/Promise-heavy/callback-reentrant APIs (`fetch`, `xhr`, `streams`, `indexeddb`, `caches`, `files`/OPFS, `rtc`, `media`, `animate`, `navigation`, `temporal`, `act`, `driver`, `bidi`, `hemo`, etc.) written in strict JS inside Blood raw strings so scripts can pause for `Atomics`/sync-XHR/modals/fuel preemption and be GC'd safely. Only `events` and `base` load eagerly; the other 92 install lazy stubs filled on first access via private `$` helpers.
- **45 reverse `Hook`s** let Blood invoke JS handlers; `came_too_early` transparently pauses and retries layout-metric JS calls while system fonts arrive. Full GC integration traces detached DOM trees to fixpoint (`trace_detached`) and frees native pool cells on collection.
- **[engine/crypto/](engine/crypto/aes.blood):** Constant-time bitsliced 16-block SIMD AES-128/192/256 (CBC/CTR/GCM/KW), constant-time Montgomery math, projective NIST P-256/P-384/P-521 ECDH/ECDSA, and RSA (up to 2048 B).
- **[engine/spell/](engine/spell/dictionary.blood):** Pure-Blood Hunspell `.aff`/`.dic` spellchecker with compound/affix rules, bounded edit-distance suggestions (`TRIES = 40_000`), and URL/acronym-skipping word extraction.

---

## 5. Rendering, Typography, Painting, PDF & WebGL

### `engine/css/` (85 files, 36,425 lines)
- **Tokenizer & parser ([token.blood](engine/css/token.blood), [sheet.blood](engine/css/sheet.blood)):** Precomputed O(1) bracket skip distances, 62 units, CSS Values 5 URL modifiers, `TAINTED` flag tracking `attr()` values so `sends_secrets()` blocks exfiltration in `url()`/`src()`/`image-set()`. Supports nesting (`NESTING = 32`), `@layer`, `@media` (MQ4 range syntax), `@supports` (`selector()`, `font-format()`, `font-tech()`, `at-rule()`), `@container` (size, `style()`, `scroll-state()`), `@scope`, `@starting-style`, `@property`, `@keyframes`, `@position-try`, `@font-feature-values`, `@font-palette-values`, `@counter-style`, `@view-transition`, `@page` + margin boxes.
- **64-bit sortable cascade rank ([cascade.blood](engine/css/cascade.blood), [index.blood](engine/css/index.blood)):** Packs `LEVEL` (3b) | `TREE` (3b, Shadow DOM) | `ATTRIBUTE` (1b) | `LAYER` (12b, up to 4096 layers) | `WEIGHT` (24b specificity) | `NEARNESS` (3b `@scope` proximity) | `ORDER` (18b); `!important` flips tree & layer bits via XOR. Buckets rules with ancestor Bloom filters and incremental `fresh.blood` rematching.
- **Custom properties & math ([vars.blood](engine/css/vars.blood), [typed.blood](engine/css/typed.blood), [substitute.blood](engine/css/substitute.blood), [length.blood](engine/css/length.blood)):** Cycle-checked `var()`, `env()`, typed `attr()`, `if()`, full `@property`/`registerProperty()` syntax validation & interpolation, dimensional `calc()`/`min()`/`max()`/`clamp()`/`round()`/trig/pow/log/`calc-size()`/`sibling-index()`/`random()`.
- **`css.Style` decomposition ([style.blood](engine/css/style.blood), [css.blood](engine/css/css.blood)):** Kept `Copy` and under Blood's 255-field `@derive(Hash)` cap via inline sub-structs (`Caret`, `EmphasisMarks`, `Scheme`, `Edges`, `Corners`, `OwnSize`, `ClipMargin`) + interned side tables on `Css` (`extras`, `scrollings`, `anchorings`, `castings`, `shapes`, `offsets`, `border_images`, `gap_rules`, wide-gamut `wides`, etc.). `@derive(css.Held)` and `@derive(css.Mix)` auto-generate inheritance and interpolation. Style sharing respects `:visited` color-only privacy (`Share`) and pre-applies `zoom`.
- **Animations, dark mode & DevTools ([motion.blood](engine/css/motion.blood), [timeline.blood](engine/css/timeline.blood), [smil.blood](engine/css/smil.blood), [applied.blood](engine/css/applied.blood)):** Zero-growth fixed `Own` animated table slots, 3D matrix slerp, `scroll()`/`view()` timelines, SVG SMIL `Clockwork`, Oklch paint-time-only auto dark mode (`layout/night.blood` + `paint/tone.blood`, leaves computed styles untouched), and full rule attribution including commented-out declarations (`.Off`).

### `engine/layout/` (79 files, 39,863 lines)
- **Incremental tree ([tree.blood](engine/layout/tree.blood), [mend.blood](engine/layout/mend.blood), [keep.blood](engine/layout/keep.blood)):** Flat `boxes`/`lines`/`runs`/`glyphs`/`cuts`/`rules`/`gaps`/`anchored`/`repeats`. Paint-only style changes skip layout; `Tree.mend` attempts localized single-subtree relayout splicing into `Stage`; full passes reuse unchanged subtrees via `Work.adopt`.
- **All major formatting contexts:** Normal flow + `shape-outside` floats ([flow.blood](engine/layout/flow.blood), [floats.blood](engine/layout/floats.blood)), inline formatting with UAX #14 line breaks, `text-wrap: balance`/`pretty`, `-webkit-line-clamp`, `text-fit`, UAX #9 BiDi visual runs, `<ruby>` ([lines.blood](engine/layout/lines.blood), [order.blood](engine/layout/order.blood), [ruby.blood](engine/layout/ruby.blood)), Flexbox + gap decorations ([flex.blood](engine/layout/flex.blood)), CSS Grid + Subgrid ([grid.blood](engine/layout/grid.blood), [subgrid.blood](engine/layout/subgrid.blood)), CSS 2.2/Tables 3 + collapsed border joints ([table.blood](engine/layout/table.blood)), CSS Anchor Positioning + `@position-try` fallbacks ([anchor.blood](engine/layout/anchor.blood)), Multi-column + `::column` ([columns.blood](engine/layout/columns.blood)), vertical writing modes via coordinate rotation ([turn.blood](engine/layout/turn.blood)), and MathML Core with OpenType `MATH` stretchy operators ([math.blood](engine/layout/math.blood)).
- **Fragmentation & `@page` print ([breaks.blood](engine/layout/breaks.blood), [print.blood](engine/page/print.blood)):** Strip-then-cut fragmenter handling multi-col & paged media, `orphans`/`widows`, named pages, repeating `thead`/`tfoot`, float pushing (up to 5 rounds), `@page` margin boxes, and vector PDF emission.
- **Stacking, hit testing & visual viewport ([stacking.blood](engine/layout/stacking.blood), [phone.blood](engine/page/phone.blood)):** Display list `Stack.steps` + transform/scroll/sticky `Pane`s (scrolled without rebuilding boxes), exact reverse-paint hit testing (`border-radius`/`corner-shape`/`clip-path`/`inert`/SVG delegation), and 3-viewport mobile/pinch-zoom model (`Phone`, 1×–5× smooth zoom without relayout, 250 ms double-tap zoom).

### `engine/font/` (49 files, 15,344 lines)
- **Parsing & variations:** Bounds-checked SFNT/TTC (31 tables, shared CFF dedup), WOFF, WOFF2 (Brotli + transformed `glyf`/`hmtx` rebuild), `glyf`, CFF/CFF2 charstrings, variable fonts (`fvar`/`avar` v1+v2/`gvar` IUP/`HVAR`/`MVAR`/`FeatureVariations`), built-in stroke fallback font, minimal CID CFF generator (`make.blood` for PDF embedding), and OpenType `MATH`.
- **Rasterization & color:** Exact-area rasterized glyph cache (32 MB, 4 horizontal quarter-pixel phases), custom vertical stem/blue-zone auto-hinter (`fit.blood`, no TrueType VM), 3× LCD RGB/BGR subpixel rendering with 5-tap/3-tap FIR filters + 8×256 gamma LUT, bitmap emoji (`CBDT`/`CBLC`/`sbix`), `COLR` v0, and full **`COLR` v1** paint-graph DAG renderer (`graph.blood`, 28 compositing modes).
- **Shaping & scripts:** Word-cached em-space shaping, GSUB types 1–8 / GPOS types 1–9 + `GDEF`, Apple AAT `morx` state machines, 12-script Indic/SEA universal syllable reorderer (`syllables.blood`), Unicode 17.0.0 UAX #9 BiDi + cursive joining + RFC 5892/5893 IDNA validation, Liang TeX hyphenation (EN/DE/SV), and dictionary Thai word breaking.

### `engine/paint/` (31 files, 12,991 lines) & `engine/pdf/` (22 files, 8,586 lines) & `engine/gl/` (22 files, 13,199 lines)
- **`engine/paint/`:** Premultiplied `0xAARRGGBB` `Bitmap` + `Canvas` stack; **SIMD exact-area analytic scanline rasterizer** ([raster.blood](engine/paint/raster.blood), `f32x8` `cover8` fast path for ≤8 edges); all Porter-Duff + 16 CSS blend modes (`mix.blood`, 8-wide SIMD); Linear/Radial/Conic gradients (`shade.blood`); O(pixels) analytical Gaussian rounded-box shadows (`shadow.blood`); auto-downsampled blur layers, CSS filters, `backdrop-filter`, masking, and full SVG `<filter>` DAG (`effects.blood`, `light.blood`); direct DOM SVG renderer (`svg.blood` re-entering HTML for `<foreignObject>`); PNG/JPEG/WebP/AVIF/ICO/EXIF/ICC + APNG/GIF/WebP flipbooks; Canvas 2D deferred command queue (`engine/web/canvas.blood`). Dirty tracking combines layout diff (`differ.blood`), scroll blit, 64px row tile hashes (`prints.blood`), and load-balanced **parallel horizontal band painting** (`bands.blood`). **`pdf.blood`** emits native PDF 1.7 vectors, `/ExtGState`, Form XObjects/SMasks, gradients, `/DCTDecode`/`/FlateDecode` images, links, and subset `/CIDFontType0C` + `/ToUnicode` searchable text.
- **`engine/pdf/`:** Fault-tolerant ISO 32000-2 parser with xref/XRefStm/ObjStm + full-file recovery (`file.blood`), V1–V5/R2–R6 RC4/AES-128/AES-256 encryption (`lock.blood`), chained filters + PNG/TIFF predictors, from-scratch **CCITT G3/G4 fax**, **JBIG2** (MQ arithmetic coder), **JPEG 2000** (EBCOT + 5/3 & 9/7 DWT), **PostScript Type 1** → CFF converter, time-sliced content stream renderer, color spaces/functions/Coons & tensor-product shadings, Optional Content Groups, positioned text extraction (`lines_of`/paragraphs), interactive AcroForms with generated `/AP /N` appearances (**never runs PDF JS**), and signature-preserving **incremental save** (`save.blood`).
- **`engine/gl/`:** Full software WebGL 1.0 & 2.0 state machine (`context.blood`, `ask.blood`, 28 extensions, hard resource limits + `FUEL = 1.5B` draw cap → `CONTEXT_LOST`), GLSL parser/typechecker ([parse.blood](engine/gl/parse.blood)), compiler hoisting uniforms into `setup` ([emit.blood](engine/gl/emit.blood)), **64-lane SIMD/SIMT register VM** ([run.blood](engine/gl/run.blood): 64 vertices or 4×(8×2) fragment quads for `dFdx`/`dFdy` slopes, predicated branches), rasterizer ([raster.blood](engine/gl/raster.blood)), textures (`2D`/`3D`/`2D_ARRAY`/`CUBE_MAP`), and framebuffers/renderbuffers ([frames.blood](engine/gl/frames.blood)).

---

## 6. JavaScript, WebAssembly, Media, Audio & WebRTC

### `engine/js/` (128 files, 44,655 lines)
- **64-bit NaN-boxed `js.Value`** ([value.blood](engine/js/value.blood)): `f64` verbatim; negative quiet-NaN tags for `SPECIAL`, `STRING` (`Ascii` SSO / `Wide` UTF-16 / lazy `Rope`), `SYMBOL`, `BIGINT`, `OBJECT` (with inline 31-bit array-index `Key`s and interned `Vm.atoms`).
- **Heap, pools & GC ([vm.blood](engine/js/vm.blood), [gc.blood](engine/js/gc.blood)):** Flat arena vectors with `@align(64)` `ObjCell`s + `Pool<T>` for mutable payloads + up to 256 realms sharing one heap. Generational **minor GC** (`kept_objs`/`kept_strs` bitsets) promoting to **full mark-sweep** (sweeps shapes, atoms, scripts, dead realms). `Fresh` tracks allocations during nested Blood→JS calls so GC runs safely without C-stack scanning. Prefetches 16 objects per mark batch; ephemeron `WeakMap`s, `WeakRef`, `FinalizationRegistry`. Cold sources (`>= 32 KB`) and uncalled bytecode pack with **zstd** (`Nap`), waking on demand.
- **Compiler & register VM (no JIT):** Zero-alloc lexer → iterative/cover-grammar parser (`parse_depth = 1000`, off-thread compile `>= 8 KB` in `ahead.blood`) → 2-pass scope resolver + bytecode compiler emitting 64-bit `Word` ops with superinstruction fusion (`GetSlotPropCall`, etc.) and heap `Scope` cells only for captured vars. Two-tier interpreter: `run_quick` executes against a fixed `WINDOW = 65536 + 8` slice on `Exec.stack` (`1M` values) to elide register bounds checks. Accelerated by ~40 inline `Quick` builtins, non-recursive `Op.Each` trampolines (`Array.map/filter/sort`, Wasm re-entry), and memoized pure string-reader functions (`answers.blood`).
- **Objects, ICs & ES2025/2026 coverage:** Hidden-class `Shape` transition trees (≤64 shared props, dict fallback above) + 3-level inline caches (mono own-prop patched into bytecode → 2-entry poly with `Vm.epoch` proto guard → 4096-entry megamorphic table); dense/O(1)-queue `.SlowArray`s; full classes + private fields + instance-size prediction; `async`/generators (`Suspended`, lazy `early_promise`), ES modules (Tarjan cycles, top-level `await`, JSON/CSS/Text imports); explicit-stack backtracking NFA **RegExp** (Unicode 17.0.0, `u`/`v`/`d`, ReDoS choice/turn caps); `Float16Array`, `Uint8Array` base64/hex, `SharedArrayBuffer` + `Atomics` across cooperative `Strand`s with **`Vigil`** busy-wait spinlock preemption; all 9 `Intl` constructors + embedded 2026 IANA time zones; self-hosted **`Temporal`**, `Iterator` helpers, and **`using`/`await using`** (`engine/js/script/`).

### `engine/wasm/` (10 files, 5,408 lines)
- **WebAssembly 3.0** validating **single-pass** register-bytecode compiler (`build.blood`, exactly **256 opcodes** so `w & 0xFF` needs no bounds check) with copy-eliding virtual stack and 18 fused superinstructions.
- Supports canonical isorecursive `rec` type groups, **WasmGC** structs/arrays/exceptions allocated directly inside `js.Vm.objs` (collected by JS GC!), tail calls, `try_table` + legacy EH, multi-memory, memory64, **128-bit fixed + relaxed SIMD** (native Blood `simd<T, N>`), **`wasm:js-string` builtins**, **JSPI stack switching** (`Suspending`/`promising`), and **Threads/Atomics** (`0xFE`, cooperative over `js.Strand`s). Linear memory `Vec<u8>` transfers zero-copy between `wasm.Store` and `js.Vm.buffers`.

### `engine/media/` (54 files, 27,571 lines) & `engine/audio/` (6 files, 1,799 lines) & `engine/rtc/` (18 files, 6,912 lines)
- **`engine/media/`:** Streaming demuxers for MP4/fMP4 (MSE), WebM/Matroska (plus **`WebmWriter`** muxer for `MediaRecorder`), Ogg, MP3/ADTS AAC, WAV, FLAC, AVIF, and WebVTT. **3-stage parallel video decoders** (`FilmReader` + luma `FilmMaker` + chroma `FilmMaker` in `aside.blood`) for **AV1** (8/10-bit SIMD, tiles, OBMC, warped, CDEF, Wiener/SGR, film grain), **VP9** (Profile 0 + alpha), **VP8** (+ alpha), and **H.264** (up to High Profile, CABAC, I/P/B). Real-time **VP8 & H.264 encoders** (`draft.blood`: 1–3 temporal layers + progressive static text sharpening for screen sharing). Audio: **Opus** (SILK+CELT decode + real-time CELT `OpusWriter` encode), **AAC-LC**, **MP3**, **Vorbis I**, **FLAC**, **PCM/G.711**, H.273 color conversion, webcam MJPEG/YUYV/NV12, **WSOLA** pitch-preserving time stretch, MSE, and **WebCodecs**.
- **`engine/audio/`:** 128-frame quantum graph (`graph.blood`) with Kahn topological sort (delay-cycle breaking), speaker up/down-mixing, 20 node types (including band-limited wavetable `Oscillator`, 8 `BiquadFilter`s, `IIRFilter`, oversampled `WaveShaper`, lookahead `DynamicsCompressor`, `Analyser`, 2-stage uniformly partitioned FFT `Convolver`, 512-phase sinc resampler, `AudioWorklet`), a/k-rate `AudioParam` automation, and `OfflineAudioContext`/realtime 50 ms lookahead output.
- **`engine/rtc/`:** Complete from-scratch WebRTC stack running on a dedicated helper thread (`page.Calls`): full SDP/JSEP, **ICE** (host/srflx/relay/prflx, nomination, restarts), **STUN** (HMAC-SHA1, CRC32), **TURN** (UDP/TCP/TLS, digest auth), **DTLS 1.2** (ephemeral P-256 X.509, X25519/P-256 ECDHE, AES-128-GCM, EMS, `use_srtp` extractor), **SCTP/DCEP** (CRC32C, PR-SCTP, `RE_CONFIG`, congestion control, DataChannels), **SRTP/SRTCP** (AES-GCM + AES-CM-HMAC-SHA1, 48-bit ROC, anti-replay), **RTP/RTCP** (BUNDLE `mid`, TWCC, NACK, RTX, PLI/FIR, REMB, simulcast, DTMF, Encoded Transform), delay-gradient BWE + 5 ms pacer, VP8/VP9-SVC/H.264/AV1 packetizers, 98th-percentile **audio jitter buffer + pitch-period PLC + lip-sync**.

---

## 7. Browser Process Services: Network, Windowing, UI, Accessibility, Storage & Hardware

### Networking (`net/` — 39 files, 12,504 lines)
- **Scheduler ([net.blood](net/net.blood)):** Task-per-job with per-job `Poller`, monotonic tab keys, sleep/interface-change detection (`State.network`), caps (80 active / 120 lasting / 48 per-page / 6 per-host bypassed by HTTP/2), memory throttling (`512 MiB` → `8 MiB` past 1 GiB global), lazy file upload/blob streaming, HTTPS-first auto-upgrade (3s fallback), HSTS, and `Clear-Site-Data`.
- **HTTP/1.1 & HTTP/2 ([conn.blood](net/conn.blood), [http1.blood](net/http1.blood), [http2.blood](net/http2.blood)):** RFC 8305 Happy Eyeballs (250 ms stagger), smuggling-hardened HTTP/1.1, full RFC 9113 HTTP/2 (`Trunk`s, 16 MiB/1 MiB windows, stateless HPACK, `PING` liveness, `GOAWAY` retry, push rejected).
- **Two-tier TLS + Post-Quantum KEM ([newer.blood](net/newer.blood), [older.blood](net/older.blood), [kem.blood](net/kem.blood), [issuers.blood](net/issuers.blood)):** Tries Blood's compact `tls` TLS 1.3 handshake first; falls back to custom RFC 8446 TLS 1.3 (`X25519MLKEM768` hybrid using from-scratch constant-time **FIPS 203 ML-KEM-768**, `HelloRetryRequest`, `KeyUpdate`) → safe-only TLS 1.2 (6 ECDHE+AEAD suites, EMS, downgrade sentinel, no renegotiation) on the same socket. AIA intermediate cert fetching (24h host cache), local-device self-signed leaf pinning (`device.blood`).
- **Security, cookies & cache ([check.blood](net/check.blood), [site.blood](net/site.blood), [cookies.blood](net/cookies.blood), [cache.blood](net/cache.blood), [proxy.blood](net/proxy.blood)):** Private Network Access (`Local < Private < Public`), CORS + preflight cache, CORP/COEP, CORB, SRI, CSP `frame-ancestors`, `X-Frame-Options`, `BAD_PORTS`, **mandatory 3P cookie partitioning** (`cookies-of-guests`, RFC 6265bis `SameSite=Lax`, `__Host-`/`__Secure-`), **double-keyed** 64 MiB RAM / 256 MiB disk cache (user 0 Public only, `Vary`, 304 renewal), HTTP/SOCKS5 proxies + `no_proxy` CIDR, RFC 6455 WebSockets, and gzip/deflate/br/zstd decoding (1 GiB bomb cap).

### Windowing & Platform Isolation (`window/`, `desk/`, `cocoa/`, `user32/`)
- **Linux Native ([wayland.blood](window/wayland.blood), [window.blood](window/window.blood), [bus.blood](window/bus.blood), [pipewire.blood](window/pipewire.blood)):** Zero-dependency Wayland wire client (21 globals, fractional scaling, `text-input-v3` IME, CSD 8-strip subsurface shadows, zero-copy `through.blood` circular-buffer subsurfaces, `below.blood` YUV420 video underlays) + X11 wire client (9 extensions, MIT-SHM probe, XWayland PiP sidecar on Wayland, XDND v5, IBus/Fcitx D-Bus IME). Pure-Blood D-Bus client/server powering Secret Service keyring, notifications, MPRIS2, portals (`--files`, `--place`, `--share` native PipeWire + SPA PODs).
- **macOS & Windows Isolation ([desk/protocol.blood](desk/protocol.blood), [window/desk.blood](window/desk.blood)):** All windowing decisions stay in cross-platform `window/desk.blood`. **`cocoa/`** (`hemo --cocoa`) links only `libobjc`, `dlopen`s AppKit/Security/AVFoundation/ScreenCaptureKit, locks itself in Seatbelt (no network/exec/user-file access), renders triple-buffered `IOSurface`s on `CADisplayLink`, and passes private-browser FDs via `SCM_RIGHTS`. **`user32/`** (`hemo --user32`) links zero GUI DLLs (keeps page processes free of `user32.dll`), dynamically loads Win32/WinRT/COM, handles Per-Monitor V2 DPI, Snap Layouts, occlusion, RawInput, OLE DnD, SMTC, Toasts, `webauthn.dll`, Geolocator, GDI printing, and UIA.

### Self-Hosted Chrome (`ui/`) & Accessibility (`access/`)
- **`ui/` ([shell.blood](ui/shell.blood), [interface.blood](ui/interface.blood), [compose.blood](ui/compose.blood), [tools.blood](ui/tools.blood)):** Every window spawns a transparent trusted `about:interface` `--page` process rendering all chrome (top strip or collapsible vertical sidebar, favourites, pinned folders, isolated-jar **Spaces**, up to 4-pane **split views**, centered command palette, New Tab, Settings, Bookmarks bar, History, Downloads, Passwords/Passkeys, Find, custom date/color pickers, Print Preview) via `hemo.run("ui.*", ...)` / `hemo.on(...)`. `compose.blood` merges chrome + page rows with non-transparent span fast paths and forces alpha `0xFF` outside approved video/through holes. **DevTools** (`tools.blood`) injects lazily and reuses structured agent commands (`data: true`) with `textContent`-only insertion (Elements virtual tree + live CSS/box editor, Console REPL + `$0`, Network waterfall + JSON viewer).
- **`access/` ([access.blood](access/access.blood), [tree.blood](access/tree.blood), [mac.blood](access/mac.blood), [windows.blood](access/windows.blood)):** Dormant until a screen reader connects; merges chrome + page + nested iframe trees into one sanitized tree (`PAGE_STATES` stripped, reachability verified, 128 MiB cap). Cross-element `Flow` (`marks.blood`) backs both macOS `AXTextMarker` and Windows UIA `ITextRangeProvider`; Linux serves 13 AT-SPI2 interfaces / 91 roles directly over D-Bus; macOS implements `NSAccessibility` + VoiceOver rotor; Windows serves 18 hand-crafted COM UIA vtables (`FrameworkId = "Chrome"`).

### Persistence, Ad Blocker, Plugins & Hardware
- **Versioned Persistence ([profile.blood](profile.blood), [kept_tests.blood](kept_tests.blood), [past.blood](past.blood), [databases.blood](databases.blood)):** Nameless `bind.Pack` files carry explicit format headers and golden hex compatibility tests from v0.4.0+ in `kept_tests.blood`. IndexedDB uses an append-only WAL with crash-tail truncation safety and auto-compaction (200 MiB/origin, 1 GiB global). Cache API + OPFS share `caches/<owner>/` (512 MiB/origin, 4 GiB global). Passwords & passkeys use **ChaCha20-Poly1305** keyed by OS keyring (DPAPI on Windows) + **Argon2id** (19 MiB) PIN lockout (`logins.blood`, `own_keys.blood`). Plain-text bookmarks/spaces include Chrome/Firefox(`mozLz40`)/Safari/Arc (`arcs.blood`) importers.
- **Ad/Tracker Blocking ([quiet.blood](quiet.blood), [quiet_names.blood](quiet_names.blood), [quiet_scripts.blood](quiet_scripts.blood)):** Zero-allocation binary search over ~600 `LC_ALL=C`-sorted domains + path rules (user windows only; off for agents/WebDriver; first-party never blocked), with surrogate JS shims for `gpt.js`/`analytics.js`/`gtm.js` and empty ad-box collapsing.
- **Plugins ([plugin/plugins.blood](plugin/plugins.blood)):** `plugin.json` globs, `page.js` injection, and sandboxed `main.js` exposing `hemo.command` and `hemo.on('request', ...)` (fail-open on crash).
- **Audio, Camera, Screen, FIDO2 & Fonts:** 48 kHz adaptive mixer + mic capture over PulseAudio/AudioToolbox/WASAPI with pure-Blood **SIMD FFT + GCC-PHAT + 12-partition Kalman AEC + noise suppression** (`sound/echo.blood`); V4L2 / MediaFoundation / `hemo --sense` cameras; PipeWire / ScreenCaptureKit screen share; sandboxed Linux USB **CTAP2/U2F** security keys (`fido/`, `cbor.blood`); opt-in non-persisted geolocation; system Hunspell spellcheck; parallel-cached OpenType system fonts (`system_fonts.blood`).

---

## 8. Agent-First Interface & WebDriver/BiDi

### CLI Daemon, `hemo mcp` & Snapshots (`agent/`)
- **Modes ([cli.blood](agent/cli.blood), [session.blood](agent/session.blood), [script.blood](agent/script.blood)):** `--once` (in-process), default persistent `--serve` daemon (30 min idle exit, `--session NAME`), `--window` (shared user tab), `--behind` (hidden agent tabs in user browser, `--as-user` for consented user jar), `then` command chaining with output deduplication. **`hemo mcp`** ([mcp.blood](agent/mcp.blood)) exposes just **4 compact tools** (`open`, `do`, `look`, `eval`) to save context tokens.
- **Snapshots & diffs ([snapshot.blood](engine/page/snapshot.blood), [telling.blood](agent/telling.blood)):** Walks composed tree collapsing tables/cards/lists into `row:`/`item:` lines, quotes spoofed page text containing control prefixes or `eN` tokens, strips bidi/control chars, assigns **3-layer stable `eN` refs** (DOM identity → LCS anchor → unique semantic signature, with auto-retry on `web.GONE`), and computes LCS `+`/`-`/`~` diffs, `meanwhile:` transient states, previously-seen landmark/dialog collapsing, and cross-page return diffs.
- **Diagnostics & real input ([audit.blood](engine/page/audit.blood), [styles.blood](engine/page/styles.blood), [act.blood](engine/web/script/act.blood)):** `audit` runs 12 layout/a11y/WCAG checks (occlusions, overlaps, sticky bars, overflow, stretched canvas, contrast, target size, zoom); `styles` explains cascade winners, `(lost)` decls, and transitive `--vars`; all actions synthesize real pointer/touch/keyboard/drag events and settle automatically (up to 5s).

### Shared-Tab & Behind-Window Security ([joins.blood](agent/joins.blood), [behind.blood](agent/behind.blood))
- Normal windows set `Options.only_opens = true`, rejecting arbitrary commands unless framed as `--window` (1 tab, 31 page-only commands) or `--behind` (max 8 agents × 16 tabs).
- **Origin scoping:** Consent is bound to `(tab, eTLD+1, agent)` and re-checked on every RPC, snapshot, network log, and download; redirects to another site blind the agent and clear notes. Cross-site iframes block `eval`/`html`/`styles`/console/network/downloads. Declining silences popups (`is_hushed`).
- **Input yielding & activation stripping:** Actions pause until 1s after user input; `Page.touched` is cleared so agents cannot trigger popups, clipboard reads, file pickers, fullscreen, pointer lock, printing, external protocol handlers, TLS overrides, or password/card autofill.
- **Redaction & jar isolation:** Passwords always mask as `***`; user-typed inputs carry `BY_HAND` and redact as `(filled in by the user)` (matching network request/WS bodies redacted too). Behind-agent cookie/storage/SW jars (`!is_ours(user)`) stay **strictly in memory** and vanish when the agent exits.

### WebDriver Classic, BiDi & Virtual Authenticators (`driver/`)
- **Launchers ([front.blood](driver/front.blood)):** `hemo driver [PORT]` (Selenium/WebdriverIO HTTP + BiDi upgrade) and `hemo --remote-debugging-port=PORT` (Playwright/Puppeteer BiDi WS). Rejects non-localhost `Host` and browser `Origin`/`Sec-Fetch-Site`; spawns one isolated `hemo --driver` child per session.
- **Classic ([routes.blood](driver/routes.blood)):** 70 routes / 65 verbs (sessions, navigation, windows/frames/shadow roots, 5 locators, elements, Actions API, prompts, screenshots, PDF print).
- **BiDi ([bidi.blood](driver/bidi.blood), [shapes.blood](driver/shapes.blood)):** RFC 6455 WS, 139 CDDL validation shapes, concurrent tasks, 24 events, covering `session`, `browsingContext`, `script` (sandboxes + preload + channels), `input`, `network` (intercepts/data collectors/extra headers/cache), `storage`, `emulation` (UA/locale/TZ/touch/offline/screen/30 media features/geo), `permissions`, and `browser` (`userContexts`).
- **Virtual Authenticators ([authenticators.blood](driver/authenticators.blood)):** All 8 W3C WebAuthn endpoints (`ctap1/u2f`, `ctap2`, `ctap2_1`), real ES256/EdDSA keygen & assertion signing, PKCS#8 import/export.

---

## 9. Live Installation, Build & Verification Results

Environment: `Linux x86_64` (kernel `7.4.0-6-cachyos`), `clang 23.1.7`, `lld`, `glibc 2.44`.

| Step | Command / Action | Result |
|---|---|---|
| **1. Install Blood `0.0.25`** | Downloaded `blood-0.0.25-linux-x86_64.tar.gz`, verified SHA-256 `0c5e9087...17fd7e84`, extracted to `~/.blood/0.0.25`, symlinked `~/.local/bin/blood` | `blood 0.0.25 (store vintage #e480e909)`, `blood guide list` OK |
| **2. Fetch dependencies** | `blood pkg fetch` | `pkg: 7 verified dependencies` (13s) |
| **3. Check & unit tests** | `blood check` && `blood test engine/url` | `ok: check` (2m28s); `10 passed, 0 failed` (incl. fuzz test) |
| **4. Build binary** | `blood build hemo.main -o ./hemo` (no `--lto thin`) | `ok: built hemo.main -> ./hemo` (4m12s, **30 MB**) |
| **5. Version & git status** | `./hemo --version && git status --short` | `hemo 0.6.1`, clean working tree (`/hemo` is gitignored) |
| **6. Interactive JS test** | `./hemo --once open 'data:text/html,...' then click 'button "Click me"'` | Passed inside nested Linux seccomp-BPF `--page` sandbox; returned diff `- Ready` / `+ Clicked from JS!` |
| **7. Render & screenshot** | `./hemo --once --size 640x360 open 'data:text/html,...' then screenshot hemo-test.png` | Saved & visually verified (gradient, flexbox centering, crimson heading, typography) |

> [!TIP]
> In `data:text/html,...` URLs, encode CSS hex `#` as `%23` so the URL parser does not treat the rest of the document as a fragment.
---

## 10. Zero-Regression Testing Harness

A modular, offline-first, memory-safe testing harness lives under [harness/](harness/README.md) with entry point [harness/verify.py](harness/verify.py):

- **12 auto-discovered suites (`s01`–`s12`):** Blood lint monotonic ratchet (`s01_lint`), memory-capped chunked unit/integration tests (`s02_blood_unit`), `bind.Pack` persistence format & `// shortcut:` guard (`s03_kept_guard`), live Linux E2E incl. `Xvfb` & TLS 1.3/1.2 (`s04_linux_e2e`), 6 low-RAM engine microbenchmarks gating `min_ns`/`allocs`/`heap_bytes`/`buffer_copies` (`s05_microbench`), binary/cold-start/memory/crawl-parity/JS-DOM perf (`s06_perf_memory`), `hemo mcp` token & recall budgets (`s07_agent_mcp`), ECMAScript/Wasm 3.0/html5lib/WPT conformance (`s08_conformance`), WebDriver Classic+BiDi capability passlist (`s09_driver_compat`), bundled-font visual reftests & PNG goldens (`s10_visual_reftest`), sequential ASan/UBSan/Guard/TSan + 5 VM `std.Tape` & 3 native `(seed: u64)` fuzzers (`s11_sanitizers_fuzz`), and a 12-site replay/adblock corpus (`s12_replay_corpus`).
- **Monotonic baselines:** Stored under `harness/baselines/` (`lint.json`, `microbench.json`, `perf_memory.json`, `agent_mcp.json`, `conformance.json`, `driver_compat.json`, `visual_goldens.json` + PNGs, `replay_corpus.json`). Passing `--ratchet` promotes strict improvements only when zero regressions occur.
- **Fault-injection self-tests & findings:** Run `python3 harness/verify.py --self-test` to validate the harness gates (11/11), and pass `--write-bugs` to regenerate deduplicated findings in [Bugs.md](Bugs.md).
- **Memory-safe defaults:** All `blood` runs default to `BLOOD_JOBS=1 BLOOD_THREADS=2` inside `systemd-run --user --scope -p MemoryMax=5G`, skipping heavy `page.Page.new()` / `with_lab` chunks unless `MemAvailable >= 12 GiB` or `--include-heavy` is passed.
