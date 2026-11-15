# TTL & Expiry Mechanism

Redis is famous for its ability to automatically delete keys after a certain time. goredis implements this feature using a combination of data structure design, lazy deletion, and background garbage collection.

## 1. The `Item` Struct
Instead of storing just a string as the value, we store an `Item` struct in our map:

    type Item struct {
        Value     string
        ExpiresAt time.Time
    }

If a key is meant to be permanent, `ExpiresAt` is set to the zero value of `time.Time`. If a TTL (Time-To-Live) is provided (e.g., `SET name sagar EX 20`), `ExpiresAt` is calculated as `time.Now().Add(20 * time.Second)`.

## 2. Lazy Deletion (On Access)
When a client requests a key using `GET` or `EXISTS`, the database first checks if the key has expired. 
If `time.Now().After(item.ExpiresAt)`, the database treats the key as if it doesn't exist, returning `(nil)` or `0` to the client.

## 3. Background Expiration Worker
Relying only on lazy deletion means expired keys would stay in RAM forever if they are never accessed again. To fix this, goredis runs a background Goroutine.

    func (db *Database) startExpirationWorker() {
        go func() {
            ticker := time.NewTicker(1 * time.Second)
            defer ticker.Stop()
            
            for range ticker.C {
                db.mu.Lock()
                now := time.Now()
                for k, v := range db.data {
                    if !v.ExpiresAt.IsZero() && now.After(v.ExpiresAt) {
                        delete(db.data, k)
                    }
                }
                db.mu.Unlock()
            }
        }()
    }

Every second, this worker wakes up, acquires a Write Lock, sweeps through the map, and deletes any expired keys.

## 4. Removing Expiration (`PERSIST`)
If a key already has an expiration and the user wants to make it permanent, the `PERSIST` command is used. This resets the `ExpiresAt` field back to the zero value.