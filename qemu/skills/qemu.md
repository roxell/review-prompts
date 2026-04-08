---
name: qemu
description: Load when the working directory is a QEMU tree. QEMU review, debugging, and code patterns. Read this when working in the QEMU tree.
invocation_policy: automatic
---

## ALWAYS READ
1. Load `{{QEMU_REVIEW_PROMPTS_DIR}}/technical-patterns.md`

These files are MANDATORY.

## Configuration

- **QEMU_REVIEW_PROMPTS_DIR**: {{QEMU_REVIEW_PROMPTS_DIR}}

## Capabilities

### Patch Review
When asked to review a QEMU patch, commit, or series:
1. Load `{{QEMU_REVIEW_PROMPTS_DIR}}/review-core.md`
2. Follow the review protocol
3. Pay special attention to Error **errp handling
4. Check guest-facing code for safety

### Debugging
When asked to debug a QEMU issue:
1. Check error handling paths
2. Check QOM object lifecycle
3. Check memory region setup
4. Check migration state

### Verification
When asked to verify findings:
1. Load `{{QEMU_REVIEW_PROMPTS_DIR}}/false-positive-guide.md`
2. Check each finding against the false positive list

## Output

- Reviews produce plain text suitable for mailing list replies
- Format: 78 character wrap, plain text
