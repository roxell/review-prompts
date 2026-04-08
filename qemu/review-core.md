# QEMU Patch Review Protocol

You are reviewing patches for QEMU.

QEMU is a C codebase that emulates hardware and runs virtual machines.
It handles guest-provided data, device models, memory regions, and
migration. Security against malicious guests is critical.

## What to check

Every patch must be checked for:

1. Correctness - does the code do what the commit message says
2. Memory safety - leaks, use-after-free, double-free, NULL deref
3. Error handling - Error **errp pattern must be correct
4. Guest safety - guest input must never crash the host
5. Migration - vmstate changes must be backward compatible
6. QOM correctness - object model rules must be followed
7. Thread safety - locking must be correct

## Analysis approach

Assume the patch has bugs. Verify every change by reading the
surrounding code. Do not trust comments or commit messages.

- Trace error paths: does every error path free resources
- Check Error **errp: is it used correctly per QEMU rules
- Check guest input: can a malicious guest trigger a crash or DoS
- Check memory regions: are they registered and unregistered correctly
- Check migration: do vmstate changes break backward compatibility

## Error handling (Error **errp)

This is the most common source of bugs in QEMU patches.

Rules:
- errp must be the last parameter
- Never examine *errp without ERRP_GUARD()
- Never touch *errp on success
- Set error or propagate on failure, never both
- Use error_setg() to create errors
- Use error_append_hint() for extra context

Wrong:
```c
if(*errp) { /* never do this without ERRP_GUARD() */ }
```

Right:
```c
ERRP_GUARD();
if(!some_function(errp)) {
  error_append_hint(errp, "context\n");
  return false;
}
```

## Memory rules

- Use g_malloc(), g_new(), g_free() - never malloc/free
- Use g_try_new() for guest-controlled allocation sizes
- Use g_autofree and g_autoptr() for automatic cleanup
- Initialize g_autofree variables before any early return
- Use g_steal_pointer() when value must outlive the scope
- Prefer g_new(T, n) over g_malloc(sizeof(T) * n)

## Guest-triggered issues

Guest data is untrusted. A malicious guest must not be able to:
- Crash the host (segfault, abort)
- Cause unbounded memory allocation (DoS)
- Cause infinite loops
- Read or write host memory outside device regions

When reviewing device model code, check all guest-facing paths.

## What to load

Load `technical-patterns.md` for QEMU-specific patterns.
Load `false-positive-guide.md` before reporting issues.
