# Issue 2: Problem content pipeline + type system

## What to build

Define the core `Problem` TypeScript type and the content discovery mechanism using Vite's `import.meta.glob`. Create the `problems/` directory structure and add one real lesson and one real challenge to prove the pipeline works.

### Type shape (from PRD)

```ts
interface Problem {
  slug: string
  title: string
  type: 'exercise' | 'challenge'
  lessonSlug?: string           // set for exercises
  difficulty?: 'easy' | 'medium' | 'hard'  // set for challenges
  description: string           // markdown
  starterCode: string
  solution?: string
  hasPreview: boolean
  hasTests: boolean
  astRules: AstRule[]
  testCases: TestCase[]
  customValidator?: (ast: ASTNode) => RuleResult
}
```

### Directory structure

```
problems/
  lessons/
    01-jsx-intro/problem.ts
  challenges/
    easy/
      01-hello-component/problem.ts
```

Create a `lib/load-problems.ts` module that uses `import.meta.glob('/problems/**/*.ts', { eager: true })` to discover and export all problems keyed by slug. Export a `getProblem(slug)` and `getAllProblems()` function.

## Acceptance criteria

- [ ] `Problem` type is defined with all fields
- [ ] `AstRule`, `TestCase`, `RuleResult` supporting types are defined
- [ ] `lib/load-problems.ts` discovers the two sample problems
- [ ] `getProblem('jsx-intro')` returns the lesson object
- [ ] `getProblem('hello-component')` returns the challenge object
- [ ] `getAllProblems()` returns both problems with correct `type` classification
- [ ] Unit tests for the loader module pass

## Blocked by

- Issue 1 (project scaffold)
