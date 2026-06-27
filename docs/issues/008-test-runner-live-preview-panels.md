# Issue 8: Test runner + live preview panels

## What to build

Wire both playground interaction panels using the iframe sandbox from Issue 5.

### Test runner panel
- "Run Tests" button in the test runner panel header
- On click: (1) run AST validation (Issues 6+7), (2) if AST passes, send code + test cases to the hidden iframe via `postMessage({ type: "RUN_CODE", payload: { code, testCases } })`, (3) listen for `TEST_RESULTS`, `COMPILATION_ERROR`, or `RUNTIME_ERROR` responses, (4) render results
- Show a list of test results: each test gets a green checkmark or red X, with the test name, expected vs actual on failure, and error messages with line numbers
- Loading spinner while the iframe is compiling/executing
- Disable the button while a run is in progress
- Hide the entire panel when `hasTests: false`

### Live preview panel
- Mount the visible iframe when `hasPreview: true`
- Send code to the iframe via `PREVIEW_CODE` on every change (debounced 500ms)
- Listen for `COMPILATION_ERROR` / `RUNTIME_ERROR` — show error overlay on the preview pane
- Show a "Preview will appear here" placeholder before the first successful render
- Clean up the iframe when navigating away

## Acceptance criteria

- [ ] "Run Tests" button triggers AST validation then iframe execution
- [ ] AST failure stops execution (no iframe call) and shows AST errors in the test panel
- [ ] Passing tests show green checkmarks + count
- [ ] Failing tests show red X with expected vs actual
- [ ] Compilation errors show error message + line number (red)
- [ ] Runtime errors show error message + line number (red)
- [ ] Loading spinner shows while tests are running
- [ ] Button is disabled during execution
- [ ] Test runner panel is hidden when `hasTests: false`
- [ ] Live preview mounts iframe when `hasPreview: true`
- [ ] Live preview updates on code change (debounced 500ms)
- [ ] Compilation/runtime errors in preview show overlay on the preview pane
- [ ] Preview pane is hidden when `hasPreview: false`
- [ ] Iframes are cleaned up on unmount

## Blocked by

- Issue 2 (problem content pipeline — test cases and `hasPreview`/`hasTests` flags)
- Issue 5 (iframe sandbox)
