## Cache Manager

`CacheManager` is a filesystem‑based persistence helper, using a `.utilscache` directory to store simple JSON files per “cache ID”. It’s a lightweight way to keep data across restarts without a full database.

You can overwrite the basic folder of the cache by defining the `CACHE_FOLDER`

<details>
<summary> Note for version < 0.2.0 </summary>

 `CACHE_FOLDER` doesn't exist, you can't overwrite the default folder (which is where the code is lauched)

</details>

<br>

### Core behavior

- Stores each cache as a separate `.json` file under `./.utilscache/<clean_cache_id>.json`.  
- Uses `FileManager` under the hood to read/write JSON and manage the cache directory.  
- Accepts any JSON‑serializable data and returns `false` on error instead of throwing.  
- Encrypts the caches at rest when `CACHE_ENCRYPTION_KEY` is defined (see below).  

<br>

### Directory & file naming

- The base directory is `./.<utilscache>` by default.  

<br>

### Encryption at rest

Define `CACHE_ENCRYPTION_KEY` (32 bytes, base64 encoded) to encrypt every cache with AES‑256‑GCM. Generate a key with:

```bash
openssl rand -base64 32
```

- Without the variable, caches are stored as plain JSON.  
- The methods below don't change: data is encrypted on write and decrypted on read.  
- An existing plain cache is encrypted the first time it is read or written with a key.  
- If the key is missing, invalid or wrong, reading an encrypted cache returns `false`, and the file is never overwritten: writes return `false` too.  
- An invalid key never falls back to plain JSON.  
- `deleteCache()` and `clearAllCaches()` don't need the key: they still delete encrypted caches.  
- Only `CacheManager` encrypts: files written directly with `FileManager` stay in plain JSON.  

**Losing the key means losing the caches.** Keep a copy outside of the host, and never commit it.

<details>
<summary> Note for version < 0.4.0 </summary>

 `CACHE_ENCRYPTION_KEY` doesn't exist, caches are always stored as plain JSON

</details>

<br>

### Cache lifecycle methods

```ts
CacheManager.createCache(cache_id: string, initialData: any = {}): Promise<boolean>
```
Creates a new cache file with the given `cache_id` and `initialData`.  
- Returns `false` if the `cache_id` is invalid or the write fails.  

```ts
CacheManager.getOrCreateCache<T>(cache_id: string, default_data: T): Promise<T | false>
```
Returns the existing JSON for that `cache_id`, or creates a new cache with `default_data` if it doesn’t exist.  
- Useful for “config‑like” or state stores that need sensible defaults.  

```ts
CacheManager.readCache<T>(cache_id: string): Promise<T | false>
```
Reads the existing JSON file for the given `cache_id` and returns its parsed content (cast), or `false` if the file is missing, invalid or can't be decrypted.  

```ts
CacheManager.writeCache(cache_id: string, data: any): Promise<boolean>
```
Overwrites the entire cache file with the new `data`.  
- Returns `true` on success, `false` on error or invalid `cache_id`.  

<br>

### Fine‑grained cache operations

```ts
CacheManager.updateCacheProperty(
    cache_id: string,
    property: { key: string; value: any }
): Promise<boolean>
```
- Reads the cache, sets `cache[key] = value`, and writes back the updated object.  
- Returns `false` if the cache cannot be read or written.  

```ts
CacheManager.resetCache(cache_id: string): Promise<boolean>
```
Empties the cache by replacing its content with `{}` (an empty object).  

```ts
CacheManager.deleteCache(cache_id: string): Promise<boolean>
```
Deletes the cache file from disk.  
- Returns `true` if the file existed and was removed, `false` otherwise.  

<br>

### Global cache management

```ts
CacheManager.listCaches(): Promise<string[] | false>
```
Lists all existing `.json` cache files in the cache directory, returning an array of filenames (without `.json` extension), or `false` on error.  

```ts
CacheManager.clearAllCaches(): Promise<boolean>
```
Deletes all cache files in the directory.  
- Returns `true` if all deletions succeed, `false` as soon as one fails.  

<br>

### Typical usage

In practice, you typically:

1. Use `getOrCreateCache()` for settings or state that should survive restarts.  
2. Use `readCache()` / `writeCache()` for manual loads/saves of structured data.  
3. Use `updateCacheProperty()` for single‑field updates when you want to keep the rest of the cache unchanged.  
4. Use `resetCache()` / `deleteCache()` / `clearAllCaches()` for cleanup or resetting user‑specific or temporary data.  

This gives you a simple, file‑based caching layer that integrates cleanly with the rest of the framework.  