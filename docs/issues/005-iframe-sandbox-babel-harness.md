# Issue 5: Iframe sandbox + @babel/standalone harness

## What to build

Build the core code execution infrastructure: a sandboxed iframe system that can compile and run user-submitted JavaScript/React code safely.

Create a `lib/sandbox.ts` module that:
1. Creates a hidden iframe with `sandbox="allow-scripts"` (no `allow-same-origin`)
2. Injects a harness HTML document via `srcdoc` containing:
   - `@babel/standalone` (loaded from a local copy or CDN with integrity hash)
   - A `message` event listener that receives `{ type: "RUN_CODE" | "PREVIEW_CODE", payload }` messages
   - Compiles the received code with `Babel.transform(code, { presets: ['react', 'typescript'] })`
   - Executes the compiled code in a controlled scope
   - Posts back `{ type: "COMPILATION_ERROR" | "RUNTIME_ERROR" | "TEST_RESULTS" }` messages
3. Exports a `postMessage(msg)` function and an `onMessage(handler)` listener

The visible preview iframe is a separate instance with the same sandbox attributes but mounted in the visible pane.

## Acceptance criteria

- [ ] Hidden iframe is created with correct `sandbox` attributes
- [ ] `RUN_CODE` message triggers Babel compilation and execution inside the iframe
- [ ] `COMPILATION_ERROR` is posted back for syntax errors (with message + line number)
- [ ] `RUNTIME_ERROR` is posted back for thrown exceptions (with message + line number)
- [ ] `TEST_RESULTS` is posted back for successful execution
- [ ] `PREVIEW_READY` is posted once the iframe is initialized and listening
- [ ] Iframe can be killed/removed and recreated cleanly
- [ ] Integration test: send valid JSX code, receive `TEST_RESULTS` back
- [ ] Integration test: send broken syntax, receive `COMPILATION_ERROR` back

## Blocked by

- Issue 1 (project scaffold)
