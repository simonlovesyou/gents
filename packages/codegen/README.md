# @gents/codegen

Generates TypeScript factory functions from parsed type entities. Given a parsed type tree (from `@gents/parser`), it emits source files containing typed generator functions that produce realistic fake data via `@faker-js/faker`.

## Installation

```bash
npm install @gents/codegen
# or
bun add @gents/codegen
```

## API

### `codegen(entities, generators, options)`

Generates source files for the given parsed entities.

| Parameter | Type | Description |
|-----------|------|-------------|
| `entities` | `ReturnType<typeof parse>` | Array of `FileEntity` objects from `@gents/parser` |
| `generators` | `Generators` | Generator implementations for each entity type |
| `options.outputFolder` | `string` | Directory where generated files are written |
| `options.fileNameGenerator` | `(name: string) => string` | Optional — defaults to `'gen-' + name` |
| `options.declarationNameGenerator` | `(name: string) => string` | Optional — naming for generated functions |
| `options.consolidateTypeImports` | `boolean` | Merge `import type` declarations (default: `true`) |
| `options.project` | `Project` | Optional ts-morph `Project` to reuse |

Returns the `ts-morph` `Project` with generated source files added.

### `generators`

The built-in `generators` object (exported from `@gents/codegen/src/generators`) handles all entity types: `object`, `array`, `union`, `string`, `number`, `boolean`, `literal`, `reference`, `alias`, `enum`, `intersection`, `utility`, and more.

### `Context<TEntity>`

Passed to each generator. Key fields:

- `next(context, entity)` — recurse into a child entity
- `addImportDeclaration(spec)` — register an import for the current file
- `hints` — contextual hints (e.g. `'id'`, `'name'`, `'url'`) propagated from parent entities to produce semantically meaningful values
- `generators` — the full `Generators` map

### `Generators`

A record mapping each entity type to a `{ create, hints? }` object. Implement this interface to provide custom generation logic.

## Usage

```ts
import { codegen } from '@gents/codegen'
import { generators } from '@gents/codegen/src/generators'
import { parse } from '@gents/parser'
import { Project } from 'ts-morph'

const project = new Project({ useInMemoryFileSystem: true })
project.createSourceFile('types.ts', `
  export interface User {
    id: string
    name: string
    age: number
  }
`)

const entities = parse(project)

const output = codegen(entities, generators, {
  outputFolder: '/output',
  fileNameGenerator: (name) => `gen-${name}`
})

// output is a ts-morph Project; retrieve generated source:
const src = output.getSourceFileOrThrow('/output/gen-types.ts')
console.log(src.getFullText())
// → export function generateUser(user?: ..., options?: ...) { ... }
```

The generated `generateUser` function accepts an optional partial override and an optional `{ seed }` for deterministic output:

```ts
import { generateUser } from './gen-types'

const user = generateUser(undefined, { seed: 42 })
// { id: '...uuid...', name: '...person name...', age: 7 }

const partial = generateUser({ name: 'Alice' })
// { id: '...uuid...', name: 'Alice', age: 42 }
```
