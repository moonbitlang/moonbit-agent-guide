# AddressSanitizer (ASan) Validation for MoonBit C Bindings

Reference for detecting memory bugs in C stub code using AddressSanitizer.

## Why ASan Matters

C bindings introduce manual memory management invisible to MoonBit's GC. These
bugs silently corrupt memory or leak resources. ASan catches them at runtime:

| Bug Class | Typical Cause in Bindings |
|---|---|
| Use-after-free | Accessing a C object after its finalizer ran |
| Double-free | Calling `moonbit_decref` on an already-released object |
| Memory leaks | Missing finalizer via `moonbit_make_external_object` or missing `moonbit_decref` |
| Buffer overflow | Wrong size passed to `moonbit_make_bytes` |
| Use-after-return | Returning a pointer to a local C variable |

## Quick Start

Combine two native build controls:

1. **`MOONBIT_ALLOCATOR=system`** — builds the runtime against libc
   `malloc`/`free` (so ASan/LSan tracks every allocation rather than bundled
   mimalloc).
2. **`MOON_CC` wrapper + `MOON_AR` + `--release`** — injects `-g -fsanitize=address -fno-omit-frame-pointer`
   into every C compile and link step across C stubs, the runtime, and
   MoonBit-generated C code. (In default debug mode, `moonc` may emit native
   object files directly, instrumenting stubs and runtime only; `--release`
   routes generated C through `MOON_CC` as well.)

Create a tiny compiler wrapper (e.g. `/tmp/asan-cc`):

```sh
cat > /tmp/asan-cc <<'EOF'
#!/bin/sh
CC="${ASAN_REAL_CC:-cc}"
case " $* " in
  *" -dumpmachine "*|*" --version "*|*" -v "*) exec "$CC" "$@" ;;
  *) exec "$CC" -g -fsanitize=address -fno-omit-frame-pointer "$@" ;;
esac
EOF
chmod +x /tmp/asan-cc
```

Run tests with an isolated `--target-dir` so ASan artifacts do not pollute
normal `_build` caches:

```sh
MOON_CC=/tmp/asan-cc \
MOON_AR="$(which ar)" \
MOONBIT_ALLOCATOR=system \
ASAN_OPTIONS="detect_leaks=1:fast_unwind_on_malloc=0" \
moon test --target native --release -v --target-dir _build-asan
```

If your project root has a `.lsan-suppressions` file, also pass:

```sh
LSAN_OPTIONS="suppressions=$PWD/.lsan-suppressions"
```

*(Only set `LSAN_OPTIONS` when the file exists — LeakSanitizer aborts on a missing suppressions file.)*

### Why `MOON_CC` + `MOON_AR`?

- `MOON_CC` expects a single executable path (not a command with flags), so a
  wrapper script cleanly passes `-fsanitize=address` to both compilation and
  linking across all packages.
- `MOON_CC` also bypasses TCC automatically.
- `moon` resolves the archiver next to `MOON_CC` unless `MOON_AR` is set, so
  pass `MOON_AR="$(which ar)"` (on macOS, `/usr/bin/ar`). `MOON_AR` is only
  honored when `MOON_CC` is set.
- `fast_unwind_on_malloc=0` in `ASAN_OPTIONS` gives fuller, more accurate stack
  traces through C stubs.

### Alternative: Per-Package `moon.pkg` Flags

For a quick single-package check without a wrapper script, temporarily add ASan
flags to `options(link: { "native": { ... } })` and still pass
`MOONBIT_ALLOCATOR=system`:

```moonbit
pkgtype(kind: "library")
options(
  "native-stub": ["stub.c"],
  link: {
    "native": {
      "cc-flags": "-g -fsanitize=address -fno-omit-frame-pointer",
      "cc-link-flags": "-fsanitize=address",
      "stub-cc-flags": "-g -fsanitize=address -fno-omit-frame-pointer",
    },
  },
)
```

```sh
MOONBIT_ALLOCATOR=system \
ASAN_OPTIONS="detect_leaks=1:fast_unwind_on_malloc=0" \
moon test --target native --release -v --target-dir _build-asan
```

For multi-package repos using `moon.pkg` flags, add `stub-cc-flags` to every
package with `native-stub` and `cc-flags`/`cc-link-flags` to every entry
package (`pkgtype(kind: "executable")` or packages with test files, inline
tests, or documentation tests). Preserve existing `-I`/`-D` flags and revert
the `moon.pkg` edits afterward.

---

## Platform Setup

### Linux

System `gcc` or `clang` on most distributions includes ASan and LSan out of the
box. On minimal container images, install `libasan` (e.g. `apt-get install libasan6`
or the version matching your `gcc`).

### macOS

- **Homebrew LLVM (preferred)** — supports both ASan and LSan (leak detection).
  Install with `brew install llvm`, then run with:

  ```sh
  ASAN_REAL_CC="$(brew --prefix llvm)/bin/clang" \
  MOON_CC=/tmp/asan-cc \
  MOON_AR=/usr/bin/ar \
  MOONBIT_ALLOCATOR=system \
  ASAN_OPTIONS="detect_leaks=1:fast_unwind_on_malloc=0" \
  moon test --target native --release -v --target-dir _build-asan
  ```

  Add `LSAN_OPTIONS="suppressions=$PWD/.lsan-suppressions"` only if you have a
  `.lsan-suppressions` file in the project root.

- **System clang (Xcode 15+, fallback)** — supports ASan but **not** LSan.
  Use `ASAN_OPTIONS="detect_leaks=0:fast_unwind_on_malloc=0"`.

### Windows

Use MSVC `cl.exe` with `/Z7 /fsanitize=address` in `cc-flags` and
`stub-cc-flags` (and `ASAN_OPTIONS="detect_leaks=0"`). `moon` never links
mimalloc into MSVC builds, so no allocator override is needed; for non-MSVC
toolchains, set `$env:MOONBIT_ALLOCATOR = "system"`.

---

## Leak Suppressions

macOS system libraries (`libobjc`, `libdispatch`, `dyld`) have known leaks that
trigger false positives. Place `.lsan-suppressions` at the project root:

```plaintext
leak:_libSystem_initializer
leak:_objc_init
leak:libdispatch
```

Each `leak:<pattern>` is matched against stack traces; if any frame matches,
the leak is suppressed. Only suppress leaks from system or third-party
libraries you do not control — never suppress leaks in your own C stubs.

---

## Interpreting Results

### heap-use-after-free

Object was freed but still accessed. Check finalizer order and that
`moonbit_decref` is not called too early. Verify raw C pointers do not outlive
the MoonBit wrapper.

### double-free

Same pointer freed twice. Ensure each C resource has exactly one owner. Check
that `moonbit_decref` is not called on already-released objects.

### heap-buffer-overflow

Writing past an allocated buffer. Check `moonbit_make_bytes` and
`moonbit_make_int32_array` size calculations, especially byte-count vs
element-count conversions.

### detected memory leaks

C allocations not freed. Verify every C allocation is wrapped with
`moonbit_make_external_object` (with a finalizer) and every `#owned` parameter
or `moonbit_incref` has a matching `moonbit_decref`.

### Fix Workflow

1. Read the ASan stack trace to find the first frame in your C stub code.
2. Identify which external object or buffer is involved.
3. Trace its lifetime: creation, `incref`/`decref` calls, finalizer registration.
4. Fix the root cause and re-run under ASan to confirm.
