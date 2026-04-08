# curl Technical Patterns

## C89 requirement

curl is C89. This means:
- No // comments, only /* */
- No variable declarations after statements
- No designated initializers in some cases
- No mixed declarations and code

## Code style

- Two-space indentation, no tabs
- Max 79 columns per line
- No space before parentheses: if(x) not if (x)
- else on a new line after the closing brace
- No typedefed structs
- Function opening brace on its own line
- No assignments in conditions
- Use boolean conditions: if(!ptr) not if(ptr == NULL)
- No parentheses for return values: return result not return(result)

These are checked by checksrc.pl but not all are caught.

## Connection filters (cfilters)

curl uses a layered filter architecture for connections.
Each filter handles one aspect: socket, TLS, proxy, HTTP/2.

When reviewing cfilter code:
- Check that cf->next is not NULL before calling through
- Check that filter shutdown and close free all resources
- Check that error propagation goes through the filter chain

## Multi interface and event-based operation

curl supports non-blocking operation via the multi interface.
Code must not block. Long operations must be split into states.

When reviewing multi code:
- Check state machine transitions are correct
- Check that timeouts are set when waiting
- Check that the multi handle state is consistent

## TLS backend abstraction (vtls)

curl supports many TLS backends. Code in lib/vtls/ must work
with all of them. Backend-specific code goes in the backend file.

When reviewing TLS code:
- Check session reuse is safe
- Check certificate validation is not bypassed
- Check that connection details are compared on reuse

## URL parsing (urlapi)

URL handling must be safe against:
- Path traversal
- Host confusion (IDN, percent encoding)
- Protocol smuggling
- Overly long input

## Cookie handling

Cookies are parsed from untrusted servers. Check:
- Domain matching follows the public suffix list rules
- Cookie limits are enforced (max cookies, max per domain)
- Expiry handling is correct
- No buffer overflows in cookie parsing

## Authentication (vauth)

Authentication code handles credentials. Check:
- Credentials are not logged or leaked
- NTLM/Digest challenges from servers are validated
- Base64 encoding/decoding is bounds-safe
- SASL mechanisms handle malformed server responses

## Integer types

These types vary across platforms:
- size_t: 32-bit on 32-bit platforms, 64-bit on 64-bit
- ssize_t: may not exist on Windows
- time_t: can be 32-bit, 64-bit, signed, or unsigned
- curl_off_t: always 64-bit in curl
- long: 32-bit on Windows even on 64-bit

When mixing types, check for truncation and overflow.

## DEBUGASSERT

DEBUGASSERT() is for conditions that should never be false.
It is active in debug builds and does nothing in release builds.
Do not use it for input validation. Use proper error returns.

## dynbuf

All growable buffers must use the dynbuf API:
- Curl_dyn_init()
- Curl_dyn_addn() / Curl_dyn_add()
- Curl_dyn_free()

Never use raw realloc for buffer growth.

## Error reporting

Use failf() for errors that affect the transfer.
Use infof() for informational messages.
Both take a data pointer and printf-style format.

## Platform ifdefs

Use #ifdef HAVE_FEATURE, not #ifdef __linux__ or #ifdef _WIN32.
Features are detected by configure or set in config-*.h files.
