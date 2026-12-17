# Callbacks, FuncRef

Callbacks in C usually have the following two forms:

- Takes both a function pointer and callback data;
- Or takes an function pointer only.

## Function pointer with callback data.

These wrappers assume C calls the trampoline synchronously and never stores
the borrowed closure. If C retains callback data, keep an owned reference
until the callback is unregistered. See [ownership and memory](ownership-and-memory.md).

**C library signature:**

```c
void register_callback(void (*callback)(void*), void *data);
```

**MoonBit wrapper:**

```moonbit
#borrow(closure)
extern "c" fn register_callback_ffi(
  call_closure : FuncRef[(() -> Unit) -> Unit],
  closure : () -> Unit
) = "register_callback"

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

**Example with parameters:**

```moonbit
// C signature: void process_items(int (*callback)(void*, int), void *data);
#borrow(closure)
extern "c" fn process_items_ffi(
  call_closure : FuncRef[((Int32) -> Int32, Int32) -> Int32],
  closure : (Int32) -> Int32
) = "process_items"

pub fn process_items(callback : (Int32) -> Int32) -> Unit {
  process_items_ffi(fn(f, x) { f(x) }, callback)
}
```

## Function pointer only

For callback API that accepts only a function pointer, use `FuncRef[(...) ->
ReturnType]` instead of closures.

**C side:**

```c
void (*signal(int sig, void (*func)(int)))(int);
```

**MoonBit side:**

```moonbit
pub extern "c" fn signal(
  signal : Int32,
  callback : FuncRef[(Int32) -> Unit]
) -> FuncRef[(Int32) -> Unit] = "moonbit_signal"
```

Use `FuncRef` for plain function references; use the closure-as-callback pattern
when the callback needs captured state.
