---
name: moonbit-c-binding
description: Guide for writing MoonBit bindings to C libraries using native FFI. Use when adding extern "c" declarations, writing C stubs with moonbit.h, configuring native-stub and link.native in moon.pkg, choosing #borrow/#owned ownership annotations, designing callback trampolines, wrapping C pointers with external objects and finalizers, converting strings across FFI, or validating bindings with AddressSanitizer.
---

# MoonBit C Binding Guide

Step-by-step workflow for binding any C library to MoonBit using native FFI.

## Type Mapping

Map C types to MoonBit types before writing any declarations.

| C Type | MoonBit Type | Notes |
|---|---|---|
| `int`, `int32_t` | `Int32` | 32-bit signed |
| `uint32_t` | `UInt32` | 32-bit unsigned |
| `int64_t` | `Int64` | 64-bit signed |
| `uint64_t` | `UInt64` | 64-bit unsigned |
| `float` | `Float` | 32-bit float |
| `double` | `Double` | 64-bit float |
| `bool` | `Bool` | **ABI is `int32_t` (4 bytes), not C99 `_Bool` (1 byte)** — requires a C stub |
| `uint8_t`, `char` | `Byte` | Single byte |
| `void` | `Unit` | Return type only |
| `void *` (opaque, GC-managed) | `pub type Handle` (opaque) | External object with finalizer |
| `void *` (opaque, C-managed) | `#external` + `pub type Handle` | No GC tracking; C manages lifetime |
| `const uint8_t *`, `uint8_t *` | `Bytes` or `FixedArray[Byte]` | Use `#borrow` if C doesn't store it |
| `const char *` (UTF-8 string) | `Bytes` | Null-terminated by runtime; encode `String` via `@utf8.encode` |
| `struct *` (small, no cleanup) | `struct Foo(Bytes)` | Value-as-Bytes pattern |
| `struct *` (needs cleanup) | `type Foo` (opaque) | External object with finalizer |
| `int` (enum/flags) | `UInt32`, `Int32`, or constant `enum` | `enum Foo { A = 0; B = 1; C = 10 }` maps to `int32_t` |
| callback function pointer | `FuncRef[...]` or closure | See @references/callbacks.md |
| output `int *` | `Ref[Int32]` | Borrow the Ref |

## Workflow

Follow these 4 phases in order.

### Phase 1: Project Setup

Use `moon.mod` and `moon.pkg` for native compilation. For a project with legacy
JSON manifests, run `moon fmt` and review the migration before building.

**Module configuration (`moon.mod`):** Set `preferred_target = "native"` so that `moon build`, `moon test`, and `moon run` default to the native backend:

```moonbit
name = "username/bindings"
preferred_target = "native"
```

**Package configuration (`moon.pkg`):**

```moonbit
pkgtype(kind: "library")
supported_targets = "native"

options(
  "native-stub": ["stub.c"],
  link: {
    "native": {
      "stub-cc-flags": "-DMY_LIB_STATIC",
    },
  },
)
```

**Key fields:**

| Field | Purpose |
|---|---|
| `pkgtype(kind: "library")` | Declare the package kind explicitly when configuring `link`. |
| `supported_targets = "native"` | Top-level declaration for native-only C binding packages (skipped cleanly on other targets; multi-target downstream packages can import it under `#cfg(target="native")`) |
| `"native-stub"` | Inside `options(...)`. C source files to compile; must be in the same directory as `moon.pkg`. |
| `targets` | Inside `options(...)`. Gate individual `.mbt` files (e.g. `"ffi.mbt": ["native"]`) when the same package also provides non-native backends. |
| `link: { "native": { "cc-flags": ... } }` | Inside `options(...)`. Flags for compiling MoonBit-generated C and for the final link step. |
| `link: { "native": { "stub-cc-flags": ... } }` | Inside `options(...)`. Flags for compiling `native-stub` files only. Put include paths (`-I`) and macros (`-D`) needed by the stubs here. |
| `link: { "native": { "cc-link-flags": ... } }` | Inside `options(...)`. Flags for the final link step only, such as library paths (`-L`) and libraries (`-l`). |

**Exporting MoonBit functions to C (reverse direction):** Declare top-level `pkgtype(kind: "foreign_library")` in `moon.pkg` and mark exported functions with `#export_name("c_symbol")` (the C host calls `moonbit_init()` once before invoking exports).

> **Portability:** Setting `cc` disables TCC for debug builds. The flag examples above use GCC/Clang syntax. Use the corresponding MSVC options when building with `cl.exe`.

**Including library sources:** All files in `"native-stub"` must be in the same directory as `moon.pkg`. For inclusion strategies (flattening, header-only, system library linking), see @references/including-c-sources.md.

### Phase 2: FFI Layer

Write extern declarations and C stubs together. Keep externs private; expose safe wrappers in Phase 3. Both `extern "c"` and `extern "C"` are valid — choose one casing and be consistent (e.g., match `extern "js"` if also targeting JS).

**Critical — `Bool` ABI mismatch with C `bool`:**

MoonBit `Bool` is `int32_t` (4 bytes) in the C ABI, whereas C99 `bool`/`_Bool` is 1 byte. **Never directly bind a C function that accepts or returns `bool` using MoonBit `Bool`.** Always interpose a C stub that converts via `int32_t`:

```c
// stub.c — widen C bool (1 byte) to int32_t (4 bytes), and narrow on input
MOONBIT_FFI_EXPORT
int32_t moonbit_is_ready(void) {
  return (int32_t)lib_is_ready();
}

MOONBIT_FFI_EXPORT
void moonbit_set_enabled(void *handle, int32_t enabled) {
  lib_set_enabled(handle, enabled != 0);
}
```

```mbt nocheck
///|
extern "c" fn is_ready() -> Bool = "moonbit_is_ready"

///|
#borrow(handle)
extern "c" fn set_enabled(handle : Handle, enabled : Bool) = "moonbit_set_enabled"
```

**External object pattern** (C handle with cleanup, GC-managed):

```mbt nocheck
// ffi.mbt

///|
pub type Parser  // opaque type backed by external object

///|
extern "c" fn ts_parser_new() -> Parser = "moonbit_ts_parser_new"

///|
#borrow(parser)
extern "c" fn ts_parser_language(parser : Parser) -> Language = "moonbit_ts_parser_language"
```

```c
// stub.c
#include "tree_sitter/api.h"
#include <moonbit.h>

typedef struct { TSParser *parser; } MoonBitTSParser;

static void moonbit_ts_parser_destroy(void *ptr) {
  ts_parser_delete(((MoonBitTSParser *)ptr)->parser);
  // Do NOT free ptr -- GC manages the container
}

MOONBIT_FFI_EXPORT
MoonBitTSParser *moonbit_ts_parser_new(void) {
  MoonBitTSParser *p = (MoonBitTSParser *)moonbit_make_external_object(
    moonbit_ts_parser_destroy, sizeof(MoonBitTSParser)
  );
  p->parser = ts_parser_new();
  return p;
}
```

**`#external` annotation pattern** (C pointer, C-managed lifetime):

When C fully manages the pointer's lifetime (no GC cleanup needed), annotate the type with `#external`. The pointer is passed as raw `void*` without reference counting:

```mbt nocheck
///|
#external
pub type RawPtr  // void*, not GC-tracked

///|
extern "c" fn raw_create() -> RawPtr = "lib_create"

///|
extern "c" fn raw_destroy(ptr : RawPtr) = "lib_destroy"
```

`#external` is an annotation (like `#borrow` and `#owned`) — it goes on its own line before the `type` declaration, not on the same line.

No C stub wrapper or `moonbit_make_external_object` is needed — the MoonBit extern calls the C function directly. Use this when the C API has explicit create/destroy functions and you want manual lifetime control, or for **independently valid** borrowed pointers (such as static/global C objects) that MoonBit must not free.

> **Owner-dependent borrowed pointers (`transfer="none"`):** If a C getter returns a borrowed pointer whose lifetime depends on a GC-managed parent object, do **not** expose a bare `#external` pointer — the generated native code may `decref` and destroy the parent immediately after the getter returns, leaving the child dangling. Either wrap the borrowed pointer together with the owner (`struct Child { owner : Parent; raw : RawChild }`) so MoonBit keeps the owner alive, or copy/retain the child on the C side.

**Ownership annotations:**

| Annotation | When to use |
|---|---|
| `#borrow(param)` | C only reads during the call, does not store a reference |
| `#owned(param)` | Ownership transfers to C; C must `moonbit_decref` when done |

Rules:

- Annotate every GC-managed parameter as `#borrow` or `#owned`.
- If unsure whether C stores a reference, annotate `#owned(param)` and pair it with `moonbit_decref`.
- Use `Ref[T]` with `#borrow` for output parameters where C writes a value back.

For detailed ownership semantics, see @references/ownership-and-memory.md.

**String conversion across FFI:**

MoonBit `String` is UTF-16, while `Bytes` is null-terminated by the native runtime and can be passed directly as `const char *`. Always convert with `moonbitlang/core/encoding/utf8` — **never** pass `String::to_bytes()` to C (it produces UTF-16LE, which truncates at the first ASCII NUL byte):

```mbt nocheck
// In moon.pkg: import { "moonbitlang/core/encoding/utf8" }

// MoonBit String -> C const char *
///|
#borrow(handle, name)
extern "c" fn moonbit_set_name(handle : Handle, name : Bytes) = "moonbit_set_name"

///|
pub fn set_name(handle : Handle, name : String) -> Unit {
  moonbit_set_name(handle, @utf8.encode(name))
}

// C const char * -> MoonBit String
///|
#borrow(handle)
extern "c" fn moonbit_get_name(handle : Handle) -> Bytes = "moonbit_get_name"

///|
pub fn get_name(handle : Handle) -> String {
  @utf8.decode_lossy(moonbit_get_name(handle))
}
```

> If the C API accepts an explicit length, pass `Moonbit_array_length(name)` instead of relying on NUL termination so embedded `\u0000` bytes are not truncated; for NUL-terminated APIs handling untrusted input, reject strings containing `\u0000` before calling C.

```c
// C side: return a C string as MoonBit Bytes
#include <string.h>
#include <moonbit.h>

MOONBIT_FFI_EXPORT
moonbit_bytes_t moonbit_get_name(void *handle) {
  const char *str = lib_get_name(handle);
  if (!str) {
    return moonbit_make_bytes(0, 0);
  }
  int32_t len = (int32_t)strlen(str);
  moonbit_bytes_t bytes = moonbit_make_bytes(len, 0);
  memcpy(bytes, str, (size_t)len);
  return bytes;  // if str was malloc'd, free(str) before returning
}
```

**Value-as-Bytes pattern** (small struct, no cleanup):

Only use this for plain-data structs without inner heap pointers (`Bytes` has no finalizer; use an external object for structs that own heap resources).

```c
MOONBIT_FFI_EXPORT
void *moonbit_settings_new(void) {
  return moonbit_make_bytes(sizeof(settings_t), 0);
}
```

```mbt nocheck
///|
struct Settings(Bytes)  // backed by GC-managed Bytes, no finalizer
```

**Nullable external object returns:**

MoonBit's C ABI does **not** map C `NULL` to `T?` for GC-managed external objects — declaring `extern "c" fn ... -> Foo?` and returning `NULL` from C crashes at runtime (SIGSEGV reading the object header). Instead:

- For GC-managed external objects, use a `#borrow` `Ref[T]` output parameter plus a status code:

```c
MOONBIT_FFI_EXPORT
int32_t moonbit_foo_new(MoonBitFoo **out) {
  MoonBitFoo *f = /* construct or NULL */;
  if (!f) return -1;
  moonbit_decref(*out);  // release placeholder before overwriting Ref[Foo]
  *out = f;
  return 0;
}
```

```mbt nocheck
///|
#borrow(out)
extern "c" fn moonbit_foo_new(out : Ref[Foo]) -> Int32 = "moonbit_foo_new"

///|
pub fn Foo::create() -> Foo? {
  let out = Ref(moonbit_foo_placeholder())  // valid-but-empty Foo
  if moonbit_foo_new(out) == 0 { Some(out.val) } else { None }
}
```

- For `#external` C-managed raw pointers, check `ptr == NULL` via a tiny C helper (`is_null`) and wrap into `Option` (or expose `is_null()` directly).

**`moonbit.h` core API:**

| API | Purpose |
|---|---|
| `moonbit_make_external_object(finalizer, size)` | GC-tracked object with cleanup finalizer |
| `moonbit_make_bytes(len, init)` | GC-managed byte array (MoonBit `Bytes`) |
| `moonbit_incref(ptr)` | Prevent GC collection of C-held object |
| `moonbit_decref(ptr)` | Release C's reference (pair with incref) |
| `Moonbit_array_length(arr)` | Length of GC-managed array or Bytes |
| `MOONBIT_FFI_EXPORT` | Required macro on all exported functions |
| `moonbit_init()` | Initialize MoonBit runtime when embedding a `foreign_library` in C |

For the full API, read `$MOON_HOME/include/moonbit.h` (default `MOON_HOME` is `~/.moon`).

### Phase 3: MoonBit API

Build safe public wrappers over the private externs:

```mbt nocheck
///|
pub fn Parser::new() -> Parser {
  ts_parser_new()
}

///|
pub fn Parser::set_language(self : Parser, language : Language) -> Bool {
  ts_parser_set_language(self, language)
}

///|
pub fn result_from_status(status : Int32) -> Unit raise {
  if status < 0 {
    raise MyLibError(status)
  }
}
```

For callback patterns (`FuncRef`, closures, trampolines), see @references/callbacks.md.

### Phase 4: Testing

```bash
moon test --target native -v
```

Run with AddressSanitizer using a `MOON_CC` wrapper, `MOONBIT_ALLOCATOR=system`, `--release`, and an isolated `--target-dir`:

```bash
MOON_CC=/tmp/asan-cc MOON_AR="$(which ar)" \
MOONBIT_ALLOCATOR=system \
ASAN_OPTIONS="detect_leaks=1:fast_unwind_on_malloc=0" \
moon test --target native --release -v --target-dir _build-asan
```

See @references/asan-validation.md for the `/tmp/asan-cc` wrapper, macOS Homebrew LLVM setup, leak suppressions, and Windows instructions.

## References

@references/ownership-and-memory.md
@references/callbacks.md
@references/including-c-sources.md
@references/asan-validation.md
