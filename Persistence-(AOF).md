# Persistence (AOF)

By default, in-memory databases lose all data when the process exits. goredis solves this using **Append-Only File (AOF)** persistence.

## How it works?

### Writing to Disk
Whenever a client executes a mutating command (`SET`, `DEL`, `EXPIRE`, `PERSIST`, `FLUSHALL`), the server reconstructs the command as a string and appends it to a file named `data.aof`.

- We use `os.OpenFile` with the `os.O_APPEND` flag. This ensures new commands are added to the end of the file without overwriting old ones.
- Example AOF file content:
    
    SET name sagar
    SET city dhaka EX 3600
    DEL city

### Loading from Disk
When the server starts up, the `loadAOF()` function is called.
1. It opens `data.aof` (if it exists).
2. It reads the file line by line.
3. It parses each line and replays the command directly into the in-memory database.
4. Once the file is fully read, the server starts listening for TCP connections.

This guarantees that your data is safely restored after a restart.