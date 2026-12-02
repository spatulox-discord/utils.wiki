## File Manager

`FileManager` is a lightweight filesystem helper built on top of Node’s `fs/promises` and `path`. It focuses on JSON‑based persistence and directory/navigation operations.

<br>

### Core behavior

- Uses `fs.access`, `fs.readFile`, `fs.writeFile`, `fs.unlink`, and `fs.readdir` under the hood to inspect, read, write, and delete files.  

<br>

### File existence & deletion

```ts
FileManager.fileExists(filePath: string): Promise<boolean>
```
Checks whether a file exists at `filePath`.  
- Returns `true` if the file exists, `false` if it does not or an access error occurs.  

```ts
FileManager.deleteFile(filePath: string): Promise<boolean>
```
Deletes the file at `filePath`.  
- Logs a warning if the file does not exist.  
- Returns `true` on success, `false` on failure.  

<br>

### JSON file operations

```ts
FileManager.readJsonFile<T>(filePath: string): Promise<T | false>
```
Reads a JSON file and returns its parsed content as type `T`, or `false` on error (file not found, invalid JSON, etc.).  

```ts
FileManager.writeJsonFile(
    directoryPath: string,
    filename: string,
    data: any
): Promise<boolean>
```

Saves `data` as a JSON file:

- Creates the target directory recursively with `fs.mkdir(..., { recursive: true })`.  
- Appends `.json` to the filename if not present.  
- Serializes `data` with `JSON.stringify(..., null, 2)` for human‑readable output.  
- Writes to a temporary file, then renames it, so a crash never leaves a half‑written JSON file (version >= 0.3.0).  
- Returns `true` on success, `false` on failure.  

<br>

### Directory & file listing

```ts
FileManager.listDirectories(directoryPath: string): Promise<string[] | false>
```
Lists all **subdirectories** inside `directoryPath`, returning their names as an array, or `false` on error.  

```ts
FileManager.listJsonFiles(directoryPath: string): Promise<string[] | false>
```
Lists all files with the `.json` extension in `directoryPath`, returning their filenames (e.g. `["config.json", "users.json"]`), or `false` on error.  

```ts
FileManager.listFiles(directoryPath: string, extension: string): Promise<string[] | false>
```
Lists all files matching the given `extension` (with or without leading `.`) in `directoryPath`.  
- Returns `false` if the path or extension is invalid.  

<br>

### Typical usage

In practice, you:

- Use `fileExists()` before trying to read or delete a file.  
- Use `readJsonFile()` / `writeJsonFile()` for structured data (configs, caches, etc.).  
- Use `listJsonFiles()` / `listDirectories()` when you need to discover or iterate over files/dirs (e.g. dynamic command loading, cache‑sweeping).  
- Call `deleteFile()` only when you intentionally want to remove a file from disk.  

`FileManager` acts as the low‑level filesystem layer that `CacheManager` rely on.  