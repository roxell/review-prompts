# curl False Positive Guide

Things that look like bugs but are not in the curl codebase.

## Curl_safefree does NULL the pointer

Curl_safefree(ptr) both frees and sets ptr to NULL.
Do not report "pointer used after free" if Curl_safefree was called
and the code checks for NULL after.

## DEBUGASSERT is not error handling

DEBUGASSERT() does nothing in release builds. It is only for
catching impossible conditions during development. Do not report
"missing error handling" when a DEBUGASSERT is used for an
internal invariant that cannot happen.

## Banned functions in test code

The banned function list applies to library code (lib/).
Test code, examples, and command line tool code (src/) may use
standard C functions. Do not flag malloc/free/printf in test files.

## Single-line if without braces is allowed

```c
if(!ptr)
  return CURLE_OUT_OF_MEMORY;
```

This is allowed in curl style. Do not flag it.

## Boolean conditions are intentional

```c
if(!result)
```

This is the curl style for checking CURLcode. result being 0 means
CURLE_OK (success). Do not suggest changing it to if(result == CURLE_OK).

## goto for cleanup is normal

curl uses goto for error cleanup paths. This is intentional and
preferred over deeply nested error handling.

```c
result = do_thing();
if(result)
  goto out;
/* ... */
out:
  free_resources();
  return result;
```

Do not flag goto usage as a style issue.

## C89 is intentional

curl requires C89 compatibility. Do not suggest C99 or C11 features
even if they would be cleaner. This includes:
- // comments
- Variable-length arrays
- Designated initializers (limited support)
- Inline functions (limited, via macros)
- _Bool type

## Platform-specific code paths

Some code has different paths for Windows, macOS, and Unix.
This is expected. Do not flag #ifdef _WIN32 in platform abstraction
layers. However, new #ifdefs in protocol code should use
HAVE_FEATURE style.

## Large existing functions

Some existing curl functions are large. This is known technical
debt. Do not flag the size of an existing function unless the
patch makes it larger. New functions should be small.
