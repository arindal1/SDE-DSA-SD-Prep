
# Databases

> A database is where your application's state lives. In system design, choosing the right database, indexing the right columns, and sharding at the right time is the difference between a system that scales beautifully and one that collapses at 2 a.m. on a Saturday.

## Table of Contents

- [The Problem This Solves](#-the-problem-this-solves)
- [The Core Idea](#-the-core-idea-in-plain-english)
- [How It Actually Works](#-how-it-actually-works)
- [Let's See It In Code (C++)](#-lets-see-it-in-code-c)
- [SQL vs NoSQL vs NewSQL](#-sql-vs-nosql-vs-newsql)
- [Replication vs Sharding](#-replication-vs-sharding)
- [Common Mistakes & Gotchas](#-common-mistakes--gotchas)
- [When to Use It (and When Not To)](#-when-to-use-it-and-when-not-to)
- [TL;DR / Cheatsheet](#-tldr--cheatsheet)
- [Further Reading](#-further-reading)

---

## 🤔 The Problem This Solves

Imagine your app needs to store users, orders, products, and inventory. You could stuff everything into JSON files, but then you'd have to write code for every query, handle concurrency yourself, and search through megabytes of data for a single record. You'd also have no transactions, no indexes, and no way to scale beyond one disk.

Databases solve this by giving you:

- **Durability**: data survives crashes and restarts.
- **Structured access**: query with SQL or a query language.
- **Indexing**: fast lookups without scanning everything.
- **Concurrency control**: multiple clients reading and writing safely.
- **Scaling primitives**: replication and sharding to handle growth.

> [!NOTE]
> "Database" can mean a full relational system like PostgreSQL, a document store like MongoDB, a key-value store like Redis, or even an embedded engine like SQLite. The HLD perspective is about how to choose and scale these systems for your specific workloads.

---

## 🧠 The Core Idea (in plain English)

**Mental model: a warehouse with a catalog.**

Think of a database as a huge warehouse of records. The warehouse has a **catalog** (index) that tells you exactly which shelf a given record is on, so you don't have to walk every aisle. It also has **replicas** - backup warehouses in other cities that keep copies of the same inventory. If one warehouse catches fire (crash), another takes over. And it has **shards** - splitting the inventory across multiple smaller warehouses so no single warehouse gets too crowded.

The core trade-off in databases: **consistency vs availability vs partition tolerance** (the CAP theorem). You can't have all three perfectly in a distributed system. Understanding which two your workload needs is the foundation of every database decision.

> [!TIP]
> If you remember only one thing: **databases give you durability, indexing, and concurrency; scaling them means mastering replication and sharding.**

---

## 🔍 How It Actually Works

### [SQL](/02.system_design/02.High_Level_Design/10.Databases/01.RDMS.md) vs [NoSQL](/02.system_design/02.High_Level_Design/10.Databases/02.NoSQL.md)

| Aspect | SQL (Relational) | NoSQL |
|:-------|:-----------------|:------|
| **Data model** | Tables, rows, fixed schema | Documents, key-value, graphs, column-family |
| **Query language** | SQL (declarative, joins) | Varies (MongoDB query, Redis commands, etc.) |
| **Schema** | Strict, enforced | Flexible / schema-less |
| **Transactions** | ACID, strong | Often BASE, eventual consistency (some support ACID) |
| **Scaling** | Vertical first, then sharding | Horizontal scaling built-in |
| **Examples** | PostgreSQL, MySQL, SQL Server | MongoDB, Cassandra, Redis, DynamoDB |
| **Best for** | Complex queries, relationships, integrity | High velocity, flexible schema, simple access patterns |

**Plain English:** SQL is like a librarian who enforces every book is categorized and allows complex cross-referencing. NoSQL is like a card catalog that's faster but doesn't care about relationships.

### ACID and BASE

- **ACID**: Atomicity (all or nothing), Consistency (valid state), Isolation (concurrent transactions don't interfere), Durability (committed data survives). The gold standard for correctness.
- **BASE**: Basically Available, Soft state, Eventually consistent. Used by many NoSQL systems to prioritize availability and performance.

> [!IMPORTANT]
> NoSQL databases like DynamoDB can support ACID for single items or limited transactions, but not across the whole distributed dataset the way a sharded relational database can.

### Indexing

Indexes are the catalogs. Without them, a query scans the entire table. With them, lookups go from O(n) to O(log n) or even O(1).

| Index Type | How it works | Use case | Example |
|:-----------|:-------------|:---------|:--------|
| **B-tree** | Balanced tree, sorted keys, range scans | Equality and range queries | PostgreSQL default, MySQL InnoDB |
| **Hash** | Hash table, exact match only | Equality only, no range | Redis, some NoSQL |
| **LSM-tree** | Log-Structured Merge tree, write-optimized, compacts over time | High write throughput | Cassandra, RocksDB, LevelDB |
| **Full-text** | Inverted index, tokenizes words | Search inside text | Elasticsearch, PostgreSQL `tsvector` |

> [!TIP]
> Indexes speed up reads but slow down writes (every insert/update must also update the index). Don't index every column - index the ones you actually query by.

### Replication

Replication keeps copies of the same data on multiple servers for availability and durability.

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Primary (Master)
    participant R1 as Replica 1
    participant R2 as Replica 2

    C->>M: Write (INSERT)
    M->>R1: Replicate (async/sync)
    M->>R2: Replicate (async/sync)
    M-->>C: Acknowledgment
    C->>R1: Read (if async, may be stale)
```

| Replication Model | Description | Pros | Cons |
|:------------------|:------------|:-----|:-----|
| **Single leader (master-slave)** | One primary handles writes; replicas serve reads | Simple, read scaling | Write bottleneck, failover complexity |
| **Multi-leader (master-master)** | Multiple primaries accept writes | High availability across regions | Conflict resolution hard |
| **Leaderless** | Any node can accept writes; quorum-based consistency | High availability, no single point | Complex consistency tuning |

### Sharding / Partitioning

Sharding splits data across multiple servers, each holding a subset. This is how you scale writes beyond a single machine.

```mermaid
flowchart LR
    A[Key: user:123] --> B[Hash function]
    B --> C[Shard 0]
    B --> D[Shard 1]
    B --> E[Shard 2]
    D --> F[Contains user:123 data]
```

| Sharding Strategy | How it works | Pros | Cons |
|:------------------|:-------------|:-----|:-----|
| **Hash-based** | Hash(key) % N picks shard | Uniform distribution | Adding shard requires rehashing all keys |
| **Range-based** | Ranges of key space per shard | Efficient range scans | Hotspots if ranges uneven |
| **Directory-based** | Lookup table maps key to shard | Flexible, no rehash on scale | Extra lookup overhead |

**Consistent hashing** (covered in previous notes) is often used for hash-based sharding because it minimizes data movement when shards are added or removed.

### Connection Pooling

Databases can only handle a finite number of concurrent connections (e.g., PostgreSQL default is 100). Opening a new connection per request is expensive. A **connection pool** reuses a set of open connections, handing them out and returning them.

```mermaid
flowchart LR
    A[Application] --> B[Connection Pool]
    B --> C[(Database)]
    B -- "conn 1 busy" --> C
    B -- "conn 2 idle" --> C
    B -- "conn 3 idle" --> C
```

---

## 💻 Let's See It In Code (C++)

### A hash-sharded key-value store (simplified)

This code shows how a sharded database routes keys to shards and handles concurrent access per shard.

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <unordered_map>
#include <mutex>
#include <functional>
#include <optional>

class ShardedDatabase {
    size_t numShards;
    std::vector<std::unordered_map<std::string, std::string>> shards;
    std::vector<std::mutex> shardLocks;

    size_t shardFor(const std::string& key) const {
        std::hash<std::string> hasher;
        return hasher(key) % numShards;
    }

public:
    explicit ShardedDatabase(size_t n) : numShards(n), shards(n), shardLocks(n) {}

    void put(const std::string& key, const std::string& value) {
        size_t shard = shardFor(key);
        std::lock_guard<std::mutex> lock(shardLocks[shard]);
        shards[shard][key] = value;
    }

    std::optional<std::string> get(const std::string& key) {
        size_t shard = shardFor(key);
        std::lock_guard<std::mutex> lock(shardLocks[shard]);
        auto it = shards[shard].find(key);
        if (it != shards[shard].end()) {
            return it->second;
        }
        return std::nullopt;
    }

    void remove(const std::string& key) {
        size_t shard = shardFor(key);
        std::lock_guard<std::mutex> lock(shardLocks[shard]);
        shards[shard].erase(key);
    }

    size_t getShardIndex(const std::string& key) const {
        return shardFor(key);
    }
};

// Usage
int main() {
    ShardedDatabase db(4);  // 4 shards

    db.put("user:1001", "Alice");
    db.put("user:1002", "Bob");
    db.put("product:500", "Laptop");

    auto user = db.get("user:1001");
    if (user) std::cout << "user:1001 -> " << *user << "\n";

    std::cout << "Key 'user:1001' lives on shard " << db.getShardIndex("user:1001") << "\n";
    return 0;
}
```

> [!NOTE]
> In production, each shard would be a separate database server, not just an in-memory map. But the routing logic - hash key → pick shard → lock per shard - is exactly how real sharded systems work.

### A simple connection pool

Opening a database connection per request is a classic mistake. Here's a minimal thread-safe connection pool:

```cpp
#include <queue>
#include <mutex>
#include <condition_variable>
#include <memory>
#include <string>
#include <functional>

struct Connection {
    // In real life, this would wrap a DB connection (e.g., pqxx, mysql)
    std::string connId;
    bool inUse = false;
};

class ConnectionPool {
    std::vector<std::unique_ptr<Connection>> connections;
    std::queue<Connection*> available;
    std::mutex mtx;
    std::condition_variable cv;
    size_t maxSize;

public:
    ConnectionPool(size_t size, const std::string& prefix) : maxSize(size) {
        for (size_t i = 0; i < size; ++i) {
            auto conn = std::make_unique<Connection>();
            conn->connId = prefix + "-" + std::to_string(i);
            available.push(conn.get());
            connections.push_back(std::move(conn));
        }
    }

    // Acquire a connection; blocks if none available
    Connection* acquire() {
        std::unique_lock<std::mutex> lock(mtx);
        cv.wait(lock, [this] { return !available.empty(); });
        Connection* conn = available.front();
        available.pop();
        conn->inUse = true;
        return conn;
    }

    void release(Connection* conn) {
        {
            std::lock_guard<std::mutex> lock(mtx);
            conn->inUse = false;
            available.push(conn);
        }
        cv.notify_one();
    }

    size_t availableCount() {
        std::lock_guard<std::mutex> lock(mtx);
        return available.size();
    }
};

// Usage
int main() {
    ConnectionPool pool(3, "db");
    Connection* c1 = pool.acquire();
    Connection* c2 = pool.acquire();
    // c3 = pool.acquire(); // would block if pool exhausted
    pool.release(c1);
    // pool.acquire() now returns c1
    return 0;
}
```

---

## ⚖️ SQL vs NoSQL vs NewSQL

| Feature | SQL | NoSQL | NewSQL |
|:--------|:----|:------|:-------|
| **ACID transactions** | Yes | Limited (some do) | Yes |
| **Horizontal scaling** | Harder, manual sharding | Built-in | Automatic |
| **Schema flexibility** | Rigid | Flexible | Mostly rigid |
| **Query richness** | High (joins, subqueries) | Low to medium | High (SQL) |
| **Examples** | PostgreSQL, MySQL | MongoDB, Cassandra | CockroachDB, TiDB, Google Spanner |
| **Best for** | Complex relational data, strong consistency | High write throughput, simple access | Both: horizontal scale + ACID + SQL |

**Plain English:** NewSQL tries to give you the best of both worlds: SQL's ACID guarantees with NoSQL's horizontal scalability. It's achieved using consensus protocols (Raft/Paxos) and clever partitioning.

---

## ⚖️ Replication vs Sharding

| Feature | Replication | Sharding |
|:--------|:------------|:---------|
| **Purpose** | High availability, read scaling | Write scaling, data distribution |
| **Data** | Copies of the entire dataset on each replica | Different subset of data on each shard |
| **Write path** | Only one primary (or multi-leader) | Each shard handles its own writes |
| **Read path** | Read from replicas | Query routed to appropriate shard |
| **Example** | PostgreSQL streaming replication | Cassandra partitioning, MongoDB sharded cluster |
| **Used together?** | Yes, almost always: each shard is replicated for HA | Usually yes |

---

## ⚠️ Common Mistakes & Gotchas

> [!WARNING]
> **1. Not indexing the right columns.**
> The most common performance killer. A query on a non-indexed column does a full table scan, which works fine at 10k rows and dies at 10M rows. Use `EXPLAIN` to see your query plan.

> [!WARNING]
> **2. Over-indexing.**
> Every index consumes storage and slows down writes. Index only columns you actually filter or sort by. Too many indexes on a write-heavy table will hurt.

> [!WARNING]
> **3. Running without backups.**
> Replication is not a backup - if you accidentally `DELETE` rows, that deletion replicates to replicas too. Have periodic point-in-time backups and test restoration.

> [!WARNING]
> **4. Using N+1 query patterns.**
> Fetching a list of users, then issuing a separate query for each user's orders is an N+1 disaster. Use joins or batch queries. This applies to both SQL and NoSQL.

> [!WARNING]
> **5. Forgetting connection limits.**
> Opening a new DB connection for every request can exhaust the database's `max_connections` and take down the whole system. Always use a connection pool sized appropriately.

> [!WARNING]
> **6. Sharding too early or too late.**
> Sharding adds enormous operational complexity. Don't shard until you actually need write throughput beyond a single server. But if you wait too long, the migration is painful. Plan the shard key early, but deploy sharding when needed.

> [!WARNING]
> **7. Choosing the wrong shard key.**
> If you shard on a key with a hot spot (e.g., user ID of a celebrity), one shard gets overloaded. Choose a key that distributes evenly and is used in most queries.

> [!WARNING]
> **8. Ignoring replication lag.**
> In asynchronous replication, replicas can be seconds behind the primary. If you read from a replica immediately after writing, you might see stale data. Use read-after-write consistency patterns when necessary.

---

## ✅ When to Use It (and When Not To)

### Use a relational (SQL) database when:

- You need **ACID transactions** across multiple rows/tables.
- Your data has **relationships** (users, orders, products) and you run complex joins.
- Your schema is **stable** and well-understood.
- You need **strong consistency** (banking, inventory, financial systems).

### Use NoSQL when:

- You have **high write throughput** and low latency requirements.
- Your data model is **flexible or evolving** (documents, JSON).
- You have **simple access patterns** (get by key, get by user ID).
- You need **horizontal scaling** built-in from day one.

### Use NewSQL when:

- You need **both ACID guarantees and horizontal scalability**.
- You want a **MySQL/PostgreSQL-compatible** interface with automatic sharding.

---

## 📝 TL;DR / Cheatsheet

**What it is:** The durable, structured store for your application's data.

**Key concepts:**
- **SQL vs NoSQL**: relational with ACID vs flexible with horizontal scaling.
- **ACID**: Atomicity, Consistency, Isolation, Durability.
- **BASE**: Basically Available, Soft state, Eventually consistent.
- **Indexing**: B-tree for range, hash for equality, LSM for write-heavy.
- **Replication**: copies for availability and read scaling.
- **Sharding**: partitions for write scaling and data distribution.
- **Connection pooling**: reuse connections to avoid resource exhaustion.

**C++ essentials:**
- Sharding = hash key → route to shard with per-shard mutex.
- Connection pool = queue + mutex + condition_variable.
- Use `std::hash` or consistent hashing for shard distribution.

### Self-check

- [ ] What's the difference between SQL and NoSQL? When would you pick each?
- [ ] How does B-tree indexing speed up lookups?
- [ ] What's the difference between replication and sharding?
- [ ] What is the CAP theorem, and how does it affect database choice?
- [ ] Why is a connection pool important, and how would you implement one?
- [ ] What's an N+1 query, and how do you avoid it?

---

## 🔗 Further Reading

- [Designing Data-Intensive Applications](https://dataintensive.net/) by Martin Kleppmann - the definitive book on databases and distributed systems
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [MongoDB Manual](https://www.mongodb.com/docs/)
- [Cassandra Architecture](https://cassandra.apache.org/doc/latest/cassandra/architecture/)
- [CockroachDB Docs](https://www.cockroachlabs.com/docs/)
- [Use the Index, Luke](https://use-the-index-luke.com/) - free SQL indexing guide
- [CAP Theorem Explained](https://www.ibm.com/cloud/learn/cap-theorem)

---

<details>
<summary>🙋 "Wait, can you have both ACID and horizontal scaling in NoSQL?" (click to expand)</summary>

Some NoSQL databases support ACID transactions within a single shard or a single document, but not across the whole distributed dataset. If you need full ACID across shards with horizontal scaling, that's what NewSQL systems like CockroachDB or TiDB are built for. They use distributed consensus (Raft/Paxos) to ensure atomicity across nodes, at the cost of higher latency for writes.
</details>