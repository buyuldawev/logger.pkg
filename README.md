# @buyuldawevv/logger

A lightweight, simple, and colorful logger for Node.js and TypeScript applications.

Display structured log messages with ISO 8601 timestamps, ANSI terminal colors, and support for various JavaScript data types.

[![npm version](https://img.shields.io/npm/v/@buyuldawevv/logger?color=green&logo=npm&logoColor=white)](https://www.npmjs.com/package/@buyuldawevv/logger)
[![npm downloads](https://img.shields.io/npm/dm/@buyuldawevv/logger?color=green&logo=npm&logoColor=white)](https://www.npmjs.com/package/@buyuldawevv/logger)
[![License](https://img.shields.io/npm/l/@buyuldawevv/logger?color=green)](LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-buyuldawev-4a95f7?logo=github&logoColor=white)](https://github.com/buyuldawev)

## Features

- **Five log levels** — `info`, `success`, `warn`, `error`, and `debug`.
- **Colored output** — distinct ANSI colors for each log level.
- **Timestamps** — automatic ISO 8601 timestamps.
- **Flexible messages** — supports strings, numbers, booleans, objects, arrays, errors, and other JavaScript values.
- **TypeScript support** — includes type declarations.
- **Simple API** — minimal configuration and straightforward usage.

## Installation

Using npm:

```bash
npm install @buyuldawevv/logger
```

Using pnpm:

```bash
pnpm add @buyuldawevv/logger
```

Using yarn:

```bash
yarn add @buyuldawevv/logger
```

## Usage

Import the `logger` function:

```typescript
import { logger } from "@buyuldawevv/logger";
```

### Log Levels

The logger supports five log levels:

| Type | Description |
|---|---|
| `info` | General application information |
| `success` | Successful operations |
| `warn` | Potential issues or warnings |
| `error` | Errors and failures |
| `debug` | Debugging information |

Example:

```typescript
logger({
  message: "Application started",
  type: "info"
});

logger({
  message: "User successfully registered",
  type: "success"
});

logger({
  message: "API response is slow",
  type: "warn"
});

logger({
  message: "Database connection failed",
  type: "error"
});

logger({
  message: "Debug information",
  type: "debug"
});
```

### Default Log Level

If `type` is omitted, the logger automatically uses `info`.

```typescript
logger({
  message: "Server is running"
});
```

## Supported Message Types

The `message` property accepts values of different JavaScript data types.

**String**

```typescript
logger({
  message: "Hello, world!"
});
```

**Number and Boolean**

```typescript
logger({ message: 200 });
logger({ message: true });
```

**Objects and Arrays**

```typescript
logger({
  message: {
    id: 1,
    name: "Ali",
    active: true
  }
});

logger({
  message: ["Node.js", "TypeScript", "Express"]
});
```

**Error**

```typescript
logger({
  message: new Error("Something went wrong"),
  type: "error"
});
```

Other values such as `null`, `undefined`, `bigint`, `symbol`, and functions are also supported.

## Colors & Formatting

Each log level has its own ANSI terminal color.

Additional formatting:

| Element | Color | ANSI Code | Preview |
|---|---|---|---|
| Timestamp | Magenta | `\x1b[35m` | ![Magenta](https://img.shields.io/badge/TIMESTAMP-Magenta-FF00FF?style=flat) |
| INFO | Blue | `\x1b[34m` | ![INFO](https://img.shields.io/badge/INFO-Blue-2196F3?style=flat) |
| SUCCESS | Green | `\x1b[32m` | ![SUCCESS](https://img.shields.io/badge/SUCCESS-Green-4CAF50?style=flat) |
| WARN | Yellow | `\x1b[33m` | ![WARN](https://img.shields.io/badge/WARN-Yellow-FFC107?style=flat) |
| ERROR | Red | `\x1b[31m` | ![ERROR](https://img.shields.io/badge/ERROR-Red-F44336?style=flat) |
| DEBUG | Gray | `\x1b[90m` | ![DEBUG](https://img.shields.io/badge/DEBUG-Gray-808080?style=flat) |
| Reset | Default | `\x1b[0m` | ![RESET](https://img.shields.io/badge/RESET-Default-gray?style=flat) |

## Output Example

```text
[2026-12-12T00:00:00.000Z] [INFO] Application started
[2026-12-12T00:00:01.000Z] [SUCCESS] User successfully registered
[2026-12-12T00:00:02.000Z] [WARN] API response is slow
[2026-12-12T00:00:03.000Z] [ERROR] Database connection failed
[2026-12-12T00:00:04.000Z] [DEBUG] Debug information
```

Each log entry contains:

- ISO 8601 timestamp.
- Uppercase log level.
- Formatted message.
- ANSI terminal color formatting.

## TypeScript Support

The package is written in TypeScript and includes type declarations.

Import the available types:

```typescript
import { logger } from "@buyuldawevv/logger";
import type { ILogger, LogType } from "@buyuldawevv/logger";
```

### LogType

```typescript
type LogType =
  | "info"
  | "success"
  | "warn"
  | "error"
  | "debug";
```

### ILogger

```typescript
interface ILogger {
  message: unknown;
  type?: LogType;
}
```

## API Reference

### `logger(options)`

Accepts an options object containing the log message and its optional type.

| Property | Type | Required | Default |
|---|---|---|---|
| `message` | `unknown` | Yes | — |
| `type` | `LogType` | No | `"info"` |

**Parameters:**

- `message` — The value to be logged. Accepts any JavaScript value.
- `type` — The log level used to format the output.

**Returns:** `void`

## Requirements

- Node.js environment.
- JavaScript or TypeScript project.
- ANSI-compatible terminal for colored output.

## Author

**buyuldawevv**

[![GitHub](https://img.shields.io/badge/GitHub-buyuldawev-4a95f7?logo=github&logoColor=white)](https://github.com/buyuldawev)
[![npm](https://img.shields.io/badge/npm-%40buyuldawevv-green?logo=npm&logoColor=white)](https://www.npmjs.com/~buyuldawevv)
[![License](https://img.shields.io/npm/l/@buyuldawevv/logger?color=green&logo=opensourceinitiative&logoColor=white)](LICENSE)

---

<div align="center">

**Simple logging. Clear output. Better development.**

</div>