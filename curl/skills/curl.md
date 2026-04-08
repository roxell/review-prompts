---
name: curl
description: Load when the working directory is a curl tree. curl and libcurl review, debugging, and code patterns. Read this when working in the curl tree.
invocation_policy: automatic
---

## ALWAYS READ
1. Load `{{CURL_REVIEW_PROMPTS_DIR}}/technical-patterns.md`

These files are MANDATORY. This skill exists as a framework for loading
curl-specific prompts.

## Configuration

The review prompts directory is configured during installation:
- **CURL_REVIEW_PROMPTS_DIR**: {{CURL_REVIEW_PROMPTS_DIR}}

## Capabilities

### Patch Review
When asked to review a curl patch, commit, or pull request:
1. Load `{{CURL_REVIEW_PROMPTS_DIR}}/review-core.md`
2. Follow the review protocol defined there
3. Check against the banned function list
4. Check memory safety and error handling

### Debugging
When asked to debug a curl issue, crash, or test failure:
1. Check error paths for resource leaks
2. Check connection filter chain for correct state
3. Check TLS backend interactions

### Verification
When asked to verify findings:
1. Load `{{CURL_REVIEW_PROMPTS_DIR}}/false-positive-guide.md`
2. Check each finding against the false positive list
3. Remove any that match known safe patterns

## Output

- Reviews produce plain text suitable for GitHub PR comments
- Focus on real bugs, not style (checksrc handles style)
