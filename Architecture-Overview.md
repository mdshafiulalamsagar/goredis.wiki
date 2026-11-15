# Architecture Overview

The goredis project is built with a clean separation of concerns. The codebase is divided into two primary layers: the **Network Layer** and the **Database Engine**.

## High-Level Flow

1. **Client Connection:** A client connects to the server via TCP on port `6379`.
2. **Goroutine Spawn:** The server accepts the connection and spawns a dedicated Goroutine to handle that specific client.
3. **Command Parsing:** The Goroutine reads the raw text, trims spaces, and splits it into a command and arguments.
4. **Execution:** The command is routed to the Database Engine (`database.go`).
5. **Persistence (AOF):** If the command modifies data (`SET`, `DEL`), it is appended to the `data.aof` file.
6. **Response:** The result is sent back to the client over the TCP connection.

## Directory Structure

    goredis/
    ├── main.go                # TCP Server, Client Handler, Command Router
    ├── go.mod                 # Module definition
    └── database/
        ├── database.go        # Core Engine: Map, Mutex, TTL Worker
        └── persistence.go     # AOF Logger: File I/O operations

## Component Breakdown

- **`main.go`:** Acts as the front desk. It listens for network traffic, parses incoming commands, and ensures the correct response is sent back.
- **`database.go`:** The brain. It holds the actual `map[string]Item` data structure and manages thread safety using Mutexes.
- **`persistence.go`:** The memory. It handles reading from and writing to the disk to ensure data is not lost when the server shuts down.