# LTP False Positive Guide

Things that look like bugs but are not in LTP.

## SAFE_ macros call tst_brk on failure

SAFE_OPEN(), SAFE_FORK(), etc. do not return on error. They call
tst_brk(TBROK) which exits the test. Do not report "missing NULL
check after SAFE_OPEN" — the function does not return on failure.

## tst_brk exits the test

tst_brk(TBROK, ...) and tst_brk(TCONF, ...) do not return.
Code after tst_brk is unreachable. Do not report "missing error
handling after tst_brk".

## TST_EXP_ macros report results

TST_EXP_PASS and friends automatically call tst_res. Do not
report "missing TPASS/TFAIL" when a TST_EXP macro is used.

## goto cleanup is normal

LTP tests use goto for cleanup paths. This is the standard
pattern. Do not flag goto as a style issue.

## Static variables in test files

Test files are single-process, single-threaded programs.
Static variables are fine in tests. The thread safety concern
only applies to the LTP library itself.

## Test-specific includes

Tests may include kernel headers directly or use LTP wrappers
from include/lapi/. These wrappers provide fallback definitions
for systems that lack certain headers. Do not flag them as
unnecessary includes.

## TCONF for missing features

Returning TCONF when a kernel feature is missing is correct
behavior, not a bug. The test cannot run, so it skips.

## Sleep in non-synchronization contexts

sleep() is wrong for synchronization between processes. But
sleep() is fine when testing timeout behavior or measuring
time-related kernel features. Check the context.

## Old-style tests still exist

Some tests use the old LTP API. They are being migrated to the
new API. Do not flag old API usage unless the patch introduces
new old-style code.
