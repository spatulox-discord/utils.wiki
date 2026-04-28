## Log

`Log` is a simple, centralized logging helper for your bot. It wraps Node’s `console` methods with a consistent timestamped prefix and a few helper methods for structured output.<br>
This is the class used for the Bot.log.xxx().<br>
This class **doesn't** send message to discord

<br>

### Core behavior

- Always prepends a formatted prefix like `[2026‑04‑17 - 15:12:34] [LEVEL]` to every message.  
- Uses `console.info` / `warn` / `error` / `debug` under the hood, so log output integrates naturally with terminal or file‑based loggers.  

<br>

### Methods

```ts
Log.info(message: string): void
```
Logs an informational message with level `INFO`.  

```ts
Log.warn(message: string): void
```
Logs a warning‑level message. Typically used for recoverable or unexpected situations.  

```ts
Log.error(message: string): void
```
Logs an error‑level message, for failures and crash‑like situations.  

```ts
Log.debug(message: string): void
```
Logs a debug‑level message, useful for verbose development‑time diagnostics.  

```ts
Log.table(data: Record<string, any>[]): void
```
Logs an array of plain objects as a table, with a `TABLE`‑level prefix.  
- Uses `console.table(data)` internally for a nicely formatted grid.  

<br>

### Typical usage

In practice, you:

- Use `Log.info()` for routine operations (channel created, command ran, DM sent, etc.).  
- Use `Log.warn()` for edge cases or soft failures.  
- Use `Log.error()` for actual errors and crash traces.  
- Use `Log.debug()` during development for detailed traces.  
- Use `Log.table()` to inspect lists of configuration, cached data, or command statistics.  

This gives you a clean, unified way to log across the entire framework without repeating timestamp or prefix formatting.  