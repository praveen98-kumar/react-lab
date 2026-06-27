# Issue 6: AST parser + core engine

## What to build

Build the AST parsing engine that takes user-submitted code and produces a traversable AST, and the validation orchestrator that runs a list of rules against it.

Create `lib/ast-validate.ts` with:
1. **Parser integration** — use `@typescript-eslint/parser` (or `acorn` + `acorn-jsx`) to parse user code into an AST. Handle parsing errors gracefully (return them as validation errors).
2. **Rule runner** — a `validate(code: string, rules: AstRule[]): ValidationResult` function that:
   - Parses the code
   - Runs each rule's matcher against the AST
   - Collects pass/fail results with human-readable messages
3. **`AstRule` type** — the interface that individual matchers implement:

```ts
interface AstRule {
  rule: string
  message: string   // shown to the user on failure
}
```

The `validate` function looks up the matcher implementation by `rule` name from a registry.

## Acceptance criteria

- [ ] `@typescript-eslint/parser` can parse JSX and TypeScript code
- [ ] Parsing errors are caught and returned as `COMPILATION_ERROR`-style results
- [ ] `validate()` function accepts code + rules array, returns `{ passed: boolean, results: RuleResult[] }`
- [ ] Rule registry exists (initially empty — matchers are added in Issue 7)
- [ ] `validate()` gracefully handles unknown rule names (reports as "unknown rule")
- [ ] Unit tests: parse valid code, parse broken code, run validation with zero rules

## Blocked by

- Issue 2 (problem content pipeline gives us the `AstRule` type shape)
