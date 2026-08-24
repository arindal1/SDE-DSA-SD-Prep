# DNS - Domain Name System

> DNS is the phonebook of the internet. It turns `www.google.com` into an IP address like `142.250.191.36` so your browser knows where to send the request. That sounds simple, but underneath it's a distributed, hierarchical, heavily cached system that has to be fast enough to handle billions of lookups every second.

## Table of Contents

- [The Problem This Solves](#-the-problem-this-solves)
- [The Core Idea](#-the-core-idea-in-plain-english)
- [How It Actually Works](#-how-it-actually-works)
- [Let's See It In Code](#-lets-see-it-in-code)
- [DNS vs Hosts File vs Service Discovery](#-dns-vs-hosts-file-vs-service-discovery)
- [Common Mistakes & Gotchas](#-common-mistakes--gotchas)
- [When to Use It (and When Not To)](#-when-to-use-it-and-when-not-to)
- [TL;DR / Cheatsheet](#-tldr--cheatsheet)
- [Further Reading](#-further-reading)

---

## 🤔 The Problem This Solves

Computers talk to each other using IP addresses - those ugly strings of numbers like `192.168.1.1` or `2607:f8b0:4005:801::200e`. Humans, on the other hand, are terrible at remembering numbers and great at remembering names. So we need a system that maps names to IP addresses.

You *could* just put every name → IP mapping in a file on every computer. That was actually how it worked in the early internet: a giant `HOSTS.TXT` file that everyone copied. But that approach has three massive problems:

1. **Scale**: Billions of domain names, each changing over time. One file would be enormous.
2. **Distributed ownership**: Who gets to say what `example.com` points to? There needs to be a way to delegate authority.
3. **Speed**: Every lookups would require fetching that giant file, which is hopeless.

DNS solves all three by being **distributed, hierarchical, and cacheable**. No single server holds the whole mapping. Instead, the namespace is broken into domains, each delegated to an authoritative server, and resolvers cache answers so they don't have to re-ask every time.

> [!NOTE]
> DNS also stores much more than just IP addresses. It holds mail server records (MX), anti-spam records (TXT/SPF/DKIM), reverse lookups (PTR), and more. It's the general-purpose metadata directory of the internet.

---

## 🧠 The Core Idea (in plain English)

**Mental model: a hierarchical phonebook tree.**

Think of DNS as a bunch of phonebooks arranged like a tree:

- The **root** phonebook knows who owns every top-level domain (`.com`, `.org`, `.net`).
- The `.com` phonebook knows who owns `example.com`, `google.com`, etc.
- The `example.com` phonebook knows the specific IP addresses for `www`, `mail`, `api`, etc.

When you want to look up `www.example.com`, you don't read the entire tree. You ask your local resolver (usually your ISP or a public resolver like `8.8.8.8`), which walks down the tree from the root, caching results along the way.

The key insight: **each phonebook is responsible only for its part of the namespace, and the answers are cached at every layer so the full walk doesn't happen every time.**

> [!TIP]
> If you remember only one thing: DNS is a **distributed, hierarchical directory** that maps names to IP addresses and caches aggressively to stay fast.

---

## 🔍 How It Actually Works

### The namespace hierarchy

The domain name system is structured as an inverted tree. Let's look at `www.example.com`, reading right-to-left:

```mermaid
flowchart TD
    Root["Root (.)"] --> TLD1[".com"]
    Root --> TLD2[".org"]
    Root --> TLD3[".net"]
    TLD1 --> SLD1["example.com"]
    TLD1 --> SLD2["google.com"]
    SLD1 --> SUB1["www.example.com"]
    SLD1 --> SUB2["mail.example.com"]
```

- **Root** - literally `.`, but nobody types it. It knows where the TLD servers are.
- **TLD** - `.com`, `.org`, `.net`, country codes like `.uk`, etc.
- **Second-level domain** - `example.com` (the part you buy from a registrar).
- **Subdomain** - `www.example.com`, `api.example.com`, anything to the left.

### The resolution flow

When your browser needs `www.example.com`, here's what happens:

```mermaid
sequenceDiagram
    participant C as Client (browser)
    participant R as Recursive Resolver
    participant Root as Root Server
    participant TLD as .com TLD Server
    participant A as Authoritative (example.com)

    C->>R: "I need IP for www.example.com"
    R->>Root: "Where is .com?"
    Root-->>R: "Ask the .com TLD servers (here's their IP)"
    R->>TLD: "Where is example.com?"
    TLD-->>R: "Ask example.com's authoritative servers (here's their IP)"
    R->>A: "What's the IP of www.example.com?"
    A-->>R: "It's 93.184.216.34, TTL 300"
    R-->>C: "93.184.216.34"
```

This is the **recursive resolution**: the resolver does the walking so your browser doesn't have to. If the resolver has seen the same question recently, it can skip steps and answer directly from cache.

### Record types

DNS stores different *kinds* of answers, called **resource records**:

| Type | What it stores | Example |
|:-----|:---------------|:--------|
| **A** | IPv4 address | `example.com → 93.184.216.34` |
| **AAAA** | IPv6 address | `example.com → 2606:2800:220:1:248:1893:25c8:1946` |
| **CNAME** | Canonical name (alias) | `www.example.com → example.com` |
| **MX** | Mail server | `example.com → mail.example.com (priority 10)` |
| **NS** | Authoritative name server | `example.com → ns1.example.com` |
| **TXT** | Arbitrary text | SPF, DKIM, verification tokens |
| **SOA** | Start of Authority (zone metadata) | primary NS, admin email, serial number |
| **PTR** | Reverse lookup (IP → name) | `34.216.184.93.in-addr.arpa → example.com` |

> [!IMPORTANT]
> **CNAME at the apex**: You can't have a CNAME on the root of a domain (`example.com`), because it conflicts with SOA and NS records. This is a real limitation that catches people doing CDN setups.

### Caching and TTL

Every DNS answer comes with a **TTL** (Time To Live), usually in seconds. The resolver caches the answer for that long. When TTL expires, the resolver asks again.

- Short TTL (30–60s): good for DNS-based failover, but more query load.
- Long TTL (24h+): less load, but changes propagate slowly.

Negative caching (remembering "this domain doesn't exist") is also a thing, controlled by the SOA record's `minimum` field.

---

## 💻 Let's See It In Code

Python has a few ways to play with DNS, from the dead-simple to the raw-packet level.

### The easy way: `socket`

```python
import socket

# Simple A record lookup (IPv4 only)
ip = socket.gethostbyname("example.com")
print(f"example.com -> {ip}")

# Better: returns all addresses and address families
results = socket.getaddrinfo("example.com", 80, proto=socket.IPPROTO_TCP)
for result in results[:3]:
    family, socktype, proto, _, sockaddr = result
    print(f"family={family} sockaddr={sockaddr}")
```

> [!TIP]
> `gethostbyname` is convenient but ignores CNAMEs, IPv6, and timeouts. Use `getaddrinfo` for anything real.

### Inspecting specific record types with `dnspython`

`dnspython` is the standard Python library for DNS. Install with `pip install dnspython`.

```python
import dns.resolver

# A record
answers = dns.resolver.resolve("example.com", "A")
for rdata in answers:
    print(f"A: {rdata.address}")

# MX record
mx_answers = dns.resolver.resolve("example.com", "MX")
for rdata in mx_answers:
    print(f"MX: preference={rdata.preference} exchange={rdata.exchange}")

# TXT record
txt_answers = dns.resolver.resolve("example.com", "TXT")
for rdata in txt_answers:
    print(f"TXT: {''.join(s.decode() for s in rdata.strings)}")
```

This is the right tool for most real scripts: it handles timeouts, CNAMEs, and DNSSEC validation for you.

### Building a raw DNS query packet (the fun way)

If you want to actually *see* how DNS works on the wire, here's a minimal DNS client that builds a query packet from scratch, sends it over UDP to `8.8.8.8`, and parses the answer:

```python
import socket
import struct
import random


def build_dns_query(domain):
    """Build a raw DNS query packet for an A record."""
    transaction_id = random.randint(0, 0xFFFF)
    flags = 0x0100  # standard query, recursion desired
    qdcount = 1
    header = struct.pack(">HHHHHH", transaction_id, flags, qdcount, 0, 0, 0)

    # Encode the domain name as length-prefixed labels
    qname = b"".join(
        bytes([len(label)]) + label.encode() for label in domain.split(".")
    ) + b"\x00"

    qtype = 1   # A
    qclass = 1  # IN (Internet)
    question = qname + struct.pack(">HH", qtype, qclass)
    return header + question


def parse_dns_response(response):
    """Extract A record IPs from a DNS response packet."""
    _, flags, _, answer_count, _, _ = struct.unpack(">HHHHHH", response[:12])

    # Skip the question section
    offset = 12
    while response[offset] != 0:
        offset += response[offset] + 1
    offset += 1 + 4  # null byte + QTYPE + QCLASS

    ips = []
    for _ in range(answer_count):
        # Skip the name, handling compression pointers
        if response[offset] & 0xC0 == 0xC0:
            offset += 2
        else:
            while response[offset] != 0:
                offset += response[offset] + 1
            offset += 1

        rtype, _, _, rdlength = struct.unpack(">HHIH", response[offset:offset + 10])
        offset += 10
        rdata = response[offset:offset + rdlength]
        offset += rdlength

        if rtype == 1 and rdlength == 4:  # A record, IPv4
            ips.append(".".join(map(str, rdata)))

    return ips


def dns_lookup(domain, resolver="8.8.8.8"):
    query = build_dns_query(domain)
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    sock.settimeout(2)
    sock.sendto(query, (resolver, 53))
    data, _ = sock.recvfrom(512)
    return parse_dns_response(data)


if __name__ == "__main__":
    print(dns_lookup("example.com"))
```

> [!NOTE]
> This code only parses the answer section and ignores CNAMEs, but it's enough to see the DNS wire format: header → question → answer. If you run it and see an IP, you've just performed a real DNS resolution.

---

## ⚖️ DNS vs Hosts File vs Service Discovery

| Feature | DNS | `/etc/hosts` | Service Discovery (Consul/etcd) |
|:--------|:----|:-------------|:--------------------------------|
| **Scope** | Global, hierarchical | Single machine | Within a datacenter/cluster |
| **Scalability** | Billions of records | A few dozen lines | Thousands of services |
| **Caching** | Yes, with TTL | No caching needed | Yes, plus health checks |
| **Dynamic updates** | Slow (TTL-based) | Manual edit | Fast, real-time |
| **Health checking** | Not built in | No | Yes, remove unhealthy endpoints |
| **Typical use** | Public domain names | Local overrides, dev | Microservice discovery |

**Plain English:** Use DNS for public, stable names. Use `/etc/hosts` for quick local overrides. Use Consul/etcd for fast-changing internal services where health checks matter.

---

## ⚠️ Common Mistakes & Gotchas

These are the ones I've seen bite real teams - not textbook warnings.

> [!WARNING]
> **1. Changing DNS and expecting instant propagation.**
> If you lower a TTL *after* you need to make a change, too late. The old record with the old long TTL is still cached everywhere. Always lower TTL **at least one TTL period before** the change.

> [!WARNING]
> **2. Round-robin DNS doesn't do health checks.**
> You can point the same hostname at multiple IPs, and resolvers will rotate them. But if one IP dies, DNS will *still* hand it out. It's a cheap failover illusion - use a load balancer or a DNS service with health checks for real failover.

> [!WARNING]
> **3. CNAME at the apex (root domain).**
> `example.com` cannot be a CNAME, because it must have an SOA and NS records. If your CDN tells you to "CNAME your root domain," they actually mean use an A/ALIAS/ANAME record. This breaks DNS configs all the time.

> [!WARNING]
> **4. Forgetting that `localhost` resolution is different.**
> `localhost` may resolve to `::1` (IPv6) first, not `127.0.0.1`. If your server listens only on IPv4, a client resolving `localhost` may connect over IPv6 and fail. Bind to both or use `127.0.0.1` explicitly.

> [!WARNING]
> **5. Ignoring DNSSEC.**
> DNS responses are not authenticated by default. A poisoned response can redirect traffic to an attacker. DNSSEC adds signatures, but many teams skip it because it adds operational complexity. At least know the risk.

> [!WARNING]
> **6. Over-trusting DNS-based rate limiting or geo-routing.**
> DNS resolution happens before your application, but client resolvers cache aggressively. Some users may be routed to a faraway server until their resolver's TTL expires. Use short TTLs and application-level fallbacks.

---

## ✅ When to Use It (and When Not To)

### Use DNS when:

- You need **human-friendly names for public services** (`api.mycompany.com`).
- You want **global, distributed, hierarchical resolution**.
- You need **email routing** (MX) or domain verification (TXT).
- You're doing **basic multi-IP round-robin** for availability.

### Don't rely on DNS alone when:

- You need **instant failover** - DNS caching makes changes slow.
- You need **health-checked service discovery** - use Consul, etcd, or a cloud load balancer.
- You're doing **frequent internal service changes** - DNS TTLs aren't designed for that.

---

## 📝 TL;DR / Cheatsheet

**What it is:** A distributed, hierarchical phonebook that maps domain names to IP addresses and other metadata.

**Key players:**
- **Root servers** - know the TLD servers.
- **TLD servers** (`.com`) - know the authoritative servers for each domain.
- **Authoritative servers** - hold the actual records.
- **Recursive resolvers** - walk the tree for clients and cache answers.

**Common record types:** A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail), TXT (text), NS (name server), SOA (zone metadata).

**Resolution flow:** client → recursive resolver → root → TLD → authoritative → answer.

**Caching:** every answer has a TTL. Change TTLs before you need to change the record.

**Python tools:**
- `socket.gethostbyname()` / `getaddrinfo()` - simple.
- `dnspython` - full-featured, production-ready.
- Raw UDP packets - fun and educational.

### Self-check

- [ ] Can you explain the DNS hierarchy from root to subdomain?
- [ ] What's the difference between recursive and authoritative?
- [ ] Why does TTL matter for DNS changes?
- [ ] What records would you need to set up email for a domain?
- [ ] Why is CNAME at the root domain not allowed?

---

## 🔗 Further Reading

- [Cloudflare DNS Learning Center](https://www.cloudflare.com/learning/dns/)
- [RFC 1034 - Domain Names: Concepts and Facilities](https://datatracker.ietf.org/doc/html/rfc1034)
- [RFC 1035 - Domain Names: Implementation and Specification](https://datatracker.ietf.org/doc/html/rfc1035)
- [dnspython documentation](https://dnspython.readthedocs.io/)
- [DNS Flag Day](https://dnsflagday.net/) - modern DNS compliance
- [IANA Root Zone Database](https://www.iana.org/domains/root/db) - the authoritative list of TLDs

---

<details>
<summary>🙋 "Wait, what's the difference between `8.8.8.8` and `1.1.1.1`?" (click to expand)</summary>

Both are public recursive resolvers. `8.8.8.8` is Google Public DNS, `1.1.1.1` is Cloudflare DNS. They both walk the DNS tree for you and cache results. The difference is mainly privacy policy, speed, and features - Cloudflare has a strong privacy stance, Google has good uptime, and both support DNS over HTTPS/TLS. Your ISP also runs a resolver, but it's often slower and may log queries.
</details>