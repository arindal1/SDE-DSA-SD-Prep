# CDNs - Content Delivery Networks

> A CDN (Content Delivery Network) is a bunch of servers spread around the world that store copies of your content and serve it to users from the closest one. Instead of every request hitting your origin server in Virginia, a user in Tokyo gets the same files from a server in Tokyo - which makes everything feel way faster.

## Table of Contents

- [The Problem This Solves](#-the-problem-this-solves)
- [The Core Idea](#-the-core-idea-in-plain-english)
- [How It Actually Works](#-how-it-actually-works)
- [Let's See It In Code (C++)](#-lets-see-it-in-code-c)
- [Pull CDN vs Push CDN](#-pull-cdn-vs-push-cdn)
- [Common Mistakes & Gotchas](#-common-mistakes--gotchas)
- [When to Use It (and When Not To)](#-when-to-use-it-and-when-not-to)
- [TL;DR / Cheatsheet](#-tldr--cheatsheet)
- [Further Reading](#-further-reading)

---

## 🤔 The Problem This Solves

Imagine you host a website on a single server in Ashburn, Virginia. A user in Sydney, Australia, requests your homepage. The request has to travel halfway around the world - through undersea cables, across routers, maybe 150ms each way just for the network latency. That's before your server even starts processing. If your page has 50 images, CSS, and JavaScript files, that latency adds up. Users bounce.

You could deploy servers in every region, but that's insanely expensive and complicated. CDNs solve this by letting a third party place **edge servers** (also called **points of presence**, or PoPs) in hundreds of cities worldwide, and they cache your static content on those servers. When a user requests your content, they're served from the edge server closest to them - often just a few milliseconds away.

It's not just about speed. CDNs also:

- **Reduce load on your origin server** - the origin only sees cache misses, not every request.
- **Absorb DDoS attacks** - the CDN's distributed network can absorb traffic spikes and filter malicious requests.
- **Improve reliability** - if your origin goes down, the CDN can still serve cached content from its edges.
- **Reduce bandwidth costs** - you pay for less origin egress because content is served from edge caches.

> [!NOTE]
> CDNs originally focused on static files (images, CSS, JS), but modern CDNs can also cache dynamic content, accelerate APIs, and even run serverless functions at the edge.

---

## 🧠 The Core Idea (in plain English)

**Mental model: local library branches instead of one central library.**

Think of your origin server as the only library in the country, and every time someone wants a book, they have to travel to that one library. Slow and expensive. A CDN is like opening thousands of small branch libraries in every town. Each branch keeps copies of the most popular books. When a local wants a book, they go to their branch. If the branch has it, great - fast. If not, the branch orders it from the central library (that's a cache miss), and then keeps a copy for future readers.

That's exactly how a CDN works:

- **Edge servers** are the local branches.
- **Cached content** are the popular books.
- **Origin server** is the central library.
- **Cache miss** is when a branch has to fetch from the origin.

The key insight: **most web traffic is repetitive** - the same images, scripts, and stylesheets are requested by millions of users. By storing copies close to users, you avoid re-fetching the same thing from far away.

> [!TIP]
> If you remember only one thing: a CDN is a globally distributed cache that serves content from the closest location, so users get fast responses and your origin stays healthy.

---

## 🔍 How It Actually Works

### The request flow with a CDN

```mermaid
sequenceDiagram
    participant U as User (Tokyo)
    participant E as CDN Edge (Tokyo)
    participant O as Origin (Virginia)

    U->>E: GET /image.jpg
    E-->>E: Check local cache
    alt Cache hit
        E-->>U: Return image.jpg (fast!)
    else Cache miss
        E->>O: GET /image.jpg
        O-->>E: Return image.jpg
        E-->>U: Return image.jpg
        E-->>E: Store in cache (for next time)
    end
```

The user never talks to the origin directly. The CDN edge server sits in front and handles the request. On the first request (cache miss), the edge fetches from the origin, serves the user, and stores a local copy. On subsequent requests, it serves directly from cache.

### How does the user get routed to the nearest edge?

CDNs use **DNS-based routing** (usually with Anycast). When a user requests `cdn.example.com`, the DNS resolver returns the IP address of the closest edge server. Modern CDNs use **Anycast** - the same IP address is announced from many locations, and the internet's routing protocol (BGP) automatically sends the user's traffic to the nearest location. It's elegant: one IP, many physical servers.

### Caching and TTL

Every cached object has a **TTL (Time To Live)** - how long the edge server should consider the cached copy valid. The origin controls TTL via HTTP headers:

- `Cache-Control: max-age=3600` - cache for one hour.
- `Cache-Control: no-cache` - must revalidate before serving.
- `Cache-Control: no-store` - never cache.

When the TTL expires, the edge will either re-fetch from origin or, if `ETag`/`Last-Modified` are present, send a conditional request (`If-None-Match`) to check if the object changed. If unchanged (304 Not Modified), it can reuse the cached copy and reset the TTL - saving bandwidth.

### What can be cached?

- **Static files**: images, CSS, JavaScript, fonts, videos.
- **API responses** (if marked cacheable): some JSON endpoints, especially public data.
- **Whole pages** (HTML) - for logged-out users, often cacheable.
- **Streaming media**: video segments, audio.

> [!WARNING]
> You should never cache personalized content (user data, shopping carts, private messages) unless you know what you're doing. Serving cached private data to the wrong user is a security disaster. Use `Cache-Control: private, no-store` for those.

---

## 💻 Let's See It In Code (C++)

A CDN edge server is essentially a reverse proxy with a fast cache. Let's build a minimal C++ example: an **LRU (Least Recently Used) cache** - the data structure that CDN edge servers use to decide what to keep when they run out of space. Then we'll wrap it in a `PullCDN` class that simulates the pull-through behavior.

### A simple LRU cache in C++

```cpp
#include <unordered_map>
#include <list>
#include <string>
#include <optional>

template <typename K, typename V>
class LRUCache {
    size_t capacity;
    std::list<std::pair<K, V>> items;          // most recent at front
    std::unordered_map<K, typename std::list<std::pair<K, V>>::iterator> lookup;

public:
    explicit LRUCache(size_t cap) : capacity(cap) {}

    std::optional<V> get(const K& key) {
        auto it = lookup.find(key);
        if (it == lookup.end()) {
            return std::nullopt; // cache miss
        }
        // Move to front (most recently used)
        items.splice(items.begin(), items, it->second);
        return it->second->second;
    }

    void put(const K& key, const V& value) {
        auto it = lookup.find(key);
        if (it != lookup.end()) {
            // Update existing entry
            it->second->second = value;
            items.splice(items.begin(), items, it->second);
            return;
        }
        if (items.size() >= capacity) {
            // Evict least recently used (back of list)
            auto last = items.back();
            lookup.erase(last.first);
            items.pop_back();
        }
        items.emplace_front(key, value);
        lookup[key] = items.begin();
    }

    bool contains(const K& key) const {
        return lookup.find(key) != lookup.end();
    }

    size_t size() const { return items.size(); }
};
```

This is the workhorse of CDN edge caching. It stores key-value pairs (e.g., URL → response body) and evicts the least recently used entry when capacity is full.

### Simulating a Pull CDN with the LRU cache

```cpp
#include <iostream>
#include <string>
#include <unordered_map>

// Simulated origin server that returns content for a given URL
class OriginServer {
    std::unordered_map<std::string, std::string> storage;
public:
    void store(const std::string& url, const std::string& content) {
        storage[url] = content;
    }
    std::optional<std::string> fetch(const std::string& url) const {
        auto it = storage.find(url);
        if (it != storage.end()) {
            return it->second;
        }
        return std::nullopt;
    }
};

// Pull CDN edge server: uses LRU cache to serve content, fetching from origin on miss
class PullCDN {
    OriginServer origin;
    LRUCache<std::string, std::string> cache;
    size_t originRequests = 0;
    size_t cacheHits = 0;

public:
    PullCDN(size_t cacheCapacity) : cache(cacheCapacity) {}

    void setOrigin(const OriginServer& o) { origin = o; }

    std::optional<std::string> get(const std::string& url) {
        auto cached = cache.get(url);
        if (cached) {
            cacheHits++;
            return cached;
        }
        // Cache miss: fetch from origin
        auto content = origin.fetch(url);
        if (content) {
            cache.put(url, *content);
            originRequests++;
        }
        return content;
    }

    void stats() const {
        std::cout << "Origin requests: " << originRequests
                  << ", Cache hits: " << cacheHits
                  << ", Cache size: " << cache.size() << "\n";
    }
};

int main() {
    OriginServer origin;
    origin.store("/index.html", "<html>Welcome</html>");
    origin.store("/style.css", "body { color: blue; }");
    origin.store("/image.jpg", "binary-image-data");

    PullCDN edge(2); // cache capacity of 2 items
    edge.setOrigin(origin);

    // First access: cache miss, fetch from origin
    auto r1 = edge.get("/index.html");
    // Second access: cache hit
    auto r2 = edge.get("/index.html");
    // Access another file: cache miss
    auto r3 = edge.get("/style.css");
    // Access third file: cache miss, evicts least recently used ("/index.html" if not accessed again)
    auto r4 = edge.get("/image.jpg");
    // Access "/index.html" again: cache miss because it was evicted
    auto r5 = edge.get("/index.html");

    edge.stats(); // Origin requests: 3, Cache hits: 1
    return 0;
}
```

> [!TIP]
> Real CDN edge servers use multi-threaded, high-performance caches (often in-memory, sometimes with SSD tiers), but the logic is the same: check cache → serve if hit → fetch from origin if miss → store in cache for future requests.

### Push CDN simulation (uploading content to edges proactively)

```cpp
#include <iostream>
#include <vector>
#include <unordered_map>

// Simulate pushing content to all edges before any user request
class PushCDN {
    std::unordered_map<std::string, std::string> edgeCache;
public:
    // "Push" a file to the edge (this would replicate to all PoPs in reality)
    void push(const std::string& url, const std::string& content) {
        edgeCache[url] = content;
        std::cout << "Pushed '" << url << "' to edge (" << content.size() << " bytes)\n";
    }

    std::optional<std::string> get(const std::string& url) {
        auto it = edgeCache.find(url);
        if (it != edgeCache.end()) {
            return it->second;
        }
        return std::nullopt; // not present; would fall back to origin
    }
};

int main() {
    PushCDN cdn;
    cdn.push("/videos/intro.mp4", "video-binary-data-here");
    cdn.push("/images/logo.png", "png-data");
    // No origin fetch needed on first user request because content already on edge
    auto v = cdn.get("/videos/intro.mp4");
    // ...
}
```

Push CDNs require you to upload content to the CDN before it's requested. This is common for large media files, software downloads, or when you want to guarantee edge presence before a big launch.

---

## ⚖️ Pull CDN vs Push CDN

| Feature | Pull CDN | Push CDN |
|:--------|:---------|:---------|
| **How content gets to edges** | Automatically on first request (cache miss) | Manually uploaded by you (via API or FTP) |
| **Best for** | Websites with many small files, unpredictable requests | Large files, software downloads, media, when you know what will be requested |
| **Origin load on first request** | High (cache miss) | None (content already on edge) |
| **Storage management** | Automatic: edge stores popular content based on TTL and cache policies | You control what's stored; you must manage uploads and deletions |
| **Ease of setup** | Very easy: point DNS, set TTL headers | More work: need to push content before it's needed |
| **Examples** | Cloudflare, AWS CloudFront (pull mode), Akamai | AWS CloudFront (invalidation/push via S3), Fastly (instant purge), traditional CDN like Limelight |

**Plain English:** Pull CDNs are like a library that orders a book from the central library when a patron first requests it. Push CDNs are like pre-stocking the local branch with books before anyone asks.

> [!IMPORTANT]
> Most modern CDNs support both models. You can use pull for your web assets (CSS, JS, images) and push for large video files or software binaries.

---

## ⚠️ Common Mistakes & Gotchas

These come from real production experience.

> [!WARNING]
> **1. Caching personalized content by mistake.**
> If a CDN caches a response containing `Set-Cookie` or user-specific data, subsequent visitors may receive someone else's data. Always use `Cache-Control: private` and vary on cookies for authenticated pages.

> [!WARNING]
> **2. Not setting proper TTLs or cache headers.**
> Without `Cache-Control` headers, CDNs may cache too long or not at all. For static assets with hashed filenames (e.g., `app.1a2b3c.js`), you can cache for a year. For dynamic pages, set short TTLs or `no-cache`.

> [!WARNING]
> **3. Cache invalidation is hard.**
> Even with `Cache-Control: max-age=0`, cached objects may persist until TTL expires. Purging (invalidation) across hundreds of edge servers takes time. For instant changes, use versioned URLs (e.g., `app.v2.js`) so the new URL is fetched fresh.

> [!WARNING]
> **4. Ignoring the origin shield.**
> If you have many edge servers, they may all miss at the same time and hammer your origin. An **origin shield** (an intermediate cache layer) reduces this. Most CDNs offer it; use it.

> [!WARNING]
> **5. Not compressing or optimizing content before CDN delivery.**
> CDNs can compress (gzip, brotli) and minify, but if you don't configure it, you're missing performance gains.

> [!WARNING]
> **6. Forgetting about HTTPS at the edge.**
> Terminating TLS at the edge reduces load on origin but you must ensure certificates are installed and auto-renewed. Misconfigured TLS can break your site.

> [!WARNING]
> **7. Over-caching dynamic API responses.**
> APIs that depend on user location, time, or personalized data must not be cached globally. Use `Vary: Authorization, Cookie` or `Cache-Control: private`.

---

## ✅ When to Use It (and When Not To)

### Use a CDN when:

- You have a **global audience** and want to reduce latency.
- You serve **many static files** (images, CSS, JS, videos).
- You need to **absorb traffic spikes** or DDoS attacks.
- You want to **reduce bandwidth costs** on your origin.
- You're running a **media-heavy site** or streaming.

### Don't bother with a CDN when:

- Your users are **all in one region** and your origin is already close.
- Your content is **highly dynamic and personalized** (real-time trading platform, private dashboards).
- You have **strict data residency requirements** that prohibit storing data in third-party locations.
- Your site is **extremely small** and a simple caching layer on your origin is enough.

---

## 📝 TL;DR / Cheatsheet

**What it is:** A globally distributed network of servers that caches and serves your content from locations close to users.

**Key concepts:**
- **Edge servers / PoPs**: where content is cached.
- **Origin server**: your actual server that holds the source content.
- **Cache hit/miss**: whether the edge has a valid copy.
- **TTL**: how long the cached copy is valid.
- **Anycast**: routes users to nearest edge automatically.

**Pull vs Push:**
- **Pull**: edges fetch from origin on first request; automatic; best for small dynamic sites.
- **Push**: you upload content to edges before requests; best for large files, predictable content.

**Common record types:** A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail), TXT (text), NS (name server), SOA (zone metadata).

**C++ essentials:**
- LRU cache for edge storage.
- Pull CDN = cache with fallback to origin on miss.
- Push CDN = proactive replication of content to edges.

### Self-check

- [ ] Can you explain what a CDN edge server does on a cache miss?
- [ ] What's the difference between Pull and Push CDN?
- [ ] Why is cache invalidation hard, and how do versioned URLs help?
- [ ] What HTTP headers control caching behavior?
- [ ] How does Anycast route users to the nearest edge?

---

## 🔗 Further Reading

- [Cloudflare CDN](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/)
- [AWS CloudFront](https://aws.amazon.com/cloudfront/)
- [Google Cloud CDN](https://cloud.google.com/cdn)
- [RFC 9111: HTTP Caching](https://datatracker.ietf.org/doc/html/rfc9111) - the standard for cache-control headers
- [How CDNs Work](https://www.akamai.com/blog/performance/how-a-cdn-works) - Akamai's explanation
- [High Performance Browser Networking](https://hpbn.co/) - chapter on CDNs

---

<details>
<summary>🙋 "Wait, can a CDN cache dynamic HTML pages?" (click to expand)</summary>

Yes, but you have to be careful. For logged-out visitors, a CDN can cache the full HTML page if the content is the same for everyone. You'd set `Cache-Control: public, max-age=60` and maybe use a `Vary: Cookie` header to differentiate between logged-in and logged-out users. For logged-in users, you should not cache or use `Cache-Control: private, no-store`. Many modern sites use "edge-side includes" or serverless functions at the edge to combine cached static chunks with personalized content.
</details>