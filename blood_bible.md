# The Blood `0.0.25` & Hemoglobin Bible

A complete, offline-grounded reference for writing, reading, debugging, and testing **Blood `0.0.25`** inside **Hemoglobin** (this repository). Everything below is distilled directly from the installed `v0.0.25` toolchain's official docs (`blood guide *`, `~/.blood/0.0.25/share/skill/SKILL.md`, `~/.blood/0.0.25/share/skill/references/language.md`, `~/.blood/0.0.25/share/skill/references/errors.md`, `~/.blood/0.0.25/share/skill/references/traps.md`, `~/.blood/0.0.25/share/skill/std.sig`), [AGENTS.md](AGENTS.md), and verified Hemoglobin source.

> [!WARNING]
> **Pre-alpha language:** Blood makes no backward-compatibility guarantees before 1.0. Upstream `dev` docs on GitHub can drift ahead of Hemoglobin's pinned **`0.0.25`** ([workspace.blood](workspace.blood)). Always treat the installed `~/.blood/0.0.25/` toolchain and its built-in `blood guide` / `blood show` / `blood map` output as the primary source of truth.
>
> **Unaudited crypto/TLS:** `std.crypto`, BLAKE3 in `std.hash`, `pkg/bls`, `pkg/jwt`, `pkg/kzg`, `pkg/merkle`, `pkg/secp256k1`, `pkg/tls`, `pkg/tls/io`, and `pkg/http/tls` are pre-alpha and unaudited.

---

## 1. Mental Model & The 5 Core Laws

Blood is a self-hosted systems language compiling through LLVM/Clang (`x86-64-v3` default on x86-64, `apple-m1` on Apple Silicon; optional `wasm32-*`). Its compiler uses a **definition-addressed incremental store** (`~/.cache/blood/v1/ws/...`): changing one function rechecks only what depends on it, and `blood test` skips tests whose reachable definitions did not change.

| # | Core Law | Rule in One Line |
|---|---|---|
| 1 | **Ownership** | Zero GC, zero hidden refcounting, no `'a` lifetimes. Params **borrow** unless marked `mut`/`move` (repeat at call sites). `let` is **mutable by default** (no `let mut`). |
| 2 | **Lengths** | Write `s.len()`, `v.len()`, `m.len()` (method, not `.len` field; `std.sys.Stat.len` is a struct field exception). |
| 3 | **Failures** | `fn f(x: T) -> U needs { S } fails { E }`. Return type precedes `needs`/`fails`. Propagate with `?`, default with `??`, handle with `try { .. } catch { .. }`. Tests infer `fails`. |
| 4 | **Effects** | All outside access is explicit in `needs { S }` and supplied at roots (`main`, `test`) with `provide { L } { .. }`. `std.os.Libc` is **not** inside `std.sys.Host`. |
| 5 | **Syntax** | Dot paths (never `::`), no `import`, `@derive(Copy)`, `continue(..)` (not `recur`), `pub`/`priv`, `.Some(x)`/`.None`, `if x is .Some(v)`, `"$x ${e}"`, `//`/`///` comments only, no trailing `;`. |

---

## 2. Complete Syntax Reference

### 2.1 Prefer → Avoid Quick Sheet

| Write this | Never write | Why |
|---|---|---|
| `pub` for exports, `priv` for hidden | bare new helpers | Bare items are currently public (flipping later); `unwired_export` lints bare test-only helpers |
| `@derive(Copy)` / `linear struct` | `copy struct` | Bitwise copy is a derive; `linear` is a keyword |
| `let i: u64 = 0`; `i += 1` | `let mut i: u64 = 0` | `let` is mutable by default; `let mut` fails `old_syntax` |
| `loop (i: u64 = 0) { ... continue(i + 1) }` | `recur(i + 1)` | Stateful loops pass next state to `continue(...)` |
| `provide { std.mem.Arena } { .. }` | `region { .. }` | `region` is a reserved legacy keyword |
| `s.len()`, `v.len()`, `m.len()` | `s.len` | Method form everywhere except struct fields like `Stat.len` |
| `.Some(x)`, `.None`, `.Ok(x)`, `.Err(e)` | bare `Some(x)`, `Option.Some { value: x }` | Bare enum expressions fail `unbound_name`; Rule P′ puts single named fields at slot 0 |
| `if x is .Some(v)`, `let .Some(v) = x else { return }` | 2-arm `match` → `bool` | Pattern tests bind inline |
| `f(mut x)`, `f(move x)` | `f(x)` for `mut`/`move` | Call-site mode required (dot-call receiver `mut` is automatic) |
| `fn f(x: T) -> U needs { S } fails { E }` | `needs`/`fails` before `-> U` | Return type always comes first |
| `std.u64.MAX`, `fail .BadInput` | `u64::MAX`, `fail MyErr.BadInput` | Dot paths only; `fail .Var` infers unique `fails` variant |
| `'\n'`, `x + 1`, `[]`, `Map.new()` | `10u8`, `Vec.new<T>()`, `b'x'`, `[:]` | Omit inferred types/suffixes; no byte-char `b'x'` |
| `x.to_u64()`, `"hi $name (${u.age + 1})"`, `s.push(t)` | `x as u64`, `"$u.age"`, `s + t` | No `as` cast, no string `+`, `"$u.age"` interpolates `u` then `.age` |
| `xs.filter { x => x.ok }`, `A -> B`, `ensures { r => r > 0 }` | `\|x\|`, `\|A\| -> B`, `ensures \|r\|` | Canonical `v0.0.17+` brace closures & arrow types |
| `v.get_view(i)`, `m.get_view(k)`, `v.get_cloned(i)` | `v.get(i)?` when absence is normal | `get` clones and fails `NotFound`; `get_view` borrows |
| `std.sys.Stdio.write_out(s)?`, `pub fn main() -> u8` | `std.os.print`, `std.os.exit(1)` | `std.os.*` requires `Libc`/FFI; return `u8` exit status |
| `std.os.args()[0]` | `std.os.args()[1]` | Index 0 is the first **user** arg, not the program name |
| `dbg(expr)` | ad-hoc prints | Prints `file:line` to stderr, returns value; stripped in release; banned in external deps (`dbg_in_external`) |
| `f() catch { E { .. } => v }`, `f() ?? v` | `catch { _ => () }` | Avoid silently swallowing errors (`SilentCatch`/`EmptyCatchSwallow`) |
| `std.os.target() is .Linux` | `std.os.target_os() == 0u8` | Enables compile-time dead-OS pruning (`prune_target_blocks`) |

### 2.2 Files, Namespaces, Comments & Visibility
- **No `import` statements.** `namespace a.b` applies until the next `namespace` or EOF. Only `@prelude` items resolve bare (`Vec`, `Box`, `Option`, `Result`, `Map`, `Set`, `Ordering`, `NotFound`, `Eq`, `Copy`, `Storable`, `Shared`, `Mutex`, `Atomic`). Everything else uses dot paths (`std.sys.Fs`, `page.Page`).
- **Comments:** `//` and `///` doc comments only. **`/* */` is refused** (`syntax_error`).
- **Semicolons:** Omitted; one statement per line. Empty block is `{}` (evaluates to `()`).
- **Naming:** `UpperCamel` for types, variants, traits, services, layers; `snake_case` for files, functions, fields; `kebab-case` for app folders/packages; `*_tests.blood` for tests.
- **Reserved keywords** (escape as `r#name` if needed as identifiers/fields): `test`, `region`, `view`, `move`, `mut`, `scope`, `fork`, `provide`, `recur`.
- **Visibility rules (crucial gotcha!):**
  - `pub`: exported outside the package.
  - `priv fn helper(...)` (free function): visible inside its own file **and** by bare short name in sibling files of the **same package and namespace**.
  - `priv fn Type.method(...)` (companion/method): visible **only in its own file**, even for `x.method()` in a sibling file of the same namespace!
  - `priv` struct field: readable across namespaces in the declaring package, but construction, struct updates, destructuring patterns, writes, and `mut` borrows are restricted to the type's home namespace (same package).
  - `linear struct` / `linear enum`: **sealed whole** (even if all fields are `pub`) — only the declaring package + exact stored namespace + same trust realm may construct or destructure them. Expose `pub` constructors and consuming functions.
  - Each package may declare `p.helper` **once** (no duplicates across files, even with different visibility).

### 2.3 Literals, Strings, Bytes & Operators
- **Integers & floats:** `u8..u64`, `i8..i64`, `f16`, `f32`, `f64` (no `usize`, no implicit FMA). Underscores allowed (`16_777_216`).
- **Char literals:** `'a'`, `'\n'`, `'\0'`, `'\''`, `'\\'` are ASCII code points (`<= 127`) typed by their slot (`let c: u8 = ','`). Bind before calling methods (`let gap: u8 = '?' - ' '`, not `('?' - ' ').to_u64()`).
- **Strings (`str`, UTF-8, 24 B, ≤23 B inline SSO):**
  - Interpolation: `"$name"`, `"${user.name}"`, `"${a}y"`, `"${r#if}"` (bare keywords/`$_` refused). Escape literal dollar with `$$` (`\$` is NOT an escape).
  - Raw strings: `r"..."`, `r#"..."#` (no escapes or interpolation).
  - Block strings: `"""` followed by newline (strips closing line's indentation, **still interpolates**).
  - C strings: `c"..."` (static NUL-terminated `std.ffi.CStr`).
  - Byte-array literals: `b"AB\x00"` has fixed type `[u8; 3]` (`$` is literal byte; auto-borrows to `[u8]` or fills `Vec<u8>`).
- **No `as` casts — `.to_*()` semantics:**
  - Int → int: **unchecked, never traps**; narrowing keeps low bits, widening extends by **source** signedness (`x.to_i8().to_i32()` sign-extends; `x.to_u8().to_i32()` zero-extends). Clamp signed values before unsigned conversion: `std.num.max(n, 0).to_u64()`.
  - Float → int: truncates toward zero and **saturates** (`NaN -> 0`, `±Inf`/out-of-range clamps; explicit `to_i32_sat()` / `to_u32_sat()` exist on `f32`/`f64`).
- **Checked arithmetic (ON in both dev and release!):**
  - `+`, `-`, `*`, unary `-`, `/`, `%`, `<<`, `>>` trap on overflow/div0/`MIN / -1`/`shift >= width`.
  - Per-op variants: `checked_add`/`checked_div` (fail), `wrapping_add` (wrap).
  - Per-fn annotation: `@overflow(wrap)` wraps `+ - *` unary `-` and masks shift counts (still traps `/ 0` and `MIN / -1`).
  - Non-trapping bit ops (`std/bits.blood`): `rotate_left(n)`, `rotate_right(n)` (reduces `n` mod width), `reverse_bits()`, `swap_bytes()` (unsigned only).
- **Operator precedence (tightest → loosest):** `-x !x ~x` → `* / %` → `+ -` → `<< >>` → `&` → `^` → `|` → `< <= > >=` → `== !=` → `is` → `&&` → `||` → `??` (right-assoc) → `=` (right-assoc).
  - Implicit unsigned widening applies **only** to comparisons (`i < x` for `u32`/`u64`) and shift counts with unsigned LHS (`x >> i`).
  - Compound assignment: `+= -= *= /= %= |= &= ^= <<= >>=`.
  - Line-continuation trap: `-x` or `|x|` flush against an operand starts a new statement; add a space (`- x`, `| x`).

### 2.4 Structs, Enums, Refinements & Contracts
```blood
namespace shop.cart

pub struct Row {
    pub n: u64
    tag: str = ""            // field default
}
let a = Row { n: 5 }
let b = Row { n: 6, ..a }    // struct update (moves non-Copy fields from a)
let tag = "ok"
let c = Row { n: 7, tag }    // field shorthand

// Trailing labeled args populate one struct parameter (labels never name params!):
// list("ab", offset: 5)  ==  list("ab", .{ offset: 5 })

@derive(Copy, Eq, Ord, Hash, Show)
pub enum Status {
    Open
    Pt(u64, u64)             // positional (Rule P): .Pt(3, 4)
    Paid { at: u64 }         // single named field (Rule P'): .Paid(ts) or .Paid { at: ts }
    Note { tag: str, score: u64 } // multi-field: braced .Note { tag: "ok", score: 1 }
}

// Companion method (first param is type -> dot-call `r.bump()` supplies `mut` automatically):
pub fn Row.bump(mut r: Row) { r.n += 1 }
```
- **Recursive types:** Enums can recurse directly (uniquely owned headerless heap cells, stackless `.clone()`). Structs **cannot** contain themselves inline (even inside `Option`) — break cycles with `Vec<T>` or `Box<T>` (8 B single-owner heap handle: `Box.new`, `.get()`, `.view()`, `.set()`, `.take()`).
- **Refinement types:** `type Percent = u64 where self <= 100`. Unsigned literals/guarded paths prove statically; otherwise `Percent(n)` traps and `Percent.check(n)` returns `Option<Percent>`.
- **Runtime contracts (free fns only):** `requires cond` (traps `RequiresViolation` blaming caller) and `ensures { r => cond }` (traps `EnsuresViolation` blaming callee; skipped on `fail`). Pure total `bool` clauses; also feeds bounds prover/optimizer.
- **Layout attributes:** `@repr(C)`, `@repr(transparent)`, `@repr(uN|iN)`, `@repr(C, uN|iN)`, `@align(N)`, `size_of<T>()`, `align_of<T>()`, `simd<T, N>`.

### 2.5 Control Flow & Pattern Matching
- `if`, `match`, and `loop` are expressions. `break val` returns a value; bare `break`/`return` yield `()`.
- **Patterns:** `match` must be exhaustive; `|` joins alternatives; `Row { a, .. }` skips named fields; **no positional `..`** (`Pt(a, ..)` refused — write `Pt(a, _)`); no range or slice patterns; `match`/`catch` **guards must be pure read-only** (no assign, mut, move, `defer`, `fail`, or `needs` calls → `invalid_pattern_guard`).
- **`is` caveats:** binds tighter than `??` (write `(a ?? .None) is .Some(_)`); takes **no tuples** (`match (a, b)` instead); keep `is` on left of `&&`; negated `||` cannot bind payloads; no `if mut ... is ...`; for `Option<linear T>`, `if expr is .Some(v)` moves fresh temporaries while named locals borrow unless `if move x is .Some(v)` (nested linear payloads need `match move x`).
- **`let ... else`:** `let .Some(v) = x else { return }` (`else` must diverge).
- **Loops & comprehensions:**
  ```blood
  for i in 0..n { ... }          // exclusive; 1..=n inclusive
  for x in xs { ... }            // borrow
  for x in mut xs { ... }        // mutate in place (do NOT mutate/pass `mut xs` inside!)
  for x in move xs { ... }       // consume Vec
  for i in 0..xs.len() { if xs[i] == k { break i } } else { 0 }
  let names = [e.name.clone() for e in entries if e.ok]
  while step() is .Some(v) { ... }
  loop (i: u64 = 0, acc: u64 = 0) {
      if i > n { break acc }
      continue(i + 1, acc + i)
  }
  ```
  - A `loop` with no `break`/`return` fails `infinite_loop_without_type` (use `while true { .. }` if it diverges).
  - **No guaranteed tail-call elimination** — use `loop` + `continue(...)` for unbounded dispatch.

### 2.6 Closures & Function Pointers (`v0.0.17+`)
- **Brace closures (second-class — capturing, passed directly to calls):**
  - Inline: `xs.filter { x => x.ok }`, `v.sort_by { a, b => b.n.cmp(a.n) }`.
  - Same-line trailing closure (drops `()` when binder present; newline breaks attachment): `v.row("tools", gap: 8.0) { v => v }`.
  - Zero-arg: `retry() { refresh() }` (trailing) or `{ => refresh() }` (argument). Bare `retry { refresh() }` is rejected (`{ ... }` is an eager block).
  - **Required parens in headers:** `if (xs.any { x => x > 0 }) { ... }` or `if xs.any({ x => x > 0 }) { ... }` (likewise `while`, `for`, `match`).
  - **Parameter modes:** unannotated `{ v => ... }` inherits `mut` from expected binder; `move` is always explicit; annotated `: T` is read-only unless `{ mut x: T => ... }` or `{ move x: T => ... }`.
  - **Explicit return type requires parens:** `{ (x: T) -> R => body }`, `{ () -> R => body }`. (`{ x -> R => ... }` and `{ (x, y) => ... }` are rejected.)
- **Closure types:** `A -> B` (single read borrow, right-associative), `() -> R`, `(A, B) -> R`, `((A, B)) -> R` (tuple param), `(mut T) -> R`, `(move T) -> R`. Clauses bind rightmost: `A -> B from { x } fails E`.
- **Stored function pointers:** `fn(T) -> R` — **cannot capture**, **cannot declare `needs` or `fails`**. (Call a field via `let run = job.run; run(2)`.)
- **Legacy syntax still accepted (avoid in new code):** `|x| ...`, `|T| -> R`, `(T) => R`, `ensures |r| cond`.

### 2.7 Generics, Traits & Derives
- **Implicit `Discard`:** Plain `<T>` on `fn`, `impl`, and `trait` requires `T: Discard`. Write `<T: ?Discard>` for linear types (`fn pass<T: ?Discard>(move x: T) -> T { x }`). Data headers (`struct`, `enum`) carry **no** implicit `Discard` (`<T: Discard>` opts in).
- **Operator traits:** Only `std.Eq` (`==`, `!=`) and `std.Ord` (`<`, `<=`, `>`, `>=`). Arithmetic is non-overloadable.
- **Structural traits (never manually `impl`'d; never `@derive(Clone)`):** `std.Clone` (`.clone()` is built in), `std.Copy` (only via `@derive(Copy)`), `std.Discard`, `std.Storable`, `std.Portable`, `std.Shareable`.
- **Not supported:** `dyn` trait objects, associated types, generic trait methods, blanket impls (`impl<T> Trait for T`), orphan impls. Use enums, monomorphized `<T: Trait>`, or `service`/`layer`.
- **Built-in derives:** `@derive(Copy, Eq, Ord, Hash, Show, Default, std.SoA, std.Draw, std.Json, bind.Pack, cli.Command, abi.C, abi.Metal)`. Note: **`@derive(Hash)` caps at 255 fields**.
- **Custom `@deriver`s:** Compile-time BIR-VM macros using `std.meta` + `quote { ... }` (used in Hemoglobin for `css.Held`, `css.Mix`, and `js.derive_builtins`).

---

## 3. Ownership, Views, Linear Types & Silent-Clone Audit

### 3.1 Storage & The 14 Ownership Rules
- `buf<T>` (`Vec`) = 24 B `{ ptr, len, cap }`; `Map` = 5 buffers + growth counter; `Box<T>` = 8 B; `str` = 24 B (**≤23 B inline SSO**). Only `Shared<T>`, `Channel<T>`/`Sink<T>`, and `std.sys.Waker` use atomic RC.
- **Key rules:**
  1. Direct arg-0 `mut` evaluates first (`v.push(v.len())`); other args reserve (`call_aliases`, `aliased_call_arguments`).
  2. `move s` invalidates `s` until reassigned (`use_after_move`). A single field may move out if refilled before whole-struct use.
  3. Loans end at the holder's **last use** (NLL-style). **FFI pitfall:** values drop right after last Blood use even while C still holds a raw pointer! Keep alive with `defer keep(v)` (`priv fn keep<T>(_v: T) {}`).
  4. A live view blocks writing its owning place (`live_view`); sibling struct fields stay writable.
  5. `rows[i].n = ..` writes in place; `let r = rows[i]` holds a view (`live_view`).
  6. Never `move` out of an index (`move_from_index`). Use `std.mem.take(mut x)`, `std.mem.replace(mut x, move v)`, `Vec.take(mut v, i)`, or `Vec.replace(mut v, i, move x)`.
  7. Returned views carry source origins; declare ceiling with `from { a, b }` (`view_escapes`).
  8. Arena slices cannot leave `provide { std.mem.Arena }` (`region_escape_return`).
  9. `Vec<view str>` works (`split_views`); `Vec<str>` always owns.
  10. `let tail: view str = s[a..b]` — **keep `: view str`!** Without the annotation, `s[a..b]` may synthesize an owned heap-allocated `str` (>23 B).
  11. `for x in vec` inside `defer { ... }` can trip `aliased_loop_source` if the enclosing scope mutates `vec` — use index loops `for i in 0..vec.len()` or `while (try vec.pop()).ok() is .Some(x)`.
  12. `match move x` consumes linear/owned payloads; copy `Copy` fields into `let`s before moving a struct.
  13. `mut` place may be empty between statements, must be full on exit (`mut_place_empty`).
  14. Bind owning `Vec` to a `let` before borrowing `.view_of()` across calls.

### 3.2 Linear Types
Must be consumed exactly once (`linear_not_consumed`): `std.os.Fd`, `DirFd`, `std.ReadMap`, `Task<T, E>`, `Mutex<T>`, `Shared<T>`, `Channel<T>`, `Sink<T>`, `std.r#test.TempDir`, `kv.KvDb`. Store linear values in `Vec.new_linear<T>()` (`push_linear`/`pop_linear`, `drain_with`).

### 3.3 Silent-Clone Audit Table (Avoid Hidden Allocations!)

| Clones / allocates | Use instead | Notes |
|---|---|---|
| `Vec.append_cloned(mut v, more)` | `Vec.append_move(mut v, move more)` / `append_copy` | `append_move` steals in O(1) when `v` is empty |
| `Vec.slice(v, a, b)` | `v.view_of()[a..b]` / `v.slice_mut(a, b)` | `[T]` has no `.slice()` method; range-index it |
| `v.get(i)` | `v.get_view(i)` (`Option<view T>`) or `v[i]` | `std.buf.get` borrows/traps; `Vec.get` clones |
| `v.find(pred)` / `v.filter(keep)` | `v.find_index(pred)` / `v.retain(keep)` | `find`/`filter` clone elements |
| `Map.get`, `get_str`, `lookup*` | `m.get_view(k)`, `m.get_view_str(k)` | Returns `Option<view V>` (no `get_view_bytes` yet) |
| `Map.keys/values/entries` | `keys_view()`, `values_view()`, `for_each`, `into_entries()` | `into_entries` consumes `move m` |
| `OrderedMap.get`, `*_at` | `get_view(k)`, `key_view_at(i)`, `value_view_at(i)` | All defaults clone `K`/`V` |
| `Set.items()` | `s.items_view()` / `s.for_each` | `items_view` borrows `[T]` |
| `std.json.Value.get/at` | `Value.get_view`/`at_view` or `std.json.Cursor` | `Value.get` clones whole subtree |
| `b.to_str()?.clone()` | `b.to_str()?` | `to_str()` already returns an owned `str` |
| `v.remove(0)` in loop | `std.VecDeque.pop_front` or `reverse()` + `pop()` | Avoids O(n²) shifts (`remove_front_in_loop`) |
| `m.contains(k.clone())` | `m.contains(k)` | `contains*`/`remove`/`shift_remove` borrow keys |
| `v[last]` then `let _ = try v.pop()` | `v.truncate(last)` | Infallible, keeps capacity |

---

## 4. Effects, Capabilities & Error Handling

### 4.1 Services, Layers & `provide`
```blood
pub service Greeter default Greeter.Plain { fn greet(name: str) -> str }
pub layer Greeter.Plain: Greeter { fn greet(name: str) -> str { "hi $name" } }
pub bundle Quiet = { std.sys.Clock.Fixed, Greeter.Plain }
```
- **Single-service layers** are written bare: `provide { std.sys.Clock.Fixed } { .. }` (use `S = L` only to disambiguate).
- **One `provide { ... }` block** topologically sorts distinct-service deps, drops stateful layers LIFO, and stacks same-service wrapping layers (`layer S.Wrap: S needs { S }`) **left-to-right** above the base (`provide { S.Live, S.Auth, S.Log }` puts `S.Log` closest to the body).
- **Forwarding layers:** trailing `..` delegates omitted non-`priv` ops of one non-foreign Blood service in `needs` to the outer `S`.
- **Stateful layers:** take `view`/`move` params (`mut` → `layer_captures_borrow`), may declare `fails`, bind ordered `let` steps, and register single direct non-generic `defer`/`errdefer` calls (`errdefer` cannot fail). Untaken `Shared`/`Mutex` fields get auto-release; `Channel`/`Sink`/other linear state needs explicit `defer`.
- **`std.sys.Host`** lazily charges per-member caps (Fs, Clock, Process, Net, Unix, Dns, Poll, Signals, Env, Stdio, Tty, Random, TlsRoots). **Does NOT include** `std.os.Libc` or `std.tasks.*`.
- **Default-layer auto-wiring** applies only to public, non-generic, parameterless `main` in a root package whose default layer is stateless, infallible, parameterless, and within the package `caps` ceiling.

### 4.2 Packages, `caps` & `Grant`
- Vocabulary: `.Fs .Net .Process .Env .Stdio .Tty .Clock .Random .Db .Scheduler` (or `[]` for none; omitted allows all).
- Downloaded deps default to **zero caps and zero FFI**. Direct deps require `Dep { caps: [...], allow_ffi: true }`; transitive deps require root `Grant { via: ["direct", "transitive"], caps: [...] }` in `workspace.blood`.
- **Subtle rule:** `caps: []` bounds what a package may `provide` and what its `main` may `need` — it does **not** forbid a library fn from declaring `needs { std.sys.Env }` if a caller passes it! Hemoglobin achieves true purity in `engine/` by having **both** `caps: []` **and** zero `needs { ... }`.

### 4.3 Error Handling (`fails`, `?`, `??`, `try`/`catch`, `defer`)
- `fails { E1, E2 }`: types must be structs/enums satisfying `Discard` (never `str`).
- `fail .Variant` / `fail Err { .. }`.
- `?`: on `Result<T, E>` returns `.Err(e)` if fn returns matching `Result`, else raises `e`; on `Option<T>` works only if fn returns `Option<U>`.
- `??`: right-associative fallback on failure or `.None`.
- `try expr` / `try { .. }` (without `catch`) converts a single failure type to `Result<T, E>`.
- `try { .. } catch { E { .. } => v, _ => ? }`: exhaustive; `|` joins patterns even across error types. A final bare `e =>` can print `"$e"` if only 1 error type remains; if multiple remain, `e` can only be re-raised (`fail e`).
- `defer`: runs LIFO on fallthrough, `return`, `?`, `fail`, `break`, `continue` — **skipped on traps**! `errdefer` runs only on failure and cannot fail. Jumping/using `?` out of a `defer` action fails `jump_out_of_defer`.
- Uncaught failures in `main` print `blood failure:` and exit **`1`**. Traps abort and exit **`101`**.

---

## 5. Everyday Standard Library & First-Party `pkg/*`

- **`str` / `std.text`:** `.len()`, `.byte(i)`, `.is_empty()`, `.starts_with`, `.ends_with`, `.contains`, `.find(n)`/`find_from` (`fails { NotFound }`), `mut .push(str)`, `.trim()` (returns owned!), `.split`, `.lines`, `.replace`, `.chars()` (`for c: u32`), `.is_char_boundary(i)`, `.floor_char_boundary(i)`, `from_utf8` / `from_utf8_slice` (`fails { Malformed }`), `from_utf8_lossy`, `show<T: Show>`, `join`.
  - **Pure-test taint trap:** `str.clear()` calls `std.rt.str_clear`, demoting `Pure` tests to uncacheable `HostEffectful`. Use a fresh `let s: str = ""` (zero heap ≤23 B) or reuse `std.bytes.Bytes` (`.clear()` sets `len = 0`).
- **`std.bytes.Bytes` / `Reader` / `Writer`:** `Bytes.{new, with_capacity, zeroed, from_vec, into_vec, into_str}`, `push_{byte, bytes, str, u64, i64, u16/24/32/64_{le,be}}`, `put_*`, `view_of()`, `view_range(a, b)`, `slice_mut(a, b)`, `consume(n)`, `truncate(n)`, `validate_utf8` (SIMD, zero alloc), `next_line(src, mut at)`. `Reader.new(src)` is `Copy` zero-alloc. `[u8]` supports `std.bytes.*` dot-calls directly (e.g. `d.find_byte(0, d.len(), '\n')`).
- **`bind.Pack`:** Canonical unsigned varints for `u16/u32/u64` (rejects overlong); **ZigZag** for `i8..i64` (`-1` = `0x01`). `v.pack(mut out)`, `bind.reader(b)?`, `bind.Pack.unpack(b, mut r)?`, `bind.finished(b, r)?`.
- **Collections (prelude unless noted):** `Vec<T>`, `std.VecDeque<T>`, `Map<K, V>` (keeps insertion order until `.remove`; `.shift_remove` preserves order), `std.OrderedMap<K, V>` (keeps order on `.remove`), `Set<T>`.
  - **HashDoS warning:** `Map`, `Set`, and `OrderedMap` are **unseeded**! Use `std.SecureMap<K, V>` (SipHash-1-3) for untrusted keys.
- **`std.num`:** `parse_u64`/`parse_i64` (`fails { Malformed, Overflow }`), `parse_f64`, `min`, `max`, `clamp`.
- **`std.json`:** `@derive(std.Json)` (`encode`/`decode`), zero-alloc streaming `Cursor.new(bytes)` (`.field(k)?`, `.next_elem()?`, `.as_str_raw()` zero-copy, `.as_str()` unescaped owned).
- **`std.path`:** `join`, `parent`, `normalize`, `relative`, `resolve` (needs `Fs`), `OsPath`.
- **`std.sys.*`:** `Fs` (`read_text`, `read`, `write`, `write_atomic`, `read_into`, `list`, `exists`, `make_dir_all`, `open`, `close`, `mmap_ro_os`/`mmap_ro_fd`, `mmap_shm_ro_fd`), `Stdio`, `Env`, `Process`, `Net` (use `send_from`, not `send`, on non-blocking sockets!), `Poll` (epoll/kqueue/WSAPoll), `Uring`, `Clock`, `Random`.
- **Compression in `std`:** Gzip, Deflate, and Zstandard are in `std.compress`; Brotli/LZ4/Snappy/XZ/Zip/Tar are in `pkg/`.
- **Useful first-party `pkg/*` (pinned to toolchain tag with `source: .Blood`):** `brotli`, `http`, `http.tls`, `tls`, `tls.io`, `html`, `image`, `schedule`, `verify`, `regex`, `cbor`, `pdf`, `svg`, `csv`, `toml`, `yaml`, `xml`, `md`, `bsqlite`, `sql`, `pg`, `kv`, `grpc`, `mcp`, `ui`, `tui`, `terminal`, `abi`, `objc`, `binfmt`, `math`, `time`, `decimal`, `cache`, `trie`, `graph`, `sketch`, `uint`, `walk`, `watch`. Check exact list with `blood guide packages`.

---

## 6. Concurrency, FFI & Performance

### 6.1 Concurrency (`std.tasks`, `std.sync`)
- Needs `std.tasks.Tasks`; roots provide `std.tasks.PoolTasks` (OS threads; single-threaded inline on `wasm32`) or `Tasks.Deterministic` + `SimClock` (`blood test --engine vm` runs fibers in virtual time).
- **Structured scopes:** `scope { ... }` / `scope(max_concurrency = N)` joins all forked tasks on exit. `fork { expr }` returns linear `Task<T, E>` (`join`, `join_ok`, `cancel`). Combinators: `all`, `race`, `race_ok`, `with_timeout(d)`.
- **Data parallelism:** `par_map`, `par_for`, `par_map_dynamic(items, chunk, f)`, `par_for_chunks_mut(items, chunk, f)` (workers see only `shareable` services/`Mutex`/`Atomic`).
- **Sync primitives:**
  - `Atomic<T>` (inline `Portable + Shareable`, `Relaxed`/`Acquire`/`Release`/`AcqRel`/`SeqCst`; pad contended atomics with `CachePadded<T>` / `@align(128)`).
  - `Mutex<T>` (inline linear zero-heap lock; `.with { mut v => ... }`; failure unlocks; re-entry/poison traps).
  - `Shared<T>` (linear atomic-RC; call `x.share()` inside `fork`; `with_mutex` forwards `fails`; release with `release`/`release_mutex`/`release_mutex_with`/`try_unwrap_mutex`/`release_atomic`).
  - `Channel<T>` & `Sink<T>` (linear MPMC FIFO; `Channel.new(0)` unbounded; `close(ch)` borrows to wake waiters, `release`/`close_drain`/`into_vec` consume; close inputs before joining!).
  - `WaitFlag` (no-fd condition signal). `CancelSource` / `scope_token()` wakes sleeps, channels, and `Net`/`Unix` waits (`ECANCELED`).

### 6.2 FFI & Platform Gating
- Every C/Obj-C symbol requires `ffi: Ffi { symbols: [...] }` in `package.blood` (exact or trailing `*`; **`"@indirect"` is never matched by `*`**). External FFI deps need `allow_ffi: true` (and `allow_callbacks`).
- `extern service Name { fn op(p: T) -> R = "c_sym" }`:
  - `x: [T]` lowers to `(ptr, size_t)`; `@ptr x: [T]` / `@ptr x: Option<[T]>` lowers to flat `T *`.
  - Flat `@repr(C)` struct params: `s: S` → `const S *`, `mut s: S` → `S *`, `move s: S` → `S` by value.
  - `fails { std.os.Errno }` turns negative C returns into `Errno`.
  - Raw pointers (`std.ffi.Ptr`/`MutPtr` `from_raw`/`read`/`write`/arith) require `std.Unsafe`.
- `@export("f")` / `@c_fn("f", signal_safe: true)`: non-generic, no `fails`, use `Option<Ptr<T>>`/`Option<CStr>` if C may pass `NULL`.
- **Compile-time OS pruning:** Write `if std.os.target() is .MacOs { ... }` (NOT `std.os.macos()`) so the compiler eliminates other-OS foreign calls before emit.

### 6.3 Performance
- **Release builds keep overflow checks!** Use `--lto thin` (needs `ld.lld` on Linux), `--opt 3`, or `--pgo generate` → `use=...profdata`. `BLOOD_CPU=native|generic|<cpu>` (default `x86-64-v3`). `BLOOD_JOBS` tunes compiler workers; `BLOOD_THREADS` tunes `PoolTasks`.
- `@budget(max_steps:, max_heap_allocs:, max_buffer_copies:)` traps on excess — put `@budget(max_heap_allocs: 0)` on a **private test wrapper**, not a hot cross-unit leaf (disables auto-inlining).
- Split `@inline` fast paths from `@cold` slow paths (never put both on one fn).
- SIMD: `std.simd.*.load_slice`/`store_slice`. On `x86-64-v3`, prefer two `u8x32` with `boolx32.bitmask()` over `u8x64`.

---

## 7. Testing, Verification & CLI Reference

```blood
test "loads config" {
    provide { std.sys.MemFs, std.sys.Env.Test } {
        // MemFs starts empty; also Clock.{Fixed, Test}, Stdio.{Null, Capture, BrokenPipe, Full},
        // Random.Fixed, Fs.Empty, std.r#test.TempDir (linear: close(move t))
        assert load_config()? == "default"
    }
}

test "rt" (seed: u64, mut t: std.Tape) {    // VM-only fuzz + shrink + bt1_ replay token
    let n = t.pick(100)
    assert decode(encode(n)) == n
}
```
- Attributes: `@tag("slow")`, `@skip("why")`, `@timeout(ms: 500)`, `@target(os: "linux"|"macos"|"windows"|"wasm")`.
- `assertless_test` lint: name cross-file assertion helpers starting with `assert`, `expect`, `check`, or `verify`.
- `blood test` exits **`2`** when zero tests match! Non-test file targets run sibling `*_tests.blood` + 1-hop callers (`--all-reaching` widens past the 500-test cap).
- Property/model checking: `pkg/verify` (`verify.property`, `verify.compare`, `Model<S, A>`, mutation checks).

| Goal | Command |
|---|---|
| Fast inner loop | `blood test [TARGET] [-k TEXT] [--list] [--show-output] [--failed] [--release]` |
| Fuzz / replay / trace | `blood test [--seed S \| --seeds START:COUNT \| --fuzz N\|Ns \| --replay TOKEN \| --trace TEST]` |
| Finish gate | `blood check && blood lint [--fix [--dry-run]] [--dead]` |
| Inspect code & stdlib | `blood map [--sig \| --docs \| --deps \| --outline \| --kind fn\|type\|trait\|impl\|test] PATH\|GLOB` |
| Inspect one symbol | `blood show [--sig \| --docs \| --callers \| --expanded] SYM...` |
| Build / run | `blood build [ENTRY] [-o OUT] [--dev \| --release] [--opt N] [--lto thin] [--pgo ...] [--emit exe\|cdylib\|staticlib\|dylib\|ir] [--target TRIPLE]` |
| Perf & benchmarks | `blood profile ENTRY [--lines \| --alloc \| --heap-live \| --asm \| --static \| --prove \| --save/--compare]` / `blood bench` |
| Packages / versions | `blood pkg add\|remove\|update\|lock\|fetch\|why\|info` / `blood toolchain install\|list\|default\|use` / `blood update` |
| Automated upgrades | `blood rewrite --list` / `--to VER [--apply]` / `--pass NAME` |
| Offline guides | `blood guide [topic\|list]` (16 built-in topics) |
| Global flags | `--db DIR`, `--store-branch NAME`, `--json`, `--frozen`, `--read-only-store`, `--all-errors`, `--self-profile` |

### 7.1 Verified Blood `0.0.25` Testing & CLI Gotchas

- **`blood --json lint` exit codes & error shape:** Exits `1` whenever warnings or advice exist (returning `{"schema_version":1,"count":...,"errors":...,"warnings":...,"advice":...,"findings":[...]}`). On check-stage failure it exits `1` with `{"route":"query-v2","stage":"check","ok":false,"diagnostics":[...]}` and **no** `findings` key — always guard on `ok is false` or missing `findings` instead of relying on exit code alone.
- **`--timeout` restriction on `blood test`:** Rejected when combined with `--fuzz`, `--seeds`, `--seed`, `--replay`, or `--trace`.
- **Peak compiler RAM on `page.Page` / `with_lab` targets:** Blood `0.0.25`'s `dispatch` query stage can allocate ~10–12 GiB in a single process for tests reaching `page.Page.new()` or `with_lab`. On 15–16 GiB machines, bound runs with `BLOOD_JOBS=1 BLOOD_THREADS=2` and `systemd-run --user --scope -p MemoryMax=5G -p MemoryHigh=4096M -p MemorySwapMax=1G`, and run `with_lab` root test files individually rather than batched.
- **Blood VM (`--engine vm --fuzz`) limits:** Refuses host effects and large `buf_filled` materializers (such as `js.Vm.new()` and `wasm.Store.new()`). For those targets, write native `(seed: u64)` PRNG fuzzers and invoke them with `--engine native --seeds START:COUNT`.

---

## 8. Hemoglobin-Specific Blood Rules & Patterns

From [AGENTS.md](AGENTS.md) and codebase conventions:

1. **Zero-capability engine boundary:** [engine/package.blood](engine/package.blood) keeps `caps: []` and zero `needs { ... }`. Anything from outside (`fs`, `net`, `clock`, `random`, `clipboard`, `audio`, `camera`) goes through `page.In` / `page.Out` in [protocol.blood](engine/page/protocol.blood).
2. **Untrusted `page.Out` & no-trap invariants:** Browser process validates every `page.Out` as attacker-written (origins, CORS, cookies, permissions). Inside `engine/`, malformed HTML/CSS/JS/fonts/images/PDFs are normal — bound recursion/sizes and use checked access (`get_view`, `get`, `?`) rather than traps.
3. **Backward-compatible disk formats:** Persisted `bind.Pack` structs are nameless. Never add/reorder a field in an existing on-disk struct — introduce a new format number, read the old form as well, and add the old bytes to [kept_tests.blood](kept_tests.blood).
4. **Mutable state inside enums → indexed pools:** Enum payloads cannot be mutated in place. Hemoglobin uses `Copy` ID enums pointing into `Vec` / `js.Pool<T>` arenas (e.g., `js.Kind` in [object.blood](engine/js/object.blood), `dom.NodeId`, `dom.Control`).
5. **Dispatch without function pointers:** Because stored `fn(...)` pointers cannot capture or declare `fails`, Hemoglobin uses `Copy` enums + `match` (`web.Fn`, `js.Native`).
6. **`second_class_closure` 4,096-type checker workaround:** Functions that hold a whole `page.Page` local (e.g. `for a in mut pages`) **and** a closure can hit Blood's 4,096-type check limit — iterate by integer index there instead.
7. **`@derive(Hash)` 255-field limit:** `css.Style` ([style.blood](engine/css/style.blood)) stays under 255 fields by grouping related fields into sub-structs (`css.Caret`, `css.Scheme`, `css.Edges`) and interned side tables on `Css`.
8. **Custom BIR-VM `@deriver`s in Hemoglobin:**
   - `css.derive_held` ([apply.blood](engine/css/apply.blood#L790))
   - `css.derive_mix` ([mix.blood](engine/css/mix.blood#L7))
   - `js.derive_builtins` ([builtins.blood](engine/js/builtins.blood#L8))
9. **C pointer lifetimes & OS gating:** Keep values passed to C alive past the C call (e.g., `at_words` in [win32.blood](win32.blood), `defer keep(v)`). Gate OS-only calls with `if std.os.target() is .MacOs { .. }` (literal pattern).
10. **Standard Hemoglobin commands:**
    - Inner loop: `blood test engine/css`
    - Finish gate: `blood check && blood lint && blood test` (note CI skips `blood lint` and runs `blood test --timeout 90`)
    - Fast build (also works cleanly with `clang 23.1.7`): `blood build hemo.main -o ./hemo`
    - Release build: `blood build hemo.main --lto thin -o ./hemo` (on Linux needs `ld.lld`; `tools/pack.py` also adds PGO + linker flags)

---

## 9. Decoding Compiler Diagnostics & Runtime Traps

> [!TIP]
> **Fix the first error first!** `[lower] unsupported construct: callee_facts` is always a cascade caused by a callee that failed earlier.

| Category | Code / Symptom | Meaning & Immediate Fix |
|---|---|---|
| **Syntax** | `syntax_error` | No `/* */`, unparenthesized closure in `if`/`while`/`for`/`match` header, or unescaped keyword (`r#region`, `r#recur`) |
| **Syntax** | `old_syntax` | Retired form (`let mut`, `as` cast, etc.) — apply hint or check `blood rewrite --list` |
| **Syntax** | `unclosed_delimiter` / `unterminated_string` | Reported once at the opener |
| **Names** | `unbound_name` / `dot_call` | Missing qualifier (`Option.Some`/`.Some`), typo (check `did you mean`), or `priv fn Type.method` called from sibling file |
| **Names** | `duplicate_definition` | Same name declared twice in a package (even across files/visibility) |
| **Privacy** | `privacy_violation` / `sealed_field_read` / `sealed_field_write` | Accessing `priv` field or constructing/destructuring `linear` type outside home namespace |
| **Types** | `untyped_literal` | Add slot annotation (`let x: u64 = 5`) or suffix (`5u64`) |
| **Types** | `type_mismatch` / `type_argument` | Mismatched types, unproved `where` refinement (`Percent.check(n)`), or missing `<T>` / `<T: ?Discard>` |
| **Types** | `invalid_index_type` | Index with `u64` (or `u8`/`u16`/`u32`), never signed |
| **Types** | `derive_attr` / `invalid_copy` / `not_copyable` | Remove `Clone` from `@derive`, drop `Copy` if holding `str`/`Vec`/`buf`, or add `std.Clone` bound |
| **Ownership** | `use_after_move` / `moved_read_param` / `move_from_index` | Move once, take `move` param, `.clone()`, or use `std.mem.take`/`Vec.take` |
| **Ownership** | `live_view` / `view_escapes` / `region_escape_*` | Clone/bind before mutating, declare `from { p }`, or return owned value out of `Arena` |
| **Ownership** | `aliased_call_arguments` / `aliased_loop_source` / `call_aliases` | Compute conflicting arg into a local first; don't mutate looped `Vec` inside `for x in mut xs` / `defer` |
| **Ownership** | `linear_copy` / `linear_not_consumed` / `mut_place_empty` | Move linear values exactly once; refill moved `mut` fields on every exit |
| **Closures** | `second_class_closure` / `unsupported:closure` | Capturing `T -> R` cannot be stored/returned; non-capturing `fn(T) -> R` can; also watch Hemoglobin's 4,096-type limit |
| **Loops/Match** | `loop_arity_mismatch` / `loop_fallthrough` / `infinite_loop_without_type` | Match `continue(...)` state arity; every branch must `continue`/`break`; add `break`/`return` |
| **Loops/Match** | `non_exhaustive_match` / `invalid_pattern_guard` | Cover all arms; keep guards pure read-only |
| **Effects** | `service_wiring` / `missing_provider` / `ambiguous_provider` / `provider_cycle` | Add to `needs`, provide at root, resolve duplicate/cycle |
| **Effects** | `unhandled_failure` / `undeclared_failure` / `jump_out_of_defer` | Handle in `catch` or add to `fails`; no `?` jumping out of `defer` |
| **Traits** | `blanket_impl` / `orphan_impl` / `overlapping_impl` | No `impl<T> Trait for T`; impl in trait's or type's package; narrow disjoint `Self` |
| **Runtime (101)** | `bounds_check`, `integer_overflow`, `shift_out_of_bounds`, `division_by_zero`, `utf8_boundary`, `requires_violation`, `ensures_violation`, `assertion_failed`, `use_after_free`, `double_free`, `step/heap/buffer_copy_budget_exceeded` | Check `blood test --trace` or stack trace; `defer`s do **not** run on traps! |
| **Runtime (1)** | `blood failure: ...` | Uncaught typed `fail` reaching `main` |

---

## 10. Where to Look When Something Isn't in This Bible (6-Tier Ladder)

Always climb this ladder **offline-first** — never guess syntax on a pre-alpha language:

### Tier 1 — Built-in `blood guide` (exact `0.0.25` docs, instant)
```sh
blood guide list              # all 16 topics
blood guide <topic>           # overview, std, language, ownership, effects, bytes, packages,
                              # concurrency, testing, ui, perf, ffi, style, naming, traps, upgrading
```

### Tier 2 — Live Compiler Introspection (`std`, workspace, and fetched deps)
```sh
blood map --sig 'std.text.*'          # search signatures by glob
blood map --sig 'std.*gzip*'          # wildcard lookup
blood map --sig 'http.*'              # any added package
blood map --sig engine/css/apply.blood # file outline
blood show --docs std.mem.take        # signature + /// docs
blood show --callers page.Page        # reverse references
blood show --expanded css.Style       # view @derive-generated output
```

### Tier 3 — Installed Toolchain Reference Files (`~/.blood/0.0.25/share/`)
All pinned to the exact compiler version Hemoglobin runs:
- `~/.blood/0.0.25/share/skill/SKILL.md` — condensed cheat sheet + `std` card
- `~/.blood/0.0.25/share/skill/references/language.md` — full `0.0.25` language specification (511 lines)
- `~/.blood/0.0.25/share/skill/references/errors.md` — **every** checker error code in `compiler/ir/codes.blood` (116 lines)
- `~/.blood/0.0.25/share/skill/references/traps.md` — runtime traps, CLI JSON shapes, silent-clone audit, scanner edge cases (273 lines)
- `~/.blood/0.0.25/share/skill/std.sig` — **7,086 lines**, every public signature in `std/` (search with `rg -i 'WORD' ~/.blood/0.0.25/share/skill/std.sig`)
- `~/.blood/0.0.25/share/skill/pkg.sig` — **19,649 lines**, every public signature across all first-party `pkg/*` packages
- `~/.blood/0.0.25/share/skill/examples` — runnable, compiler-checked programs (`tour.blood`, `idioms.blood`, `bytes.blood`, `concurrency.blood`, `defer.blood`, `memfs.blood`, `kqueue_server.blood`, `byte_keys.blood`, `cli/`)
- `~/.blood/0.0.25/share/migrations/UPGRADE.md` & `~/.blood/0.0.25/share/migrations/api-diff.txt` — breaking changes when bumping `toolchain`

### Tier 4 — Let the Compiler Tell You
- **Typed holes:** write `?0: _` (or `?0: Type`) inside an expression and run `blood check FILE` — the `typed_hole` diagnostic prints the exact expected type and in-scope locals!
- **Machine-readable checks:** `blood --json check` returns sorted compact diagnostics; `blood check --all-errors` disables early truncation.
- **Idioms & autofixes:** `blood lint --fix --dry-run` shows safe automated cleanups; `blood rewrite --list` lists migration syntax passes.
- **Full CLI flags:** `blood --help-all` and `blood <verb> -h`.

### Tier 5 — Hemoglobin Itself (434k lines of real-world Blood)
When wondering how to implement a complex pattern in Blood (arena pools, FFI, SIMD, `@deriver`s, `bind.Pack`, `std.tasks` workers, `MemFs` tests), grep the repo:
- Ownership/FFI/platform patterns: [sandbox.blood](sandbox.blood), [seatbelt.blood](seatbelt.blood), [win32.blood](win32.blood), [appcontainer.blood](appcontainer.blood)
- Custom `@deriver`s: [apply.blood](engine/css/apply.blood#L790), [mix.blood](engine/css/mix.blood#L7), [builtins.blood](engine/js/builtins.blood#L8)
- Concurrency/IPC: [child.blood](child.blood), [browser.blood](browser.blood), [chores.blood](chores.blood)
- Golden `bind.Pack` versioning: [kept_tests.blood](kept_tests.blood)
- `MemFs`/`Env.Test` mock testing: `agent/behind_tests.blood`

### Tier 6 — Upstream Sources & Dependency Cache (Online / Source-Level)
- **Exact pinned version docs (`v0.0.25`):** `https://github.com/anomalyco/blood/tree/v0.0.25/docs` (and `std/` / `compiler/` at the same tag) — matches Hemoglobin's `workspace.blood`.
- **Latest `dev` docs (may include features newer than `0.0.25`!):** `https://github.com/anomalyco/blood/tree/dev/docs` (`compiler-workflow.md`, `invariants.md`, `blood-defaults.md`, `targets.md`).
- **Official site:** `https://blood-lang.org`
- **Fetched dependency sources on disk:** `~/.cache/blood/v1/pkgs/` (read-only verified checkouts for `brotli`, `html`, `http`, `image`, `schedule`, `tls`, `tls.io`).
