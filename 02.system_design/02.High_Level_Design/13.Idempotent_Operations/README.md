# Idempotent Operations

> An idempotent operation is one you can safely repeat any number of times and still get the same result as if you'd only done it once. In distributed systems, where retries and duplicate requests are a fact of life, idempotency is what keeps your data from getting messed up.

## Table of Contents

- [The Problem This Solves](#-the-problem-this-solves)
- [The Core Idea](#-the-core-idea-in-plain-english)
- [How It Actually Works](#-how-it-actually-works)
- [Let's See It In Code](#-lets-see-it-in-code)
- [Idempotent vs Safe vs Non-Idempotent](#-idempotent-vs-safe-vs-non-idempotent)
- [Common Mistakes & Gotchas](#-common-mistakes--gotchas)
- [When to Use It (and When Not To)](#-when-to-use-it-and-when-not-to)
- [TL;DR / Cheatsheet](#-tldr--cheatsheet)
- [Further Reading](#-further-reading)

---

## 🤔 The Problem This Solves

You've built an API endpoint that creates a new user account. The client sends a `POST /users` with the user's details. Everything works fine - until the network hiccups. The client never gets the response, so it retries the request. Your server now creates **two user accounts** for the same person. Oops.

Or maybe you have a payment processing system. You send a request to charge $50 to a customer's card. The request times out, but actually the charge went through. If you blindly retry, you charge the customer $100. Now you have an angry customer and a support ticket.

These are classic problems in distributed systems where:

- **Networks are unreliable** - messages get lost, delayed, or duplicated.
- **Clients retry** - browsers, mobile apps, and backend services all have retry logic.
- **Servers may process requests more than once** - due to load balancers, message brokers delivering at-least-once, or crash recovery.

Idempotency is the property that makes retries safe. It's the difference between "at least once" delivery and "exactly once" *effect* (even if the message is delivered multiple times, the end state is as if it was processed once).

> [!NOTE]
> **At-least-once delivery** means the system will deliver a message one or more times, but never zero. **Exactly-once processing** means the side effects happen only once, even if the message is delivered multiple times. Idempotency is how we turn at-least-once delivery into exactly-once side effects.

---

## 🧠 The Core Idea (in plain English)

An operation is **idempotent** if performing it multiple times has the same effect as performing it once. The key is that **the effect** is what matters, not the response. You might get a different response the second time (like "already processed"), but the state of the system is unchanged after the first execution.

Think of pressing the "close door" button in an elevator. You can press it five times, but the door only closes once. Pressing it again doesn't close an already-closed door. That's idempotent.

Now think of pressing the "floor" button for the 3rd floor. Pressing it twice doesn't make the elevator go to the 3rd floor twice - once it's selected, additional presses have no effect. That's idempotent too.

Contrast that with a "call elevator" button that summons a new elevator each time you press it - that would **not** be idempotent.

In software, idempotency shows up in:

- **HTTP methods**: `GET`, `PUT`, `DELETE`, `HEAD`, `OPTIONS` are supposed to be idempotent. `POST` is not (but we often make it idempotent with idempotency keys).
- **Database operations**: `UPDATE ... SET ... WHERE id = X` is idempotent if you set the same value. `INSERT ... ON DUPLICATE KEY UPDATE` can be idempotent with unique keys.
- **API design**: providing an `Idempotency-Key` header so clients can safely retry requests.

> [!TIP]
> **Mental model:** An idempotent operation is like a light switch that's already in the position you want. You can flip it as many times as you want, but once it's where you want, further flips don't change anything.

---

## 🔍 How It Actually Works

### Idempotency Keys

The most common pattern for making non-idempotent operations (like `POST`) idempotent is to use an **idempotency key**. The client generates a unique key (usually a UUID) for each *logical operation* and sends it with the request (often in a header like `Idempotency-Key`). The server stores the key along with the result of the operation. If the server receives a request with the same key again, it recognizes it as a duplicate and returns the stored result without re-executing the operation.

Here's the flow:

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant DB

    Client->>Server: POST /charge (Idempotency-Key: abc123)
    Server->>DB: Check if key "abc123" exists
    DB-->>Server: Not found
    Server->>DB: Store key "abc123" + process charge
    Server-->>Client: 200 OK (charge processed)

    Note over Client,Server: Network timeout, client retries

    Client->>Server: POST /charge (Idempotency-Key: abc123)
    Server->>DB: Check if key "abc123" exists
    DB-->>Server: Found with previous result
    Server-->>Client: 200 OK (return stored result, no double charge)
```

### Database Uniqueness Constraints

Another approach is to use a **unique constraint** in the database. For example, if you have a table of processed payments with a `payment_id` that must be unique, you can `INSERT ... ON DUPLICATE KEY UPDATE` or `INSERT ... ON CONFLICT DO NOTHING`. The first insert succeeds; subsequent inserts fail (or do nothing) and you can retrieve the existing record. This guarantees idempotency at the storage layer.

### HTTP Methods and Idempotency

The HTTP spec defines which methods are idempotent:

| Method | Idempotent? | Safe? | Typical Use |
|--------|-------------|-------|-------------|
| `GET` | ✅ Yes | ✅ Yes | Retrieve data (no side effects) |
| `HEAD` | ✅ Yes | ✅ Yes | Like GET but no body |
| `OPTIONS` | ✅ Yes | ✅ Yes | Describe communication options |
| `PUT` | ✅ Yes | ❌ No | Replace or create a resource at a known URI |
| `DELETE` | ✅ Yes | ❌ No | Remove a resource |
| `POST` | ❌ No (by default) | ❌ No | Create a new resource, trigger an action |
| `PATCH` | ❌ Not guaranteed | ❌ No | Partial update (can be made idempotent) |

Why is `PUT` idempotent but `POST` not? Because `PUT` is meant to set the entire state of a resource at a specific URI. Doing it twice just sets the same state again. `POST` is meant to create a new resource each time (like adding a new row). But we can make `POST` idempotent with idempotency keys.

---

## 💻 Let's See It In Code

### Example 1: Idempotency key with a simple Python server (using FastAPI)

Here's a minimal FastAPI app that implements idempotency for a `POST /orders` endpoint. It uses an in-memory dictionary (you'd use Redis or a database in production) to store processed keys.

```python
from fastapi import FastAPI, HTTPException, Header
from pydantic import BaseModel
import uuid
from typing import Optional

app = FastAPI()

# In production, use Redis or a database with TTL
processed_requests = {}

class Order(BaseModel):
    item: str
    quantity: int

@app.post("/orders")
async def create_order(order: Order, idempotency_key: Optional[str] = Header(None)):
    if idempotency_key is None:
        # No idempotency key -> client doesn't care about duplicates
        # But we should encourage it
        order_id = str(uuid.uuid4())
        # Process order...
        return {"order_id": order_id, "status": "created"}

    # Check if we've already processed this key
    if idempotency_key in processed_requests:
        # Return the stored result without reprocessing
        return processed_requests[idempotency_key]

    # First time seeing this key: process and store
    order_id = str(uuid.uuid4())
    # Simulate some work (e.g., DB insert, payment)
    # ...
    result = {"order_id": order_id, "status": "created"}
    processed_requests[idempotency_key] = result
    return result
```

**Client side** - how you'd call it with retries:

```python
import requests
import uuid

def create_order_with_retry(item, quantity):
    # Generate a key that represents this logical operation
    idempotency_key = str(uuid.uuid4())
    url = "http://localhost:8000/orders"
    payload = {"item": item, "quantity": quantity}
    headers = {"Idempotency-Key": idempotency_key}

    for attempt in range(3):
        try:
            response = requests.post(url, json=payload, headers=headers, timeout=2)
            response.raise_for_status()
            return response.json()
        except requests.exceptions.RequestException as e:
            if attempt == 2:
                raise
            # Retry with the same key
            continue
```

### Example 2: Idempotency via database unique constraint (SQLite)

```python
import sqlite3
import uuid

conn = sqlite3.connect('payments.db')
cursor = conn.cursor()

cursor.execute('''
CREATE TABLE IF NOT EXISTS payments (
    payment_id TEXT PRIMARY KEY,
    amount REAL,
    status TEXT
)
''')
conn.commit()

def process_payment(payment_id, amount):
    # payment_id is unique; if it already exists, the INSERT fails
    try:
        cursor.execute(
            "INSERT INTO payments (payment_id, amount, status) VALUES (?, ?, ?)",
            (payment_id, amount, "processed")
        )
        conn.commit()
        return {"status": "processed", "new": True}
    except sqlite3.IntegrityError:
        # Payment already exists, return existing record
        cursor.execute("SELECT amount, status FROM payments WHERE payment_id = ?", (payment_id,))
        row = cursor.fetchone()
        return {"status": row[1], "new": False, "amount": row[0]}

# Example usage
payment_id = str(uuid.uuid4())  # unique per logical payment
result1 = process_payment(payment_id, 50.0)
print(result1)  # {'status': 'processed', 'new': True}

# Simulate retry with same payment_id
result2 = process_payment(payment_id, 50.0)
print(result2)  # {'status': 'processed', 'new': False}
```

### Example 3: Using `upsert` in PostgreSQL (via SQLAlchemy)

```python
from sqlalchemy import create_engine, Table, Column, Integer, String, MetaData, insert
from sqlalchemy.dialects.postgresql import insert as pg_insert
import uuid

engine = create_engine('postgresql://user:pass@localhost/db')
metadata = MetaData()

orders = Table('orders', metadata,
    Column('order_id', String, primary_key=True),
    Column('item', String),
    Column('quantity', Integer)
)

metadata.create_all(engine)

def create_order_idempotent(order_id, item, quantity):
    stmt = pg_insert(orders).values(
        order_id=order_id,
        item=item,
        quantity=quantity
    )
    # If order_id already exists, do nothing
    stmt = stmt.on_conflict_do_nothing(index_elements=['order_id'])
    with engine.begin() as conn:
        result = conn.execute(stmt)
        if result.rowcount == 0:
            # Already existed, fetch existing
            sel = orders.select().where(orders.c.order_id == order_id)
            existing = conn.execute(sel).first()
            return {"order_id": existing.order_id, "status": "already existed"}
        return {"order_id": order_id, "status": "created"}
```

> [!NOTE]
> The key idea in all examples: **the unique identifier (idempotency key or natural key) is what makes the operation idempotent**. If you don't have a way to recognize that a request is a duplicate, you can't be idempotent.

---

## ⚖️ Idempotent vs Safe vs Non-Idempotent

| Property | Idempotent | Safe | Non-Idempotent |
|----------|------------|------|----------------|
| **Definition** | Multiple identical requests have the same effect as one | Request does not modify resources (read-only) | Multiple requests may have different effects |
| **Example** | `PUT /users/123` (set name to "Alice"), `DELETE /users/123` | `GET /users/123`, `HEAD /users/123` | `POST /users` (creates new user each time) |
| **Retry safety** | Safe to retry automatically | Safe to retry automatically | **Not safe** without idempotency keys |
| **Side effects** | May have side effects (like updating), but same side effect each time | No side effects | Side effects accumulate with each request |
| **How to make idempotent** | Use `PUT`/`DELETE` correctly | Already safe | Add idempotency keys or unique constraints |

> [!IMPORTANT]
> **Safe methods are automatically idempotent**, because they have no side effects. But not all idempotent methods are safe - `PUT` and `DELETE` modify state but are idempotent.

---

## ⚠️ Common Mistakes & Gotchas

### 1. Assuming `POST` is automatically idempotent

This is the #1 mistake. People build a `POST` endpoint, add client retries, and then wonder why duplicate records appear. If you have retries, you must design for idempotency.

> [!WARNING]
> **Story time:** A payment service I worked on used `POST /charge` with no idempotency key. A network glitch caused the client to retry the request 3 times. The customer got charged 3 times. Support spent a week refunding. Always use idempotency keys for non-idempotent operations.

### 2. Not storing the idempotency key long enough

If you store idempotency keys in memory or with a short TTL, a client might retry after the key has expired, causing a duplicate. Keys should be stored long enough to cover any realistic retry window (at least 24 hours, often 7 days). Consider using a persistent store like Redis with TTL or a database table.

### 3. Using a random key for each retry

The client must generate the idempotency key **once per logical operation** and reuse the same key across retries. If each retry gets a new key, the server sees them as different requests and processes each one.

```diff
- for attempt in range(3):
-     key = str(uuid.uuid4())  # ❌ new key each time
-     send_request(key, payload)

+ key = str(uuid.uuid4())  # ✅ same key for all retries
+ for attempt in range(3):
+     send_request(key, payload)
```

### 4. Race conditions

Two requests with the same idempotency key may arrive at the same time. Your check-then-act logic (`if key exists -> return stored, else -> process and store`) can have a race condition: both see "not exists" and both process. To prevent this, you need an atomic operation, like:

- A unique constraint in the database (insert will fail for the second one).
- A distributed lock (e.g., Redis `SET NX`).
- A transaction with proper isolation.

### 5. Not making the *entire operation* idempotent

If your operation consists of multiple steps (e.g., charge credit card, then update database), making only the database update idempotent is not enough. The charge could still happen twice if the first step is retried. You need to make the whole sequence idempotent, usually by wrapping it in a transaction or using the idempotency key at the highest level.

### 6. Ignoring idempotency for `DELETE` and `PUT`

Although `DELETE` and `PUT` are technically idempotent, a `DELETE` of a resource that doesn't exist might return a 404, and a `PUT` might create a resource if it doesn't exist. That's okay; idempotency doesn't mean the response is always 200. The key is that the final state is the same. But some clients treat 404 as an error and retry, causing confusion. Be explicit about what responses mean.

---

## ✅ When to Use It (and When Not To)

### Use idempotency when:

- You have **client retries** (network calls, mobile apps, webhooks).
- Your operation **changes state** in a way that would be harmful if repeated (payments, order creation, email sending, inventory updates).
- You're building **RESTful APIs** that might be called by third parties you don't control.
- You're using **message queues** with at-least-once delivery (most do). Your consumers need to be idempotent.

### You can skip idempotency when:

- The operation is **naturally idempotent** (like setting a value, updating a timestamp to now, or deleting by unique ID).
- The operation has **no side effects** (pure reads).
- You have **exactly-once delivery guarantees** (rare, and even then it's often an illusion).
- You're in a **single-process, single-threaded** environment with no network (but that's rare nowadays).

> [!TIP]
> **When in doubt, make it idempotent.** It's easier to add a unique constraint or an idempotency key upfront than to debug duplicate data later.

---

## 📝 TL;DR / Cheatsheet

- **Idempotency** = doing the same operation multiple times has the same effect as doing it once.
- **Why it matters** = networks fail, clients retry, message brokers deliver at-least-once. Idempotency prevents duplicate side effects.
- **How to achieve it**:
  - Use **idempotency keys** for non-idempotent methods like `POST`. Client generates a unique key per logical operation, sends it in a header (e.g., `Idempotency-Key`), and reuses it across retries.
  - Use **database unique constraints** to reject duplicates at the storage layer.
  - Use **idempotent HTTP methods** correctly: `PUT`, `DELETE`, `GET`, `HEAD`, `OPTIONS`.
- **Gotchas**:
  - Don't generate a new key on each retry.
  - Store keys long enough (at least a day).
  - Prevent race conditions with unique constraints or locks.
  - Make the *entire operation* idempotent, not just one part.
- **Always assume retries will happen.** Design for them.

### Quick Python checklist

- [ ] For `POST` endpoints, accept an `Idempotency-Key` header and store processed keys.
- [ ] For critical operations, use a unique constraint in the database (`INSERT ... ON CONFLICT DO NOTHING`).
- [ ] For message consumers, make your processing logic idempotent (e.g., by checking a processed-message table).
- [ ] Test your idempotency by sending the same request twice and verifying the side effect only happens once.

---

## 🔗 Further Reading

- [Stripe's Idempotency Documentation](https://stripe.com/docs/idempotency) - the gold standard for API idempotency.
- [RFC 7231: HTTP Semantics (Section 4.2.2: Idempotent Methods)](https://datatracker.ietf.org/doc/html/rfc7231#section-4.2.2)
- [Martin Fowler on Idempotency](https://martinfowler.com/articles/patterns-of-distributed-systems/idempotent-receiver.html) - part of his Patterns of Distributed Systems.
- [Designing Idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-apis/) - AWS Builders' Library.

