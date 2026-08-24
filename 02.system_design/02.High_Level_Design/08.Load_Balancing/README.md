# Load Balancers

> A load balancer is the traffic cop of your backend. It sits in front of multiple servers, decides which one should handle each request, and keeps sending traffic to servers that are actually alive. That's it. Everything else - algorithms, health checks, sticky sessions - is just the details that make the cop smarter.

## Table of Contents

- [The Problem This Solves](#-the-problem-this-solves)
- [The Core Idea](#-the-core-idea-in-plain-english)
- [How It Actually Works](#-how-it-actually-works)
- [Let's See It In Code](#-lets-see-it-in-code)
- [Load Balancer vs Reverse Proxy vs API Gateway](#-load-balancer-vs-reverse-proxy-vs-api-gateway)
- [Common Mistakes & Gotchas](#-common-mistakes--gotchas)
- [When to Use It (and When Not To)](#-when-to-use-it-and-when-not-to)
- [TL;DR / Cheatsheet](#-tldr--cheatsheet)
- [Further Reading](#-further-reading)

---

## 🤔 The Problem This Solves

Imagine you launch a web app. One server, one IP, all good - until you hit Hacker News or your marketing team sends a promo email. Then that single server melts, your app returns 500s, and you learn that "vertical scaling" (buying a bigger server) has limits.

Load balancers exist because of a simple fact: **a single machine can only handle so many requests per second.** The fix is horizontal scaling - run your app on multiple servers - but now you have a new problem: how do clients know which server to talk to? You don't want to give users three different IPs and tell them to pick one.

A load balancer (LB) sits in front of all your app servers and exposes **one** IP or hostname. Clients talk to the LB, the LB picks a backend server, forwards the request, and returns the response. From the client's point of view, there's only one server.

It also solves a second problem: **resilience**. If one backend server dies, the LB stops sending traffic to it and reroutes to the healthy ones. You can even do rolling deploys - take one server out of rotation, update it, put it back - with zero downtime.

> [!NOTE]
> Without a load balancer, you'd have to handle failover and traffic distribution in your client code or DNS. That's messy, hard to change, and often breaks caching. LBs centralize that logic in one place.

---

## 🧠 The Core Idea (in plain English)

**Mental model: a load balancer is the host at a busy restaurant.**

You walk in, the host checks the seating chart, and decides which waiter's section has room for you. You don't care which waiter serves you - you just know the host found you a table. If a waiter goes on break, the host stops seating people in their section. If one waiter is slammed while another is free, the host sends you to the free one.

A load balancer does exactly this for backend servers:

- **Clients connect to the LB**, not directly to a server.
- The LB **picks a server** based on some rule (the "seating chart").
- The LB **forwards the request** and, in most setups, **returns the response** to the client.
- If a server goes down, the LB **stops seating people there** (i.e., stops routing traffic to it).

There are a bunch of ways the host can decide which section gets the next customer - that's where load balancing algorithms come in. But the key mental shift is: **the client never needs to know how many servers exist or which one actually handled the request.**

> [!TIP]
> This is also why load balancers can do things like TLS termination, compression, and caching - they're already in the middle of every request, so they're a natural place to put shared infrastructure.

---

## 🔍 How It Actually Works

### Where the LB sits in the stack

There are two main "levels" at which a load balancer can operate, and it matters more than most people think:

| Layer | What the LB sees | Example tools | Pros | Cons |
|:------|:-----------------|:--------------|:-----|:-----|
| **L4 (Transport)** | Source/dest IP, TCP/UDP port, connection state | HAProxy (TCP mode), AWS NLB, LVS | Very fast, protocol-agnostic, minimal overhead | Can't route based on URL, cookies, or HTTP headers |
| **L7 (Application)** | HTTP method, path, headers, cookies, TLS session | NGINX, AWS ALB, Traefik, Envoy | Smart routing, can do TLS termination, rate limiting, path-based routing | More CPU overhead, more complex config, must understand the protocol |

Most modern web apps use **L7 load balancers** because they let you do things like "send all `/api/` requests to the API pool and all `/static/` requests to the CDN." But if you're proxying raw TCP traffic (like a database protocol or a game server), L4 is the right tool.

### The request flow, step by step

Here's the happy path for an L7 HTTP load balancer:

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as Load Balancer
    participant S1 as Server 1
    participant S2 as Server 2

    C->>LB: GET /api/users (to LB IP)
    LB->>LB: Pick backend (e.g., least connections)
    LB->>S1: Forward request (LB acts as client)
    S1-->>LB: HTTP 200 + JSON
    LB-->>C: HTTP 200 + JSON (LB sends response back)
```

> [!NOTE]
> In the most common "proxy" mode, the response goes back through the LB. There are other modes (like Direct Server Return) where the server responds directly to the client, but they're trickier to set up and less common in web apps.

### Load balancing algorithms

This is the "how does the host decide?" part. The four most common algorithms:

| Algorithm | How it picks | Best when | Watch out for |
|:----------|:-------------|:----------|:--------------|
| **Round Robin** | Next server in rotation, one after another | All servers have similar specs | Uneven load if requests vary a lot |
| **Weighted Round Robin** | Rotation but servers with higher weight get more turns | Backend servers have different capacities | Weights are static - real load may drift |
| **Least Connections** | Server with the fewest active connections | Long-lived connections (WebSockets, DB queries, file uploads) | LB must accurately track connections; needs connection start/end events |
| **IP Hash** | Hash of client IP determines server | You need sticky sessions without cookies | Client IP can change (mobile, VPN); uneven distribution |

A quick example of how the choice affects real traffic:

```mermaid
flowchart LR
    A[3 clients send requests] --> B{Algorithm?}
    B -- Round Robin --> C[S1, S2, S1]
    B -- Least Connections --> D[Check active conns]
    D --> E[S2 has 0 active, S1 has 3]
    E --> F[Pick S2 for all 3]
```

### Health checks

A load balancer without health checks is just a fancy way to send traffic to dead servers. Most LBs support:

- **Active checks**: The LB periodically sends a probe (e.g., `GET /health`) to each backend. If it doesn't get a 200 within a timeout, it marks the server unhealthy and stops routing to it.
- **Passive checks**: The LB monitors real traffic. If a server starts returning 5xx errors or timing out, it temporarily takes it out of rotation.

You should always configure **both** if you can. Active checks catch dead servers before real users hit them; passive checks catch servers that are technically up but broken (e.g., database connection pool exhausted, but `/health` still returns 200 because it doesn't check the DB).

### Session persistence / sticky sessions

Some apps store session data in memory on a single server. If the LB sends the same user to different servers on different requests, their session is lost. The fix is **sticky sessions** - the LB ensures a given user always goes to the same backend.

How the LB knows which user is which:

- **Cookie-based**: LB sets a cookie like `SERVERID=S3` on the first response; subsequent requests with that cookie route to S3.
- **IP-based**: LB hashes the client IP and always picks the same server.

> [!WARNING]
> Sticky sessions are a common band-aid for stateful app design. They work, but they break the horizontal scaling model: if a server dies, all its sticky users lose their session. The better long-term fix is to move session state to a shared store like Redis or a database. Use sticky sessions only if you have no other choice.

---

## 💻 Let's See It In Code

These examples are simplified to focus on the algorithm. In production you'd add thread safety, connection tracking, health checks, and config loading.

### Python: Round Robin (the simplest possible version)

```python
class RoundRobinBalancer:
    def __init__(self, servers):
        self.servers = servers
        self.index = -1

    def next_server(self):
        if not self.servers:
            raise RuntimeError("No servers available")
        self.index = (self.index + 1) % len(self.servers)
        return self.servers[self.index]

# Usage
lb = RoundRobinBalancer(["server-1", "server-2", "server-3"])
for _ in range(6):
    print(lb.next_server())
# Output: server-1, server-2, server-3, server-1, server-2, server-3
```

This is easy to understand but **not thread-safe**. If two threads call `next_server()` at the same time, they might both get the same index. In a real multi-threaded server, use a lock or an atomic counter.

### Python: Weighted Round Robin (smooth algorithm)

```python
import math

class WeightedRoundRobinBalancer:
    def __init__(self, servers_with_weights):
        # servers_with_weights: list of (server, weight)
        self.servers = servers_with_weights
        self.current_weight = 0
        self.index = -1
        self.max_weight = max(w for _, w in self.servers)
        self.gcd = math.gcd(*[w for _, w in self.servers])

    def next_server(self):
        while True:
            self.index = (self.index + 1) % len(self.servers)
            if self.index == 0:
                self.current_weight = self.current_weight - self.gcd
                if self.current_weight <= 0:
                    self.current_weight = self.max_weight
            server, weight = self.servers[self.index]
            if weight >= self.current_weight:
                return server

# Usage: server A weight 5, server B weight 1
lb = WeightedRoundRobinBalancer([("A", 5), ("B", 1)])
for _ in range(12):
    print(lb.next_server())
# Roughly 5 times A for every 1 time B, but smoothly distributed
```

This is the "smooth weighted round-robin" algorithm popularized by Nginx. It avoids the burstiness of the simple "expand weights into a list" approach.

### Python: Least Connections

```python
class LeastConnectionsBalancer:
    def __init__(self, servers):
        self.connection_counts = {server: 0 for server in servers}

    def next_server(self):
        if not self.connection_counts:
            raise RuntimeError("No servers available")
        return min(self.connection_counts, key=lambda s: self.connection_counts[s])

    def request_start(self, server):
        self.connection_counts[server] += 1

    def request_end(self, server):
        if self.connection_counts[server] > 0:
            self.connection_counts[server] -= 1

# Usage
lb = LeastConnectionsBalancer(["S1", "S2", "S3"])
s = lb.next_server()          # picks S1
lb.request_start(s)           # S1 active connections = 1
s = lb.next_server()          # picks S2
```

This algorithm needs the LB to track when a request starts and ends. In a real HTTP proxy, you'd increment on connection open and decrement on connection close. For WebSockets or long-polling, this is exactly the algorithm you want.

### C++: Thread-safe Round Robin

```cpp
#include <vector>
#include <string>
#include <atomic>
#include <stdexcept>

class RoundRobinBalancer {
    std::vector<std::string> servers;
    std::atomic<size_t> index{0};
public:
    explicit RoundRobinBalancer(std::vector<std::string> s)
        : servers(std::move(s)) {}

    std::string next_server() {
        if (servers.empty()) {
            throw std::runtime_error("No servers available");
        }
        // fetch_add wraps atomically; % size picks the server
        size_t i = index.fetch_add(1, std::memory_order_relaxed) % servers.size();
        return servers[i];
    }
};
```

Using `std::atomic` means multiple threads can call `next_server()` concurrently without a mutex, and each gets a unique rotation index. The `fetch_add` is the key - it's the C++ way of saying "give me the current value and increment it, without another thread interfering."

### C++: Least Connections with a mutex

```cpp
#include <map>
#include <mutex>
#include <string>
#include <limits>

class LeastConnectionsBalancer {
    std::map<std::string, int> conns;
    mutable std::mutex mtx;
public:
    void add_server(const std::string& server) {
        std::lock_guard<std::mutex> lock(mtx);
        conns[server] = 0;
    }

    std::string next_server() {
        std::lock_guard<std::mutex> lock(mtx);
        std::string best;
        int min_conns = std::numeric_limits<int>::max();
        for (const auto& [server, count] : conns) {
            if (count < min_conns) {
                min_conns = count;
                best = server;
            }
        }
        // Simulate a connection starting
        conns[best]++;
        return best;
    }

    void release_server(const std::string& server) {
        std::lock_guard<std::mutex> lock(mtx);
        if (conns.find(server) != conns.end() && conns[server] > 0) {
            conns[server]--;
        }
    }
};
```

This C++ version uses `std::map` and a mutex to safely track connection counts. If you're building a high-throughput proxy, you'd likely replace the `map` with an unordered map and use sharded locks or lock-free structures, but this gives you the core idea.

---

## ⚖️ Load Balancer vs Reverse Proxy vs API Gateway

These three terms get thrown around like they're the same thing. They overlap, but they solve different problems.

| Feature | Load Balancer | Reverse Proxy | API Gateway |
|:--------|:--------------|:--------------|:------------|
| **Primary job** | Distribute traffic across multiple backend servers | Sit in front of one or more servers, handle client connections, cache, TLS | Manage, route, and secure API calls between clients and microservices |
| **Works at** | L4 or L7 | Usually L7 (HTTP) | L7 (HTTP/HTTPS) |
| **Multiple backends?** | Almost always yes | Can be one or many | Usually many (one per service) |
| **Health checks** | Yes | Maybe | Yes |
| **Auth, rate limiting, request transformation** | Sometimes (L7 only) | Sometimes | Core feature |
| **Examples** | AWS ELB/NLB/ALB, HAProxy, LVS | Nginx, Apache httpd | Kong, AWS API Gateway, Apigee |

**Plain English version:**

- A **load balancer** is the host that decides which waiter gets the next customer.
- A **reverse proxy** is the maitre d' who greets you, takes your coat, and maybe checks your reservation - then hands you off to a waiter.
- An **API gateway** is the entire front desk at a hotel: it checks your ID, gives you a key, tells you which floor your room is on, and maybe calls the elevator for you.

In practice, modern tools like Nginx or HAProxy do all three to some degree. The lines blur.

---

## ⚠️ Common Mistakes & Gotchas

These are the ones I've seen bite people in production - not hypothetical textbook warnings.

> [!WARNING]
> **1. Configuring a load balancer without health checks.**
> If your LB doesn't know a server is dead, it'll keep sending real user traffic to it. Users see timeouts; you get paged. Always configure both active and passive health checks, and make sure your health endpoint actually checks dependencies (DB, Redis, etc.), not just returns 200.

> [!WARNING]
> **2. Turning on sticky sessions when you don't need them.**
> Sticky sessions make load distribution uneven - one user can get stuck on a slow server while others are idle. They also break failover: if that server dies, the user's session is gone. Only use sticky sessions if you have a truly stateful app and can't move state to a shared store.

> [!WARNING]
> **3. Forgetting about connection draining during deploys.**
> You take a server out of the LB to update it. But it still has active connections - maybe a long upload or a WebSocket. If you kill the process immediately, those users get errors. Use **connection draining**: stop sending new traffic, wait for existing connections to finish (with a timeout), then shut down.

> [!WARNING]
> **4. Retries that cause double-processing.**
> If a request times out at the LB and it retries against another server, the first server may have actually processed the request. If your operation isn't idempotent (e.g., creating a payment), you get duplicate charges. Either make operations idempotent or use idempotency keys at the application layer.

> [!TIP]
> **5. Using L7 when L4 would do.**
> L7 load balancing gives you awesome routing features, but it also terminates TCP and parses HTTP on every request. For raw TCP/UDP traffic or when you need maximum throughput with minimal latency, an L4 LB is faster and simpler.

> [!IMPORTANT]
> **6. Making the load balancer itself a single point of failure.**
> If your LB goes down, your whole app is unreachable - even if all backend servers are fine. Run at least two LB instances behind a floating IP (VRRP) or use a managed service that's inherently highly available.

---

## ✅ When to Use It (and When Not To)

### Use a load balancer when:

- You have **more than one app server** (or plan to).
- You need **high availability** - if one server dies, traffic should flow elsewhere.
- You want **zero-downtime deploys**.
- You need **TLS termination** at the edge instead of on each server.
- You're doing **horizontal scaling** (and you should be, for anything with real traffic).

### Don't bother when:

- You have a **single small server** and no plans to scale - you're adding complexity for no benefit.
- You're running a **desktop app or embedded system** with no network tier.
- You need **direct peer-to-peer connections** (some game servers, WebRTC) - a load balancer in the middle can get in the way.

---

## 📝 TL;DR / Cheatsheet

**What it is:** A traffic cop that distributes incoming requests across multiple backend servers.

**Core responsibilities:**
- Expose one IP/hostname to clients
- Pick a backend using an algorithm
- Forward requests and responses
- Health-check backends and route around failures

**Algorithms:**
- **Round Robin** - next server in rotation
- **Weighted Round Robin** - like round robin, but respects server capacity
- **Least Connections** - send to the server with the fewest active connections
- **IP Hash** - always send the same client to the same server

**L4 vs L7:**
- L4 = fast, sees IPs and ports only
- L7 = smarter, sees HTTP, can route by path/cookie/header

**Health checks:** Active (probe) + passive (observe real traffic). Always configure both.

**Gotchas that bite:**
- No health checks → traffic to dead servers
- Sticky sessions → uneven load, session loss on failover
- No connection draining → errors during deploys
- Unsafe retries → duplicate work
- Single LB instance → single point of failure

### Self-check (tick these when you can explain them)

- [ ] What problem does a load balancer solve?
- [ ] Difference between L4 and L7 load balancing
- [ ] How round robin, weighted round robin, and least connections work
- [ ] Why health checks matter and how active vs passive differ
- [ ] What sticky sessions are and why they're usually a bad idea
- [ ] How connection draining makes zero-downtime deploys possible

---

## 🔗 Further Reading

- [HAProxy Documentation](https://www.haproxy.org/docs/) - excellent deep dives into algorithms and configuration
- [Nginx Load Balancing Guide](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/)
- [AWS Elastic Load Balancing](https://aws.amazon.com/elasticloadbalancing/) - managed L4/L7 options explained
- [Google Cloud Load Balancing](https://cloud.google.com/load-balancing)
- [Consistent Hashing](https://en.wikipedia.org/wiki/Consistent_hashing) - the algorithm behind IP hash and distributed caches
- [The System Design Primer](https://github.com/donnemartin/system-design-primer) - load balancer section with more diagrams and trade-offs

---

<details>
<summary>🙋 "Wait, what about consistent hashing?" (click to expand)</summary>

Consistent hashing is a smarter version of IP hash. Instead of taking the client IP modulo the number of servers (which breaks when you add/remove servers), it maps servers onto a ring and hashes clients onto the same ring. When a server is added or removed, only a small fraction of clients get remapped to a different server. This is essential for large-scale distributed caches and session stores. You'll see it used in CDNs, database sharding, and some advanced load balancers.
</details>