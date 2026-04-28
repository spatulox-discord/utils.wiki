## Simple Mutex

`SimpleMutex` is a lightweight, in‑memory mutex implementation for protecting critical sections in your bot. It ensures that only one async operation can “own” the mutex at a time, with others waiting in a queue.

<br>

### Core behavior
- Implements classic `lock()` / `unlock()` semantics but fully async‑friendly (returns `Promise<void>`).  

<br>

### Methods

```ts
async lock(): Promise<void>
```
Tries to acquire the mutex:

- If the mutex is free, it is immediately locked and the promise resolves synchronously.  
- If already locked, returns a promise that will be resolved only when a future `unlock()` call releases it (FIFO queue behavior).  

Useful around operations that must not run concurrently (e.g. writing a shared config file, updating a cache, or doing a long‑running expensive task).

```ts
unlock(): void
```
Releases the mutex:

- If there are pending waiters in the queue, it resolves the next one (`queue.shift()`).  
- If the queue is empty, it sets `_locked = false` and the mutex becomes free.  

Always call `unlock()` inside a `finally` block or after the critical section, even if an error occurs.

```ts
locked: boolean
```
A read‑only property that returns whether the mutex is currently held.

<br>

### Typical usage

In practice, you typically:

- Create one `SimpleMutex` instance per shared resource (e.g. per config file, per guild cache, etc.).  
- Wrap the critical section like this:

```ts
const mutex = new SimpleMutex();

await mutex.lock();
try {
    // Do something that must not run in parallel
    await heavyOperation();
} finally {
    mutex.unlock();
}
```

This simple pattern prevents race conditions on sensitive operations without introducing an external dependency.  