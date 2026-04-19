# @gents/config

Configuration system for Gents code generation. Loads and validates `gents.config.js` files, defines the rule-matching DSL, and provides a `RuleMatcher` for matching entities to generation rules at runtime.

## Installation

```bash
npm install @gents/config
# or
bun add @gents/config
```

## API

### `loadConfig(options?)`

Loads a configuration file from disk.

| Option | Type | Default |
|--------|------|---------|
| `options.configPath` | `string` | `'gents.config.js'` |
| `options.cwd` | `string` | `process.cwd()` |

Returns `Promise<GenerationConfig>`. Throws if the file is not found or is invalid.

Supports `extends` to compose configurations:

```js
// gents.config.js
export default {
  extends: ['./base.config.js'],
  rules: [/* ... */]
}
```

### `findConfig(cwd?)`

Searches for a config file (`gents.config.js`, `.mjs`, `.ts`, `.mts`) in `cwd`. Returns the first one found or `null`.

### `RuleMatcher`

```ts
import { RuleMatcher } from '@gents/config'

const matcher = new RuleMatcher()
const matches = matcher.findMatchingRules(entity, context, rules)
// → RuleMatch[] sorted by priority (desc) then specificity (desc)
```

## Config format

```ts
// gents.config.js
export default {
  rules: [
    {
      id: 'user-context',
      description: 'Tag user-related objects',
      match: {
        entityType: 'declaration',
        identifier: /user/i
      },
      provides: { context: 'human', scope: 'descendants' },
      rules: [
        {
          match: { type: 'string', identifier: 'name' },
          when: [{ hasContext: [{ context: 'human' }] }],
          generate: (entity, ctx) => { /* return ts.Expression */ }
        }
      ]
    }
  ]
}
```

### `GenerationRule` fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string?` | Optional identifier for debugging |
| `priority` | `number?` | Higher = evaluated first (default `0`) |
| `match` | `EntityMatcher?` | Filter by `entityType`, `type`, `identifier` |
| `provides` | `ContextProvider?` | Push a named context onto the stack |
| `when` | `WhenCondition[]?` | Guard conditions over the context stack |
| `generate` | `GeneratorFunction?` | Emit a TypeScript AST `Expression` |
| `rules` | `GenerationRule[]?` | Nested rules that inherit parent context |

### `EntityMatcher` fields

| Field | Type |
|-------|------|
| `identifier` | `string \| RegExp` — match by name |
| `type` | `string \| string[]` — match by entity type |
| `entityType` | `'property' \| 'declaration' \| 'interface' \| 'file'` |

## Exports

- `loadConfig`, `findConfig` — config file loading
- `RuleMatcher` — rule evaluation
- All types: `GenerationConfig`, `GenerationRule`, `EntityMatcher`, `ContextProvider`, `WhenCondition`, `GenerationContext`, `ImportSpecifier`, `RuleMatch`
