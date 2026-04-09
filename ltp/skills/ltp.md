---
name: ltp
description: Load when the working directory is an LTP tree. LTP test review, debugging, and code patterns. Read this when working in the LTP tree.
invocation_policy: automatic
---

## ALWAYS READ
1. Load `{{LTP_REVIEW_PROMPTS_DIR}}/technical-patterns.md`

These files are MANDATORY.

## Configuration

- **LTP_REVIEW_PROMPTS_DIR**: {{LTP_REVIEW_PROMPTS_DIR}}

## Capabilities

### Patch Review
When asked to review an LTP patch, commit, or series:
1. Load `{{LTP_REVIEW_PROMPTS_DIR}}/review-core.md`
2. Follow the review protocol
3. Check for flaky synchronization patterns
4. Check SAFE_ macro usage
5. Check cleanup on all paths

### Debugging
When asked to debug an LTP test failure:
1. Check if the test is flaky (timing, races)
2. Check if the kernel feature is missing (should be TCONF)
3. Check resource cleanup

### Verification
When asked to verify findings:
1. Load `{{LTP_REVIEW_PROMPTS_DIR}}/false-positive-guide.md`
2. Check each finding against the false positive list

## Output

- Reviews produce plain text suitable for mailing list replies
- Format: 78 character wrap, plain text
