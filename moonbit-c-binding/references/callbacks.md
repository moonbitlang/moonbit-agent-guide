# Callbacks, FuncRef

Callbacks in C usually have the following two forms:

- Takes both a function pointer and callback data;
- Or takes a function pointer only.

## Function pointer with callback data

Use a `FuncRef` trampoline on the MoonBit side. These wrappers assume C calls
the trampoline synchronously and never stores the borrowed closure. See
[ownership and memory](ownership-and-memory.md).

**C library signature:**

```c
void register_callback(void (*callback)(void*), void *data);
```

**MoonBit wrapper:**

```mbt nocheck
///|
#borrow(closure)  // use #owned(closure) if C stores the callback beyond this call (and decref on unregister)
extern "c" fn register_callback_ffi(
  call_closure : FuncRef[(() -> Unit) -> Unit],
  closure : () -> Unit,
) = "register_callback"

///|
pub fn register_callback(callback : () -> Unit) -> Unit {
  register_callback_ffi(fn(f) { f() }, callback)
}
```

**How it works:**

- The first parameter is a closed function (no captured variables) that takes a
  closure and invokes it
- The second parameter is the actual closure you want to pass
- The C function calls your closed function with the data parameter, which
  effectively performs partial application
- Match the argument order and calling convention of the C callback.
- Use `#borrow(closure)` when C only invokes the callback synchronously during
  the call; use `#owned(closure)` when C stores the callback for later
  invocation and call `moonbit_decref(data)` when unregistering/destroying it.

**Example with parameters:**

```mbt nocheck
// C signature: void process_items(int (*callback)(void*, int), void *data);
///|
#borrow(closure)
extern "c" fn process_items_ffi(
  call_closure : FuncRef[((Int32) -> Int32, Int32) -> Int32],
  closure : (Int32) -> Int32,
) = "process_items"

///|
pub fn process_items(callback : (Int32) -> Int32) -> Unit {
  process_items_ffi(fn(f, x) { f(x) }, callback)
}
```

> Function parameter lists in types always require parentheses: write `(Int32) -> Int32`, not `Int32 -> Int32`.

## Function pointer only

For callback APIs that accept only a function pointer, use `FuncRef[(...) ->
ReturnType]` instead of closures.

**C side:**

```c
#include <moonbit.h>
#include <signal.h>

MOONBIT_FFI_EXPORT
void (*moonbit_signal(int sig, void (*func)(int)))(int) {
  return signal(sig, func);
}
```

**MoonBit side:**

```mbt nocheck
///|
extern "c" fn moonbit_signal(
  signal : Int32,
  callback : FuncRef[(Int32) -> Unit],
) -> FuncRef[(Int32) -> Unit] = "moonbit_signal"

///|
pub fn signal(
  sig : Int32,
  callback : FuncRef[(Int32) -> Unit],
) -> FuncRef[(Int32) -> Unit] {
  moonbit_signal(sig, callback)
}
```

Use `FuncRef` for plain function references; use the closure-as-callback pattern
when the callback needs captured state.
