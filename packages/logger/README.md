# @gents/logger

Internal debug logger for Gents. Provides `logNode` — a single function that pretty-prints TypeScript compiler nodes and ts-morph nodes to the console with type, flag, and source-code context. Used during parser/codegen development, not intended for end-user consumption (`"private": true`).

## API

### `logNode(node, options?)`

Logs a TypeScript compiler node, ts-morph node, or TypeScript `Program` to the console with structured, coloured output.

| Parameter | Type | Description |
|-----------|------|-------------|
| `node` | `ts.Node \| ts-morph Node \| ts.Program` | The node (or program) to log |
| `options.depth` | `number` | Indentation depth for nested calls (default: `0`) |
| `options.typeChecker` | `ts.TypeChecker?` | Optional type checker for richer type info |
| `options.sourceFile` | `ts.SourceFile?` | Source file used for position info |
| `options.filePath` | `string?` | File path shown in the header |
| `options.message` | `string?` | Optional label printed above the node |
| `options.tsMorphType` | `Type?` | Explicit ts-morph `Type` to analyse |
| `options.includeApparentType` | `boolean` | Include apparent type in output (default: `true`) |
| `options.includeSourceFiles` | `boolean` | When logging a `Program`, list source files (default: `false`) |

Auto-detects ts-morph nodes — call it with just the node and it extracts the type automatically:

```ts
import { logNode } from '@gents/logger'

// Basic compiler node
logNode(node, { typeChecker, sourceFile })

// ts-morph node (type extracted automatically)
logNode(tsMorphNode)

// TypeScript Program
logNode(program, { includeSourceFiles: true })
```

### Default export

The underlying `winston` logger instance is the default export, for use when you need to log plain messages.

```ts
import logger from '@gents/logger'

logger.info('parsing started')
```
