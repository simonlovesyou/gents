# @gents/parser

Parses TypeScript type declarations into a structured entity AST. Walks a `ts-morph` project and converts every `type` alias and `interface` declaration into a plain, serialisable entity tree consumed by `@gents/codegen`.

## Installation

```bash
npm install @gents/parser
# or
bun add @gents/parser
```

## API

### `parse(project)`

| Parameter | Type | Description |
|-----------|------|-------------|
| `project` | `ts-morph Project` | A configured ts-morph project containing the source files to parse |

Returns `FileEntity[]` — one entry per source file.

## Entity types

All entities are plain objects with a discriminant `type` field.

| Entity | `type` | Notable fields |
|--------|--------|----------------|
| `FileEntity` | `'file'` | `name`, `path`, `typeDeclarations: DeclarationEntity[]` |
| `DeclarationEntity` | `'declaration'` | `name`, `declaration`, `exported` |
| `ObjectEntity` | `'object'` | `properties: ObjectPropertyEntity[]` |
| `ObjectPropertyEntity` | `'objectProperty'` | `name`, `property`, `optional` |
| `ArrayEntity` | `'array'` | `elements`, `tuple`, `readonly` |
| `UnionEntity` | `'union'` | `values: Entity[]` |
| `LiteralEntity` | `'literal'` | `value: string \| number \| null \| undefined` |
| `StringEntity` | `'string'` | — |
| `NumberEntity` | `'number'` | — |
| `BooleanEntity` | `'boolean'` | — |
| `BooleanLiteralEntity` | `'booleanLiteral'` | `value: boolean` |
| `ReferenceEntity` | `'reference'` | `reference: string` |
| `AliasEntity` | `'alias'` | `alias: string` |
| `EnumEntity` | `'enum'` | `properties` |
| `NeverEntity` | `'never'` | — |
| `UnknownEntity` | `'unknown'` | — |
| `AnyEntity` | `'any'` | — |
| `IntersectionEntity` | `'intersection'` | — |
| `UtilityEntity` | `'utility'` | — |
| `AnonymousEntity` | `'anonymous'` | — |

## Usage

```ts
import { parse } from '@gents/parser'
import { Project } from 'ts-morph'

const project = new Project({
  useInMemoryFileSystem: true,
  compilerOptions: { strict: true, strictNullChecks: true }
})

project.createSourceFile('types.ts', `
  export interface User {
    id: string
    name: string
    role: 'admin' | 'viewer'
  }
`)

const files = parse(project)
// files[0] → FileEntity { type: 'file', name: 'types.ts', typeDeclarations: [...] }
// files[0].typeDeclarations[0] → DeclarationEntity { name: 'User', declaration: ObjectEntity }
```

Set `NODE_ENV=test` to enable verbose debug logging via `@gents/logger` during parsing.
