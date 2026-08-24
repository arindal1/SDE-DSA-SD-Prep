# Caching 

> Caching is storing a copy of frequently accessed data in a faster storage layer, so that future requests for that data can be served quickly. It's the single most effective performance trick in system design - and also one of the easiest ways to introduce nasty bugs if you get it wrong.

## Table of Contents

- [The Problem This Solves](#-the-problem-this-solves)
- [The Core Idea](#-the-core-idea-in-plain-english)
- [How It Actually Works](#-how-it-actually-works)
  - [Cache Hits and Misses](#cache-hits-and-misses)
  - [Types of Caching](#types-of-caching)
  - [Caching Strategies](#caching-strategies)
  - [Eviction Policies](#eviction-policies)
- [Let's See It In Code (C++)](#-lets-see-it-in-code-c)
- [Cache Strategies Comparison](#-cache-strategies-comparison)
- [Common Mistakes & Gotchas](#-common-mistakes--gotchas)
- [When to Use It (and When Not To)](#-when-to-use-it-and-when-not-to)
- [TL;DR / Cheatsheet](#-tldr--cheatsheet)
- [Further Reading](#-further-reading)

---

## 🤔 The Problem This Solves

Your database is slow. Not because it's badly designed, but because every query involves disk I/O, network round trips, and sometimes complex joins. When your application reads the same data over and over - a user's profile, product details, configuration - hitting the database every time is wasteful and doesn't scale.

Caching solves this by keeping a copy of hot data in a faster layer closer to the application:

- **In-memory cache** (like Redis or Memcached) can serve reads in microseconds instead of milliseconds.
- **CDN edge cache** serves static assets from a server close to the user.
- **Browser cache** avoids network requests entirely.

The goal is to reduce latency, reduce load on the backend, and handle more traffic with the same infrastructure.

> [!NOTE]
> Caching is not just about speed - it's also about **availability**. If your database goes down, a cache with stale data can still serve requests, keeping your app online.

---

## 🧠 The Core Idea (in plain English)

**Mental model: a desk drawer for frequently used documents.**

Imagine you work in an office where all files are stored in a basement filing room (the database). Every time you need a file, you walk down to the basement, search, and bring it back. That's slow. So you put a small drawer on your desk (the cache) and keep copies of the files you use most often. When you need a file, you check the drawer first:

- If it's there, **cache hit** - you grab it instantly.
- If it's not, **cache miss** - you go to the basement, fetch the file, and place a copy in the drawer for next time (if there's room).

The drawer has limited space, so you need a rule for what to throw out when it's full - that's the **eviction policy** (like "throw out the file I haven't used in the longest time" - LRU).

Now imagine multiple people (application instances) sharing the same drawer (distributed cache) or each having their own (local cache). The principles are the same.

> [!TIP]
> If you remember only one thing: **caching is about putting copies of hot data closer to the consumer, and managing the trade-off between freshness and speed.**

---

## 🔍 How It Actually Works

### Cache Hits and Misses

The basic flow:

```mermaid
flowchart LR
    A[Request data] --> B{Is it in cache?}
    B -- Yes --> C[Cache Hit: return cached value]
    B -- No --> D[Cache Miss: fetch from source]
    D --> E[Store in cache]
    E --> F[Return data]
    C --> F
```

- **Cache hit ratio** = hits / (hits + misses). The higher, the better. A good hit ratio is often 90%+.
- **Cache miss** can be expensive because you pay the cost of both the source fetch and the cache write.
- **TTL (Time To Live)** determines how long a cached entry is considered valid.

### Types of Caching

Caching can happen at multiple layers of the stack:

| Layer | Where it lives | Example | Typical use |
|:------|:---------------|:--------|:------------|
| **Browser/Client** | User's device | HTTP cache headers, Service Workers | Static assets, API responses |
| **CDN Edge** | Global edge servers | Cloudflare, Akamai | Static files, images, videos, even HTML |
| **Application In-Memory** | Within the app process | C++ `std::unordered_map`, Guava Cache | Session data, computed results |
| **Distributed Cache** | Separate cluster shared by many app instances | Redis, Memcached | User sessions, database query results |
| **Database Cache** | Inside the DB engine | MySQL Query Cache, Postgres shared buffers | Frequently accessed rows, query plans |
| **Hardware/OS** | CPU caches, page cache | L1/L2/L3, OS file cache | Low-level, automatic |

> [!IMPORTANT]
> In system design, when people say "add a cache," they usually mean a **distributed cache** like Redis placed between the application and the database. But understanding all layers helps you choose the right one.

### Caching Strategies

These are the patterns that dictate **who reads/writes the cache and how**:

#### 1. Cache-Aside (Lazy Loading)

The application itself manages the cache: it checks the cache first; on miss, loads from the database and stores the result in the cache.

```mermaid
sequenceDiagram
    participant App
    participant Cache
    participant DB

    App->>Cache: Get(key)
    alt Cache hit
        Cache-->>App: value
    else Cache miss
        Cache-->>App: null
        App->>DB: Query
        DB-->>App: value
        App->>Cache: Set(key, value)
    end
```

- **Pros**: Simple, only caches what's actually used, flexible.
- **Cons**: Application code must handle both cache and DB; first request always misses; stale data possible.

#### 2. Read-Through

The cache sits between the app and the database. The app only talks to the cache. On a miss, the cache itself loads from the DB and returns.

- **Pros**: App logic simpler; cache always consistent with DB for reads.
- **Cons**: Requires a cache provider that supports it (e.g., Redis with a loader script, or a caching library with a loader).

#### 3. Write-Through

Every write goes to the cache first, then the cache synchronously writes to the database.

- **Pros**: Cache is always fresh; no stale reads.
- **Cons**: Higher write latency (two writes); only write-through if writes are not too frequent.

#### 4. Write-Back (Write-Behind)

Writes go to the cache first and return immediately. The cache asynchronously flushes to the database later.

- **Pros**: Very low write latency; good for write-heavy workloads.
- **Cons**: Risk of data loss if cache crashes before flush; complexity of handling failures.

#### 5. Write-Around

Writes bypass the cache and go directly to the database. Used with cache-aside to avoid filling the cache with data that won't be read soon.

- **Pros**: Cache stays lean; good for write-heavy data.
- **Cons**: Subsequent reads of that data will miss until cached again.

#### 6. Refresh-Ahead

The cache proactively refreshes hot entries before they expire, reducing expiration spikes.

- **Pros**: Reduces cache misses on hot data.
- **Cons**: Complexity, may refresh data that isn't needed.

### Eviction Policies

When the cache is full, you need to evict something. Common policies:

| Policy | Description | Pros | Cons |
|:-------|:------------|:-----|:-----|
| **LRU** (Least Recently Used) | Evict the item not accessed for the longest time | Simple, good for most workloads | Requires tracking access order; not optimal for some patterns |
| **LFU** (Least Frequently Used) | Evict the item with the lowest access count | Good for items with stable popularity | New items may be evicted too soon; complex counters |
| **FIFO** (First In, First Out) | Evict the oldest inserted item | Very simple | May evict hot items just because they are old |
| **TTL only** | Evict based on expiry time | No extra bookkeeping | May evict items that are still hot |
| **Random** | Evict a random item | Cheap, good for large caches | May evict popular items unpredictably |

> [!TIP]
> LRU is the most common and a good default. Modern caches like Redis also support approximations of LRU for efficiency. LFU is useful when some items are consistently popular over long periods.

---

## 💻 Let's See It In Code (C++)

### A Thread-Safe LRU Cache with TTL

This is the workhorse of many caching systems. It uses `std::unordered_map` and a `std::list` for O(1) access and O(1) eviction.

```cpp
#include <iostream>
#include <unordered_map>
#include <list>
#include <string>
#include <optional>
#include <mutex>
#include <chrono>

template <typename K, typename V>
class LRUCache {
    struct Entry {
        V value;
        std::chrono::steady_clock::time_point expiresAt;
    };

    size_t capacity;
    std::chrono::milliseconds ttl; // time to live for entries
    std::list<std::pair<K, Entry>> items; // front = most recent
    std::unordered_map<K, typename std::list<std::pair<K, Entry>>::iterator> lookup;
    mutable std::mutex mtx;

    bool isExpired(const Entry& e) const {
        return std::chrono::steady_clock::now() > e.expiresAt;
    }

    void evictExpired() {
        // Remove expired entries from the back (least recently used first)
        while (!items.empty() && isExpired(items.back().second)) {
            lookup.erase(items.back().first);
            items.pop_back();
        }
    }

public:
    LRUCache(size_t cap, std::chrono::milliseconds ttlMs = std::chrono::milliseconds(0))
        : capacity(cap), ttl(ttlMs) {}

    std::optional<V> get(const K& key) {
        std::lock_guard<std::mutex> lock(mtx);
        evictExpired();
        auto it = lookup.find(key);
        if (it == lookup.end()) return std::nullopt;
        // Move to front (most recently used)
        items.splice(items.begin(), items, it->second);
        return it->second->second.value;
    }

    void put(const K& key, const V& value) {
        std::lock_guard<std::mutex> lock(mtx);
        evictExpired();
        auto it = lookup.find(key);
        if (it != lookup.end()) {
            // Update existing
            it->second->second.value = value;
            it->second->second.expiresAt = (ttl.count() > 0)
                ? std::chrono::steady_clock::now() + ttl
                : std::chrono::steady_clock::time_point::max();
            items.splice(items.begin(), items, it->second);
            return;
        }
        // Insert new
        Entry entry;
        entry.value = value;
        entry.expiresAt = (ttl.count() > 0)
            ? std::chrono::steady_clock::now() + ttl
            : std::chrono::steady_clock::time_point::max();
        items.emplace_front(key, entry);
        lookup[key] = items.begin();
        // Evict if over capacity
        while (items.size() > capacity) {
            lookup.erase(items.back().first);
            items.pop_back();
        }
    }

    void remove(const K& key) {
        std::lock_guard<std::mutex> lock(mtx);
        auto it = lookup.find(key);
        if (it != lookup.end()) {
            items.erase(it->second);
            lookup.erase(it);
        }
    }

    size_t size() const {
        std::lock_guard<std::mutex> lock(mtx);
        return items.size();
    }
};

// Example usage
int main() {
    LRUCache<std::string, std::string> cache(2, std::chrono::seconds(10));
    cache.put("user:1", "Alice");
    cache.put("user:2", "Bob");

    auto v1 = cache.get("user:1");
    if (v1) std::cout << "user:1 = " << *v1 << "\n";

    cache.put("user:3", "Charlie"); // evicts user:2 (LRU)
    auto v2 = cache.get("user:2");
    if (!v2) std::cout << "user:2 was evicted\n";

    return 0;
}
```

### Cache-Aside Pattern with a Fake Database

This shows how an application would use the LRU cache to implement cache-aside.

```cpp
#include <iostream>
#include <string>
#include <unordered_map>
#include <chrono>
#include <optional>

// Include LRUCache from above (or include header)

class Database {
    std::unordered_map<std::string, std::string> data = {
        {"user:1", "Alice"},
        {"user:2", "Bob"},
        {"user:3", "Charlie"}
    };
public:
    std::optional<std::string> query(const std::string& key) {
        auto it = data.find(key);
        if (it != data.end()) return it->second;
        return std::nullopt;
    }
};

class CacheAsideService {
    Database db;
    LRUCache<std::string, std::string> cache;

public:
    CacheAsideService() : cache(10, std::chrono::seconds(30)) {}

    std::optional<std::string> getData(const std::string& key) {
        // 1. Check cache
        auto cached = cache.get(key);
        if (cached) {
            std::cout << "Cache hit for " << key << "\n";
            return cached;
        }
        // 2. Cache miss, fetch from DB
        std::cout << "Cache miss for " << key << "\n";
        auto dbVal = db.query(key);
        if (dbVal) {
            // 3. Store in cache
            cache.put(key, *dbVal);
        }
        return dbVal;
    }

    void updateData(const std::string& key, const std::string& value) {
        // In cache-aside, writes go to DB first, then invalidate cache
        // (Assume DB update happens here)
        // Then invalidate cache entry
        cache.remove(key);
        std::cout << "Updated " << key << " and invalidated cache\n";
    }
};

int main() {
    CacheAsideService service;
    auto v1 = service.getData("user:1"); // miss, then cached
    auto v2 = service.getData("user:1"); // hit
    service.updateData("user:1", "Alicia");
    auto v3 = service.getData("user:1"); // miss again, fetch fresh
    return 0;
}
```

> [!TIP]
> In real distributed caches like Redis, you'd use a client library (e.g., `hiredis` for C++) and implement the same patterns. But the logic remains identical: check cache, fetch from DB, write cache.

---

## ⚖️ Cache Strategies Comparison

| Strategy | Who reads cache? | Who writes cache? | Data freshness | Write latency | Complexity | Use case |
|:---------|:-----------------|:------------------|:---------------|:--------------|:-----------|:---------|
| **Cache-Aside** | Application | Application | Can be stale | Low | Medium | Most common, flexible |
| **Read-Through** | Cache | Cache | Usually fresh | Low | High (requires loader) | Consistent reads, app simplicity |
| **Write-Through** | Cache/App | Cache | Always fresh | High | Low | Write + read consistency needed |
| **Write-Back** | Cache/App | Cache (async to DB) | Eventually consistent | Very low | High | Write-heavy, can tolerate loss window |
| **Write-Around** | Cache (with cache-aside) | Application writes to DB directly | Stale for reads until re-cached | Low | Low | Write-heavy with rare reads |
| **Refresh-Ahead** | Cache | Cache (pre-fetch) | Fresh for hot items | Low | High | Hot data that expires often |

---

## ⚠️ Common Mistakes & Gotchas

These are the ones that have caused real incidents.

> [!WARNING]
> **1. Thundering Herd (Cache Stampede).**
> When a hot cache entry expires, thousands of requests may hit the database simultaneously to repopulate it. Use request collapsing (only one request goes to DB, others wait) or set a jitter on TTL.

> [!WARNING]
> **2. Cache Penetration.**
> Requests for non-existent data (e.g., negative IDs) always miss and hit the database. Use caching of empty results with a short TTL or request filtering.

> [!WARNING]
> **3. Cache Avalanche.**
> Many cache entries expire at the same time, causing a huge load on the DB. Add a random jitter to TTLs or stagger expiration.

> [!WARNING]
> **4. Hot Key Problem.**
> A single cache key (e.g., a celebrity profile) receives massive traffic. The cache node holding that key becomes a bottleneck. Use local replicas or sharding.

> [!WARNING]
> **5. Stale Data / Cache Invalidation.**
> The hardest problem in caching. If you update the database but forget to invalidate the cache, users see old data. Always invalidate on write; consider using versioned keys.

> [!WARNING]
> **6. Over-caching.**
> Caching too much can consume memory and cause the cache itself to slow down. Cache only what's actually hot and has a reasonable hit ratio.

> [!WARNING]
> **7. Serialization cost.**
> Storing complex objects in cache requires serialization/deserialization, which adds CPU overhead. Keep cached values simple (strings, JSON) or use binary formats efficiently.

> [!WARNING]
> **8. Not setting TTLs.**
> Without a TTL, cached data can linger forever, causing memory leaks and stale data. Always set a TTL, even if long.

> [!WARNING]
> **9. Ignoring cache consistency with distributed caches.**
> If you have multiple application instances, local caches become inconsistent. Prefer a shared distributed cache for shared data.

---

## ✅ When to Use It (and When Not To)

### Use caching when:

- You have **read-heavy workloads** with high read-to-write ratio.
- Your backend is slow (high latency) or expensive (cost per query).
- You have **hot data** that is accessed frequently by many users.
- You need to **protect the database** from traffic spikes.
- You can tolerate **some staleness** (eventual consistency).

### Don't use caching when:

- Your data changes **very frequently** and reads must always be fresh.
- You have **write-heavy** workloads with few reads (caching doesn't help).
- Your data is **highly personalized** and can't be shared across users.
- You have strict memory limits and the cache would evict itself constantly.
- Your application is simple and the database is already fast enough (premature optimization).

---

## 📝 TL;DR / Cheatsheet

**What it is:** Storing copies of hot data in a faster layer to reduce latency and backend load.

**Core concepts:**
- Cache hit/miss, TTL, eviction policies.
- Types: client, CDN, in-memory, distributed, database.
- Strategies: Cache-aside, read-through, write-through, write-back, write-around, refresh-ahead.
- Eviction: LRU (common default), LFU, FIFO, TTL.

**C++ essentials:**
- LRU cache using `std::list` + `std::unordered_map`.
- Implement cache-aside: check cache → fetch DB → store cache.
- Use mutex for thread safety.

**Key gotchas:**
- Thundering herd, penetration, avalanche, hot key, stale data.
- Always set TTL and invalidate on write.
- Choose the right strategy based on read/write pattern.

### Self-check

- [ ] Can you explain the difference between cache-aside and read-through?
- [ ] What is the thundering herd problem, and how do you prevent it?
- [ ] How does LRU eviction work?
- [ ] When would you use write-back vs write-through?
- [ ] Why is cache invalidation so hard?

---

## 🔗 Further Reading

- [Redis Documentation](https://redis.io/documentation) - most popular distributed cache
- [Memcached Wiki](https://memcached.org/) - simple high-performance cache
- [Cache-Aside Pattern by Microsoft](https://docs.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
- [Caching Strategies by AWS](https://aws.amazon.com/caching/)
- [High Performance Browser Networking](https://hpbn.co/) - chapter on HTTP caching
- [Designing Data-Intensive Applications](https://dataintensive.net/) - chapter on caching and replication

---

<details>
<summary>🙋 "Wait, what's the difference between a local cache and a distributed cache?" (click to expand)</summary>

A **local cache** lives within a single application process and is accessible only to that instance. It's fast (no network) but can become inconsistent if multiple instances have different data. A **distributed cache** (like Redis) is a separate cluster shared by all instances. It's slightly slower (network hop) but provides consistency and scales memory. Many systems use both: local cache for very hot, static data; distributed cache for shared state.
</details>