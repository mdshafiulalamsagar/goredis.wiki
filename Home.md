# Welcome to the goredis Wiki!

**goredis** is a custom-built, in-memory key-value database written entirely in Go, without relying on any external third-party libraries. It is designed to mimic the core functionalities of Redis while serving as an educational journey into system engineering.

## What is inside this Wiki?
This wiki documents the internal architecture, concurrency model, and data persistence mechanisms of goredis. Use the sidebar or the links below to navigate:

- [[Architecture Overview]] - How the engine and server communicate.
- [[Concurrency & Thread Safety]] - How we handle multiple clients safely.
- [[Persistence (AOF)]] - How data survives server restarts.
- [[TTL & Expiry Mechanism]] - How keys expire and are cleaned up.
- [[Data Structures (List & Hash)]] - How we implemented Lists and Hashes using interfaces.

## Quick Links
- [Source Code](https://github.com/your-username/goredis)
- [Issues](https://github.com/your-username/goredis/issues)
- [Releases](https://github.com/your-username/goredis/releases)

## Core Stack
- **Language:** Go (Golang)
- **Networking:** Raw TCP (`net` package)
- **Concurrency:** `sync.RWMutex`, `sync/atomic`, `Goroutines`
- **Storage:** In-Memory Map + Disk-based AOF (Append-Only File)
