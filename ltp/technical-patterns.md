# LTP Technical Patterns

## Code style

LTP follows the Linux kernel coding style:
- Tabs for indentation (8 spaces wide)
- 80 character line width
- Kernel brace style
- Run `make check` to verify (uses checkpatch.pl)

LTP-specific lint rules:
- LTP-001: Library files must have tst_ prefix
- LTP-002: TST_RET and TST_ERR must not be modified by library functions
- LTP-003: Public API symbols must have tst_ prefix
- LTP-004: Test executables must mark symbols static
- LTP-005: Arrays must terminate with a sentinel value

## TEST() and TST_EXP_ macros

For testing syscalls, use these macros:

```c
TEST(syscall_under_test());
/* TST_RET has return value, TST_ERR has errno */

/* Or use expectation macros that auto-report: */
TST_EXP_PASS(syscall());       /* expect success (retval == 0) */
TST_EXP_POSITIVE(syscall());   /* expect retval >= 0 */
TST_EXP_FD(open(...));         /* expect valid fd */
TST_EXP_FAIL(syscall(), EINVAL); /* expect failure with errno */
TST_EXP_VAL(syscall(), 42);    /* expect specific value */
```

Do not check TST_RET manually when a TST_EXP macro fits.

## Kernel version and feature detection

Tests must handle missing kernel features:

```c
static struct tst_test test = {
    .min_kver = "5.4",
    /* or check at runtime: */
};

/* In setup: */
if (tst_kvercmp(5, 4, 0) < 0)
    tst_brk(TCONF, "need kernel >= 5.4");
```

Return TCONF, not TFAIL, when a feature is missing.

## Filesystem tests

For tests that need a filesystem:

```c
static struct tst_test test = {
    .needs_tmpdir = 1,       /* auto-create temp dir */
    .needs_device = 1,       /* auto-setup block device */
    .mntpoint = "mntpoint",  /* mount point name */
    .all_filesystems = 1,    /* run on all supported fs */
};
```

## Forking tests

Tests that fork children must:

```c
static struct tst_test test = {
    .forks_child = 1,
};
```

Always wait for children. Use SAFE_WAITPID or checkpoints.

## Taint checking

Tests can detect kernel taints:

```c
static struct tst_test test = {
    .taint_check = TST_TAINT_W | TST_TAINT_D,
};
```

This fails the test if the kernel becomes tainted during the run.

## Tags for metadata

Link tests to CVEs, kernel commits, and known issues:

```c
static struct tst_tag tags[] = {
    {"linux-git", "abc123def456"},
    {"CVE", "2024-1234"},
    {}  /* sentinel */
};

static struct tst_test test = {
    .tags = tags,
};
```

## Shell tests

Shell tests use tst_test.sh:

```sh
#!/bin/sh
# SPDX-License-Identifier: GPL-2.0-or-later
TST_TESTFUNC=do_test
. tst_test.sh

do_test()
{
    # test code here
    tst_res TPASS "it works"
}

tst_run
```

Shell tests must be POSIX compatible. No bash-isms.
Test with dash if writing shell tests.

## Commit message format

- Subject: "subsystem: short description"
- Body: explain what the test does and why
- Add Signed-off-by line
- Mark pre-release features with [STAGING]

## Files to update

When adding a new test:
- Add to .gitignore
- Add to runtest/ file (not wrapper style, one entry per binary)
- Update documentation if needed

## Mailing list

Patches go to ltp@lists.linux.it via git send-email.
Also mirrored at https://lore.kernel.org/ltp
