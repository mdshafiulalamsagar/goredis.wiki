# Data Structures (List & Hash)

To make goredis more robust, we upgraded the core `Item` struct to support multiple data types using Go's `interface{}`.

## Lists
Lists are implemented using Go slices (`[]string`). 
- `LPUSH`: Prepends a value to the slice, running in `O(N)` time (similar to Redis).
- `LRANGE`: Slices the internal array safely using Mutexes and returns the requested range.

## Hashes
Hashes are implemented using Go maps (`map[string]string`).
- `HSET`: Sets a field in the internal map.
- `HGETALL`: Returns a safe copy of the map to prevent concurrent modification errors outside the database lock.