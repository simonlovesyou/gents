# @gents/gents

Core runtime utilities for Gents code generation. Provides deep-merge helpers, runtime schema types, union-member selection, and schema compatibility checking — used by the generated `generate*` functions at test/runtime.

## Installation

```bash
npm install @gents/gents
# or
bun add @gents/gents
```

## API

### `merge(target, source, options?)`

Deep-merges `source` into `target`. Non-object sources replace the target; object sources are merged recursively.

| Parameter | Type | Description |
|-----------|------|-------------|
| `target` | `A` | Base value |
| `source` | `B` | Value to merge in. Use the `_` sentinel to skip merging (returns `target` unchanged) |
| `options.arrayMergeMode` | `'spread' \| 'replace'` | How arrays are merged. `'spread'` merges element-by-element (default); `'replace'` replaces the entire array |
| `options.preferUndefinedSource` | `boolean` | When `false`, an `undefined` source is ignored and `target` is returned (default: `true`) |

Returns the merged value typed via `MergeResult<A, B, TOptions>`.

```ts
import { merge } from '@gents/gents'

merge({ a: 1, items: [{ x: 1 }] }, { a: 2, items: [{ y: 2 }] })
// → { a: 2, items: [{ x: 1, y: 2 }] }

merge({ a: 1, items: [1, 2, 3] }, { items: [10, 20] }, { arrayMergeMode: 'replace' })
// → { a: 1, items: [10, 20] }
```

### `_` (sentinel)

```ts
import { _, merge } from '@gents/gents'

merge({ a: 1 }, _)   // → { a: 1 }  (source ignored)
```

### `selectFromUnion(members, providedData?, options?)`

Selects a union member to generate, guided by how well `providedData` matches each member's schema.

| Parameter | Type | Description |
|-----------|------|-------------|
| `members` | `UnionMember<T>[]` | Array of union members with `schema` and `generator` |
| `providedData` | `U?` | Optional partial input used to score each member |
| `options.fallbackToRandom` | `boolean` | Fall back to random selection when no member matches (default: `true`) |
| `options.minCompatibilityScore` | `number` | Minimum score for a member to be eligible (default: `0`) |
| `options.seed` | `number \| number[]` | Seed for deterministic random selection |

Returns the output of the selected member's `generator()`.

### `isCompatible(schema, data)`

Returns `true` when `data` structurally matches `schema`.

### `calculateCompatibility(schema, data, options?)`

Returns a `CompatibilityResult` with `compatible`, `score`, and diagnostics.

### `calculateUnionMemberCompatibility(schema, data, options?)`

Like `calculateCompatibility` but lenient: missing required properties are allowed (scored down, not rejected). Used internally by `selectFromUnion`.

### `extractProperties(schema)`

Returns `{ all, required, optional, nested }` for an `ObjectSchema`. Returns empty arrays for non-object schemas.

## Runtime schema types

These types describe a TypeScript type at runtime and are used to drive union selection:

| Type | Description |
|------|-------------|
| `ObjectSchema` | Object with required/optional properties |
| `ArraySchema` | Homogeneous array or fixed-length tuple |
| `UnionSchema` | Discriminated or plain union |
| `LiteralSchema` | Exact value (`string`, `number`, `boolean`, `null`) |
| `PrimitiveSchema` | `string`, `number`, `boolean`, `any`, or `unknown` |
| `ReferenceSchema` | Named type reference (treated as compatible by default) |
| `RuntimeSchema` | Union of all the above |

## Exports

- `merge`, `_` — deep merge utility
- `selectFromUnion`, `isCompatible`, `calculateCompatibility`, `calculateUnionMemberCompatibility`, `extractProperties` — union/compatibility helpers
- All schema types: `RuntimeSchema`, `ObjectSchema`, `ArraySchema`, `UnionSchema`, `LiteralSchema`, `PrimitiveSchema`, `ReferenceSchema`, `PropertyInfo`, `UnionMember`, `CompatibilityResult`, `CompatibilityOptions`
- Utility types: `PrepareForMergeDeep`, `MergeResult`, `NarrowUnionMember`
