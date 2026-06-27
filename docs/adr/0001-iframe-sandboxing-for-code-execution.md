# ADR-0001: Iframe Sandboxing for Code Execution

## Status

Accepted

## Context

The platform executes user-submitted JavaScript/React code in the browser for two purposes: running test cases and rendering a live preview. The code is untrusted — it could contain infinite loops, access cookies/localStorage, make network requests, or execute XSS attacks.

Three approaches were considered:

1. **`eval()` / `new Function()`** — simple, instant, but zero isolation. An infinite loop freezes the entire tab. No DOM isolation for Live Preview.
2. **Web Worker** — isolated thread, can't freeze UI. But workers have no DOM access, making Live Preview impossible.
3. **Iframe with `sandbox` attribute** — browser-enforced isolation. The iframe process can be killed without affecting the main app. Full DOM access inside the iframe for Live Preview.

## Decision

Use a sandboxed iframe with `sandbox="allow-scripts"` (no `allow-same-origin`, no `allow-popups`, no `allow-forms`, no `allow-top-navigation`) for both the Test Runner (hidden iframe) and Live Preview (visible iframe).

Communication between the parent window and the iframe uses `postMessage` with a typed protocol.

The iframe is loaded via `srcdoc`, which avoids a separate network request and guarantees the sandbox origin is `null`, preventing access to the parent's origin.

## Consequences

**Positive:**
- Real browser-level isolation — the host page cannot be affected by user code bugs or attacks.
- Full DOM/React rendering capability for Live Preview.
- Easy to kill a runaway iframe (`iframe.remove()`) without affecting the main app.
- `null` origin prevents attacks on the parent's cookies/storage.

**Negative:**
- More complex setup — a small harness script must be injected into each iframe to handle compilation (via `@babel/standalone`) and `postMessage` communication.
- `postMessage` adds async indirection — test results arrive as messages rather than return values.
- Bundle cost: the iframe must include `@babel/standalone` for JSX/TS transformation.
