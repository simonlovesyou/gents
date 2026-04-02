# @gents/test

Integration test suite for the Gents code generation pipeline. Tests the full round-trip: TypeScript type definitions → `@gents/parser` → `@gents/codegen` → compiled JavaScript → runtime execution.

This package is `private` and not published to npm.

## Running tests

```bash
bun test
# or
vitest ./test.spec.ts
```

## How it works

Each test case:

1. Defines TypeScript types as an inline string
2. Parses them with `@gents/parser`
3. Generates factory functions with `@gents/codegen`
4. Compiles the generated TypeScript to JavaScript (via ts-morph emit)
5. Dynamically imports and executes the compiled module
6. Asserts on the runtime behaviour of the generated functions

Generated files are written to `integration_tests/<suite>/<test>/` for inspection:
- `types.ts` — the input type definitions
- `generated_code.ts` — the generated TypeScript
- `compiled_code.js` — the emitted JavaScript

## Test coverage

| Suite | What is tested |
|-------|----------------|
| Basic Type Generation | Simple interfaces, deterministic output with seeds |
| Optional Properties | Optional fields, partial overrides, `exactOptionalPropertyTypes` |
| Union Types | Literal unions, complex object unions, `undefined`-inclusive unions |
| Nested Objects | Nested interfaces, partial deep overrides |
| Arrays | Typed arrays, array length overrides, arrays of objects |
| Complex Scenarios | Unions + optional + nested + arrays combined |
| TypeScript Configuration | Strict mode, `exactOptionalPropertyTypes` variations |

## Key test helper

```ts
generateAndImport(typeDefinition, testPath, options?)
```

Orchestrates parsing, codegen, compilation, and dynamic import for a given type definition string. Returns the module exports (e.g. `{ generateUser, generateStatus }`).

Options:
- `parseCompilerOptions` — compiler options used during parsing (default: `strict`, `strictNullChecks`, `exactOptionalPropertyTypes`)
- `compileCompilerOptions` — compiler options used during emit
