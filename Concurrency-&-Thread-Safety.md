# Concurrency & Thread Safety

In a network database, multiple clients can send commands at the exact same millisecond. If two Goroutines try to write to a Go `map` simultaneously, the program will crash with a fatal error: `concurrent map writes`. 

To solve this, goredis implements advanced concurrency control.

## 1. The Read-Write Mutex (`sync.RWMutex`)
We use `sync.RWMutex` instead of a standard `sync.Mutex`. This provides better performance for read-heavy workloads.

- **Read Lock (`RLock` / `RUnlock`):** Used in `GET`, `EXISTS`, `KEYS`, and `TTL`. Multiple clients can read data at the same time. However, if a writer holds the lock, readers must wait.
- **Write Lock (`Lock` / `Unlock`):** Used in `SET`, `DEL`, `EXPIRE`, and `FLUSHALL`. Only one client can modify the data at a time.

## 2. Atomic Counters (`sync/atomic`)
We need to track statistics like Total Commands, Get Hits, and Get Misses. 
If we use a normal integer (`int`), incrementing it from multiple Goroutines would cause a data race.

Instead, we use `atomic.Int64`:

    type Database struct {
        hits   atomic.Int64
        misses atomic.Int64
        // ...
    }

To increment:
    db.hits.Add(1)

To read safely:
    currentHits := db.hits.Load()

This guarantees that the statistics are always accurate without the heavy overhead of a Mutex.