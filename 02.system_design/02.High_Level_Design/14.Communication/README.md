# Communication - HTTP, TCP, UDP

> These three protocols are the backbone of almost everything you'll ever build. TCP guarantees delivery, UDP screams fast without promises, and HTTP runs the web on top of TCP. Once you get how they fit together, you'll stop guessing and start *knowing* which one to reach for.

## Table of Contents

- [The Problem This Solves](#-the-problem-this-solves)
- [The Core Idea (in plain English)](#-the-core-idea-in-plain-english)
- [How It Actually Works](#-how-it-actually-works)
- [Let's See It In Code](#-lets-see-it-in-code)
- [TCP vs UDP vs HTTP](#-tcp-vs-udp-vs-http)
- [Common Mistakes & Gotchas](#-common-mistakes--gotchas)
- [When to Use It (and When Not To)](#-when-to-use-it-and-when-not-to)
- [TL;DR / Cheatsheet](#-tldr--cheatsheet)
- [Further Reading](#-further-reading)

---

## 🤔 The Problem This Solves

Computers need to talk to each other, but the network is a messy, unreliable place. Packets get lost, arrive out of order, get duplicated, or get corrupted. If you're building anything from a chat app to a payment system, you need rules for how data is packaged, addressed, delivered, and interpreted.

That's what communication protocols are: **agreed-upon languages and behaviors** that let two machines exchange information in a predictable way. TCP, UDP, and HTTP each solve different parts of this problem:

- **TCP** solves *reliable, ordered* communication - like a phone call where every word is heard in the right order.
- **UDP** solves *fast, minimal* communication - like sending postcards; some might get lost, but it's cheap and quick.
- **HTTP** solves *structured, request/response* communication on top of TCP - the language of the web.

Without these, every developer would have to reinvent the wheel for every network connection. And honestly, you don't want to hand-roll a reliable byte stream every time.

---

## 🧠 The Core Idea (in plain English)

Think of it like different ways to send a message to a friend:

- **TCP** = a **phone call**. You dial, they answer, you talk back and forth, you both confirm you heard each other ("yeah", "okay"), and if the line cuts out, you call back and resume. Slower to set up, but you *know* the message got through.

- **UDP** = a **postcard**. You write "Wish you were here!" and drop it in the mailbox. No guarantee it arrives, no confirmation, and if it does arrive, it might be after another postcard you sent later. But it's super fast and cheap - great for sending lots of tiny updates where losing a few is okay.

- **HTTP** = a **restaurant ordering system**. You sit down, look at the menu, and place an order (a *request*). The kitchen prepares it and sends back exactly what you asked for (a *response*). It's built on top of a phone call (TCP), but adds a structured format (menus, order tickets, tables) so both sides know how to interpret the conversation.

> [!TIP]
> Mental model: TCP is the reliable road. UDP is the dirt bike trail - fast but bumpy. HTTP is the delivery truck that drives on the TCP road and follows traffic rules.

---

## 🔍 How It Actually Works

### TCP (Transmission Control Protocol)

TCP is a **connection-oriented** protocol. That means before any data is sent, the two sides go through a handshake to establish a connection, then they exchange data reliably, and finally they tear down the connection.

Key features:

- **Reliable**: every byte sent is acknowledged. If an acknowledgment isn't received in time, the sender retransmits the missing data.
- **Ordered**: data arrives in the exact order it was sent, thanks to sequence numbers.
- **Flow control**: the receiver can tell the sender "slow down, I'm full" (back pressure!).
- **Congestion control**: TCP also backs off when the network is congested.

The famous **three-way handshake**:

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: SYN (I want to connect, seq=x)
    Server-->>Client: SYN-ACK (Okay, seq=y, ack=x+1)
    Client->>Server: ACK (Got it, ack=y+1)
    Note over Client,Server: Connection established, data can flow
```

Data is sent as a stream of bytes - no message boundaries. If you send "hello" then "world", the receiver might get "helloworld" as one chunk, or split across multiple reads. You need your own framing (like newlines or length prefixes) if you care about messages.

### UDP (User Datagram Protocol)

UDP is **connectionless**. You just fire off a datagram (a self-contained packet) to an address and port, and hope it gets there. No handshake, no acknowledgments, no retransmission, no ordering guarantees.

Key features:

- **Fast**: no connection setup overhead, minimal header (8 bytes vs TCP's 20+ bytes).
- **Unreliable**: packets can be lost, duplicated, or arrive out of order.
- **Message-oriented**: each `send()` corresponds to one datagram, and the receiver gets it as one datagram (if it arrives). That's a big difference from TCP's byte stream.
- **No flow/congestion control**: you can blast packets as fast as you want, which can cause network congestion, but that's on you.

It's often used for real-time applications (VoIP, video streaming, online games) where losing a few packets is less harmful than the delay caused by retransmissions.

### HTTP (Hypertext Transfer Protocol)

HTTP sits on top of TCP (usually; HTTP/3 uses QUIC, which is built on UDP - but that's a story for another day). It defines a **request/response** model:

- **Client** sends a request: a method (`GET`, `POST`, `PUT`, `DELETE`), a path (`/users/1`), headers (`Content-Type`, `Authorization`), and optionally a body.
- **Server** responds with a status code (`200 OK`, `404 Not Found`, `500 Internal Server Error`), headers, and a body.

HTTP is **stateless** - each request is independent. If you need continuity (like a login session), you add cookies or tokens on top.

Because it's built on TCP, HTTP inherits reliability and ordering, but adds a structured format that both sides agree on. That's why it powers the web, REST APIs, and microservices.

---

## 💻 Let's See It In Code

### TCP: A simple echo server and client

**Server:**
```python
import socket

HOST = '127.0.0.1'
PORT = 65432

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.bind((HOST, PORT))
    s.listen()
    print(f"Listening on {HOST}:{PORT}")
    conn, addr = s.accept()
    with conn:
        print(f"Connected by {addr}")
        while True:
            data = conn.recv(1024)
            if not data:
                break
            conn.sendall(data)  # echo back
```

**Client:**
```python
import socket

HOST = '127.0.0.1'
PORT = 65432

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.connect((HOST, PORT))
    s.sendall(b'Hello, world')
    data = s.recv(1024)
    print(f"Received: {data.decode()}")
```

Notice how the server uses `recv()` and `sendall()` - TCP is a byte stream, so you read whatever is available and write all bytes.

### UDP: Sending and receiving datagrams

**Receiver:**
```python
import socket

HOST = '127.0.0.1'
PORT = 65433

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as s:
    s.bind((HOST, PORT))
    print(f"Listening on {HOST}:{PORT}")
    while True:
        data, addr = s.recvfrom(1024)
        print(f"Received {data!r} from {addr}")
```

**Sender:**
```python
import socket

HOST = '127.0.0.1'
PORT = 65433

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as s:
    s.sendto(b'Hello, UDP!', (HOST, PORT))
    # No guarantee it arrives, no ack
```

Here, each `sendto()` is a separate datagram, and `recvfrom()` returns the entire datagram as one chunk (or an error if it's too big for your buffer).

### HTTP: Making a request with `requests` (and raw sockets)

**Using `requests` (high-level):**
```python
import requests

response = requests.get('https://api.github.com/users/octocat')
print(response.status_code)
print(response.json()['login'])
```

**Using raw sockets (low-level, just to see the protocol):**
```python
import socket

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect(('example.com', 80))
request = (
    "GET / HTTP/1.1\r\n"
    "Host: example.com\r\n"
    "Connection: close\r\n"
    "\r\n"
)
s.sendall(request.encode())
response = b''
while True:
    data = s.recv(4096)
    if not data:
        break
    response += data
s.close()
print(response.decode())
```

> [!NOTE]
> That raw HTTP example shows the text-based request line, headers, and blank line - exactly what gets sent over TCP. In production, you'd never hand-roll this; use a library or framework.

---

## ⚖️ TCP vs UDP vs HTTP

| Feature | TCP | UDP | HTTP |
|---------|-----|-----|------|
| **Connection** | Connection-oriented (handshake) | Connectionless | Built on TCP (usually) |
| **Reliability** | Guaranteed delivery, retransmission | No guarantee, best-effort | Inherits TCP reliability |
| **Ordering** | Strict ordering of bytes | No ordering guarantee | Inherits TCP ordering |
| **Speed/Overhead** | Higher overhead, slower setup | Very low overhead, fast | Adds HTTP headers on top of TCP |
| **Data structure** | Byte stream | Messages (datagrams) | Request/response with headers & body |
| **Typical use** | File transfer, web, email, databases | VoIP, streaming, gaming, DNS | Web APIs, websites, microservices |
| **State** | Stateful (connection state) | Stateless | Stateless (each request independent) |
| **Examples** | `socket.SOCK_STREAM` | `socket.SOCK_DGRAM` | `requests.get()` |

**Key takeaway:** TCP and UDP are transport-layer protocols; HTTP is an application-layer protocol that uses TCP as its transport. You can't really compare HTTP directly to TCP/UDP - it's like comparing a truck to a road. But for practical purposes, when someone says "use HTTP", they're implying TCP underneath (unless it's HTTP/3 over QUIC/UDP).

---

## ⚠️ Common Mistakes & Gotchas

### 1. Assuming TCP message boundaries exist

If you send two messages with `sendall(b'hello')` and `sendall(b'world')`, the receiver might read `b'helloworld'` in one `recv()`. TCP is a stream, not a message queue. You need to frame your messages - e.g., prefix with length, use newline delimiters, or use a library that handles it (like `asyncio` streams with `readline()`).

> [!WARNING]
> ***Never assume one `send()` equals one `recv()` on the other side.*** If you do, you'll write code that works in testing but breaks under network latency or load.

### 2. Using UDP and expecting reliability

UDP is like throwing paper airplanes. Some get there, some don't. If you need guaranteed delivery, use TCP, or implement your own acknowledgment and retransmission on top of UDP (which is essentially reinventing TCP - don't do that unless you have a very good reason).

### 3. Blocking on `recv()` without a timeout

A TCP `recv()` can block forever if the other side doesn't send anything. Set a timeout with `socket.settimeout()` or use non-blocking I/O / `select` / `asyncio` to avoid hanging.

### 4. Not handling partial sends

`send()` can send fewer bytes than you asked for. Use `sendall()` to ensure all bytes are sent.

### 5. Ignoring HTTP status codes

Just because the request didn't throw an exception doesn't mean it succeeded. Always check `response.status_code` or use `response.raise_for_status()`. A 500 error is still a valid HTTP response.

### 6. Mixing up TCP and UDP ports

A TCP socket on port 8080 and a UDP socket on port 8080 are completely independent. You can bind both at the same time without conflict.

### 7. Not closing connections

TCP connections consume resources on both ends. Use context managers (`with socket.socket(...)`) or `finally` blocks to close them. In HTTP, use connection pooling (like `requests.Session`) to reuse connections instead of opening a new one per request.

---

## ✅ When to Use It (and When Not To)

### Use TCP when:

- You need guaranteed, ordered delivery (file transfer, database queries, web pages, email).
- You're building a request/response system (HTTP is already there, but if you're implementing a custom protocol, TCP is usually the right transport).
- You can tolerate the connection setup overhead.

### Use UDP when:

- Speed and low latency are more important than reliability (live audio/video, online gaming, DNS lookups).
- You can tolerate some packet loss (a missing frame in a video is barely noticeable, but a retransmission delay would cause stutter).
- You're broadcasting or multicasting to many recipients.

### Use HTTP when:

- You're building a web API, website, or microservice.
- You want a well-defined, widely understood, cacheable, and toolable protocol.
- You need to traverse firewalls easily (HTTP is almost always allowed).

### Don't use:

- UDP for critical data that must not be lost (use TCP).
- Raw TCP when a higher-level protocol like HTTP or gRPC already solves your problem - don't reinvent the wheel.
- HTTP for extremely low-latency, high-frequency messaging between internal services where something like plain TCP with a binary protocol might be more efficient (though HTTP/2 and gRPC blur this line).

---

## 📝 TL;DR / Cheatsheet

- **TCP**: reliable, ordered, byte stream. Use for anything that must arrive intact. Python: `socket.socket(socket.AF_INET, socket.SOCK_STREAM)`.
- **UDP**: fast, unreliable, datagrams. Use for real-time/streaming where loss is acceptable. Python: `socket.socket(socket.AF_INET, socket.SOCK_DGRAM)`.
- **HTTP**: request/response on top of TCP. The language of the web. Python: `requests` library.
- **Framing**: TCP needs message boundaries; add length prefixes or delimiters.
- **Timeouts**: always set them on sockets to avoid hangs.
- **Partial sends**: use `sendall()`.
- **Status codes**: check them; don't assume success.
- **Connection reuse**: use `requests.Session()` for HTTP; close TCP sockets when done.

### Quick snippets

```python
# TCP client
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect((host, port))
s.sendall(b'data')
data = s.recv(1024)
s.close()
```

```python
# UDP send
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.sendto(b'data', (host, port))
```

```python
# HTTP GET with requests
import requests
r = requests.get('https://example.com', timeout=5)
r.raise_for_status()
print(r.text)
```

---

## 🔗 Further Reading

- [Python `socket` documentation](https://docs.python.org/3/library/socket.html) – the standard library for TCP/UDP.
- [MDN: An overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) – great for understanding HTTP concepts.
- [TCP/IP Guide](http://www.tcpipguide.com/free/t_toc.htm) – in-depth but accessible.
- [Khan Academy: Internet 101](https://www.khanacademy.org/computing/computers-and-internet/xcae6f4a7ff015e7d:the-internet) – for the big picture.
- [High Performance Browser Networking](https://hpbn.co/) – free online book, covers TCP/UDP/HTTP in the context of web performance.
