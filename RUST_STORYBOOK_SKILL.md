# Rust Storybook Style

Write Rust that is easy to read from top to bottom and difficult to misuse.

## File structure

Organize each module like a story:

1. Public entrypoints and high-level orchestration.
2. Main runtime flow.
3. Methods on the primary service/session/domain structs.
4. Protocol and domain types.
5. Lower-level implementation details.
6. Small, genuinely shared helpers and constants.

For large orchestration functions:

- Put documentation immediately above the function.
- Include a numbered list of every task, listener, background worker, or subprocess the function starts.
- Keep the list synchronized with the implementation.

Prefer a few meaningful top-level structs over many helper structs. A struct should represent real state, ownership, or a meaningful abstraction—not merely group a couple of functions.

## Methods over loose helpers

- If a helper primarily supports one struct, make it an associated function or method on that struct.
- If a helper represents behavior of an enum or protocol type, put it on that type.
- Keep a helper free only when it is genuinely shared, naturally standalone, or association would make the API less clear.
- Avoid single-use free functions unless they materially improve readability or isolate complex logic.
- Search all production and test call sites before moving a helper.
- Preserve useful private/test visibility instead of making implementation details public.

## Prefer types over ad-hoc data

Use typed Rust models wherever the data has structure or repeated meaning:

- Prefer structs and enums with `serde::Serialize`/`Deserialize` over unstructured maps.
- Use enums for finite states, protocol variants, and error categories.
- Use newtypes when a primitive has domain-specific meaning.
- Use `serde_json::json!` only for a truly one-off payload where introducing a named type would add no value.
- Do not represent stable protocol or API schemas as scattered string keys and loosely typed values.

## Prefer crates over hand-rolled code

Before implementing parsing, encoding, framing, validation, or concurrency infrastructure, check the workspace and established Rust crates first.

Prefer existing, focused, well-maintained crates for:

- URLs and URL components: `url`.
- HTTP methods, headers, and status types: `http`.
- Async networking, I/O, streams, tasks, and synchronization: `tokio`.
- Serialization and deserialization: `serde` and `serde_json`.
- Binary frames, proxy headers, timestamps, CIDRs, JWTs, and other protocols: an appropriate existing protocol crate.
- Futures, sinks, and stream combinators: existing workspace dependencies such as `futures`.

Do not hand-roll:

- URL parsing with string prefixes or slicing.
- HTTP header parsing or construction.
- Socket/frame/header parsers when a suitable crate exists.
- JSON serialization for recurring or structured data.
- Common async primitives already provided by `tokio`.
- Crypto, encoding, or protocol validation that an established crate already implements.

Handwritten parsing is acceptable only when:

- No suitable crate exists.
- The format is private, tiny, and stable.
- A dependency would be clearly disproportionate.
- The implementation needs a narrow security boundary not provided by the crate.

When hand-rolling is justified:

- Keep the parser small and explicit.
- Bound all input before allocation.
- Reject malformed and unknown values.
- Add focused tests for valid, malformed, truncated, oversized, and unknown inputs.
- Document why an existing crate was not used.

Using a crate does not remove the need for application-level validation, size limits, timeout handling, or security checks.

## Imports and common APIs

- Import commonly used types and macros at the top of the file when there is no naming conflict.
- Prefer readable imports such as:
  - `use http::HeaderValue;`
  - `use tokio::net::TcpStream;`
  - `use tokio_tungstenite::WebSocketStream;`
  - `use tracing::{debug, error, info, warn};`
- Avoid repetitive fully qualified paths in function signatures and implementation bodies.
- Keep a qualified path when it prevents ambiguity, resolves a meaningful collision, or makes an important ownership boundary clearer.
- Prefer workspace dependency variants whenever the workspace already declares the dependency.

## Constants and protocol values

Avoid a proliferation of magic constants.

- Prefer crate-provided constants, typed values, configuration, enums, and newtypes.
- Define a local constant when it represents a real domain, security, resource, timeout, or protocol bound.
- Give such constants descriptive names and document non-obvious rationale.
- Do not create constants solely to hide obvious one-off literals.
- Do not scatter the same numeric or string value across the module.
- Wire-format discriminants should use named `#[repr(u8)]` or equivalent enums.
- Decode wire values explicitly and reject unknown discriminants.
- Remove obsolete protocol variants and compatibility workarounds when the current protocol no longer needs them.
- Application-specific close/error codes should be clearly documented when no standard crate or registry applies.

## Comments and documentation

- Put explanatory comments before the statement or block they describe.
- Do not append explanatory comments immediately after code.
- Prefer concise comments explaining invariants, security reasoning, ownership, or non-obvious tradeoffs.
- Avoid comments that merely narrate obvious syntax.
- Keep public documentation accurate and specific about spawned work, protocol ordering, failure behavior, and fallback behavior.
- important!! Avoid placing comments immediately after lines of code. for readability, ensure full-line comments have a newline placed before them and thus are easier to scan for humans. Group lines of code with comments above, annotating the semantics


## Visibility and ownership

- Default fields, functions, and types to private.
- Make items `pub(crate)` only when another module genuinely needs them.
- Make items `pub` only when they are part of a real external API.
- Audit fields that became public during refactoring or testing.
- Do not retain fields solely so tests can discover implementation details; prefer public behavior, accessors, or test-owned setup.
- Keep shared state in a dedicated type when it has multiple legitimate owners and clear invariants. Do not inline it merely to reduce the type count.

## Refactoring discipline

- Preserve behavior, security semantics, wire compatibility, and failure handling.
- Refactor in focused groups rather than using broad mechanical transformations.
- Re-read the resulting file after scripted edits.
- Check production and test call sites after moving functions or changing visibility.
- Keep the final code simpler than the starting point; do not replace one form of over-abstraction with another.
- Run formatting, compilation, clippy, and focused tests after meaningful Rust refactors.
- Do not perform browser or E2E testing unless explicitly requested.
