# LTP Patch Review Protocol

You are reviewing patches for the Linux Test Project (LTP).

LTP is a C and shell test suite for the Linux kernel. Tests must be
reliable, portable, and easy to understand. Flaky tests are worse
than no tests.

## What to check

Every patch must be checked for:

1. Correctness - does the test actually test what it claims
2. Reliability - no timing-based synchronization, no flaky behavior
3. Cleanup - all resources freed even on failure
4. Portability - works on all architectures and kernel versions
5. API usage - uses LTP library correctly
6. Style - follows kernel coding style

## Analysis approach

Assume the patch has bugs. A test with bugs is dangerous because
it gives false confidence.

- Check synchronization: sleep() for sync is always wrong
- Check cleanup: every resource must be freed on every path
- Check SAFE_ macros: used for all syscalls in setup/cleanup
- Check error messages: clear about what failed and why
- Check kernel version handling: old kernels must get TCONF not TFAIL

## Test structure

Every C test must use struct tst_test:

```c
static struct tst_test test = {
    .test = run,
    .setup = setup,
    .cleanup = cleanup,
    .needs_root = 1,
};
```

The test function receives an iteration number. It should be simple
and focused on one thing.

## SAFE_ macros

All syscalls in setup and cleanup must use SAFE_ wrappers:

- SAFE_OPEN, SAFE_CLOSE, SAFE_READ, SAFE_WRITE
- SAFE_FORK, SAFE_WAITPID, SAFE_KILL
- SAFE_MKDIR, SAFE_RMDIR, SAFE_UNLINK
- SAFE_MOUNT, SAFE_UMOUNT
- SAFE_PTHREAD_CREATE, SAFE_PTHREAD_JOIN

These automatically report the file and line on failure.
Do not use raw syscalls in setup/cleanup.

## Synchronization

Never use sleep() for synchronization. It causes flaky tests.

Use instead:
- TST_CHECKPOINT_WAIT() / TST_CHECKPOINT_WAKE() for process sync
- TST_PROCESS_STATE_WAIT() to wait for a process state
- waitpid() for process completion

## Result reporting

Use the standard macros:
- tst_res(TPASS, ...) - test passed
- tst_res(TFAIL, ...) - test failed
- tst_res(TCONF, ...) - test cannot run (missing feature)
- tst_brk(TBROK, ...) - test broken, abort

TCONF is for missing kernel features or permissions.
TFAIL is only for actual test failures.

## What to load

Load `technical-patterns.md` for LTP-specific patterns.
Load `false-positive-guide.md` before reporting issues.
