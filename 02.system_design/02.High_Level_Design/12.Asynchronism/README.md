# Asynchronism - Back Pressure, Task Queues, Message Queues

> Asynchronism is the art of not making the user wait while you do slow stuff. Back pressure, task queues, and message queues are three tools that let you say "I'll get to it" *without* your system collapsing under the load.

## Table of Contents

- [The Problem This Solves](#-the-problem-this-solves)
- [The Core Idea](#-the-core-idea-in-plain-english)
- [Back Pressure](#-back-pressure)
- [Task Queues](#-task-queues)
- [Message Queues](#-message-queues)
- [Back Pressure vs Task Queues vs Message Queues](#-back-pressure-vs-task-queues-vs-message-queues)
- [Common Mistakes & Gotchas](#-common-mistakes--gotchas)
- [When to Use It (and When Not To)](#-when-to-use-it-and-when-not-to)
- [TL;DR / Cheatsheet](#-tldr--cheatsheet)
- [Further Reading](#-further-reading)

---

## 🤔 The Problem This Solves

Imagine you're building a web app where a user uploads an image, and then your server does three things:

1. Resize the image into multiple thumbnails.
2. Run an AI model to detect if it contains a cat.
3. Send a confirmation email.

If you do all that synchronously inside the HTTP request handler, the user stares at a spinner for 10–30 seconds. Worse, every in‑flight request ties up a web worker, and your server can only handle a handful of concurrent uploads. Add a sudden burst of traffic (Black Friday, viral tweet, etc.), and your server runs out of threads → requests pile up → timeouts → cascading failure. Sound familiar?

The root cause? **Tight coupling between the fast part (accepting the request) and the slow part (doing the work).**

Asynchronism breaks that coupling. The server accepts the request quickly, shoves the work somewhere else (a queue, a worker, a message broker), and immediately returns "Got it! We'll email you when it's done." The slow stuff happens in the background, at a pace that the system can actually handle.

This is not just about user experience - it's about **system resilience**. If a downstream service is slow or down, queues let you buffer work instead of dropping it. And *back pressure* ensures the buffer doesn't overflow and take everything down with it.

---

## 🧠 The Core Idea (in plain English)

Think of a restaurant kitchen.

- **Synchronous** = The waiter takes your order, walks to the kitchen, stands there while the chef cooks, then carries the food back to you. The waiter is blocked the whole time, and can't serve other tables.
- **Asynchronous with a task queue** = The waiter writes the order on a ticket, clips it to a rail in the kitchen, and immediately goes back to the dining room. The chef picks up tickets when ready. The waiter doesn't wait for the food - another waiter might deliver it later.
- **Message queues** = The same idea but between different restaurants or food trucks. The order ticket gets sent to a central dispatcher (broker), which routes it to whichever kitchen can handle it.

**Back pressure** = The kitchen has only so much counter space. If the rail gets too full, the waiter must slow down taking orders, or the kitchen tells the waiter "stop sending tickets for 5 minutes." Without that, tickets fall on the floor and nobody gets fed.

In software:

- **Task queue** = a buffer that holds units of work (tasks) to be processed asynchronously by worker processes.
- **Message queue** = a more general buffer that holds messages (events, commands, data) exchanged between producers and consumers, often via a broker that handles routing, persistence, and delivery guarantees.
- **Back pressure** = any mechanism that prevents a producer from overwhelming a consumer when the consumer is slower.

The common thread: **decouple the production of work from the consumption of work**. Let each side run at its own speed, and add a buffer (queue) between them to absorb bursts. Use back pressure to keep the buffer from growing infinitely.

---

## 🔍 Back Pressure

### What is back pressure?

Back pressure is the *signal* that flows backwards from a slow consumer to its producer, saying: "Hey, slow down, I can't keep up."

Without back pressure, the producer keeps shoving data at full speed. The consumer falls further behind. The queue grows without bound → memory exhaustion → crash. Or, if the queue is unbounded and on disk, you run out of disk space. Or the consumer's event loop gets starved and latency skyrockets.

Back pressure is about **bounded queues and flow control**.

### How it works in practice

A common pattern: a **bounded queue** (e.g., max size 100). When the queue is full, the producer either:

- **Blocks** (waits until there's space).
- **Drops** the item (maybe logs an error).
- **Applies a different strategy** (e.g., sample, coalesce, or apply back pressure further upstream).

In Python's `asyncio`, `asyncio.Queue` has a `maxsize` parameter. When you `await queue.put(item)` and the queue is full, it waits until a consumer frees a slot. That's back pressure built right in.

```python
import asyncio

async def producer(queue):
    for i in range(100):
        print(f"Producing {i}")
        await queue.put(i)  # blocks if queue is full (back pressure!)
    print("Producer done")

async def consumer(queue):
    while True:
        item = await queue.get()
        print(f"Consuming {item}")
        await asyncio.sleep(0.5)  # slow consumer
        queue.task_done()

async def main():
    queue = asyncio.Queue(maxsize=10)  # bounded queue -> back pressure
    prod = asyncio.create_task(producer(queue))
    cons = asyncio.create_task(consumer(queue))
    await asyncio.gather(prod, cons)

asyncio.run(main())
```

In this example, the producer will quickly fill the queue to 10, then pause until the consumer takes an item. The consumer is deliberately slow (0.5s per item), so the producer is throttled to roughly 2 items per second, matching the consumer's pace. That's back pressure.

Other back pressure mechanisms:

- **TCP flow control**: the receiving side advertises a window size; sender can't send more than that without acknowledgment.
- **Reactive Streams** (e.g., Project Reactor, RxJava, or Python's `reactivex`): a subscriber can signal `request(n)` to ask for only `n` items at a time.
- **HTTP 429 Too Many Requests** and rate limiting: an API tells the client to slow down.
- **Kafka consumer lag**: consumers track their offset behind the latest message; if lag grows too large, you can alert and scale consumers, or the broker can apply quotas.

### Back pressure is not just for queues

It applies any time there's a producer/consumer imbalance: reading from a file, streaming a large response, connecting two microservices, or processing a data pipeline.

> [!TIP]
> **Mental model:** Think of back pressure like a waiter at a buffet. The kitchen puts out food as fast as it can. If the serving trays are all full, the kitchen stops cooking until the waiters take some away. The "full tray" is the bounded buffer, and the kitchen's pause is back pressure.

### When you *don't* need back pressure

If you can guarantee the consumer is always faster than the producer, or you have infinite resources (cloud autoscaling?), you might skip it. But in practice, you should always assume the consumer can be slow (network hiccup, GC pause, database lock) and design for it.

---

## 💻 Task Queues

### What is a task queue?

A task queue is a system that lets you run **background jobs** asynchronously. You enqueue a *task* (a unit of work like "send email to user #123", "resize image", "generate report") and one or more *worker* processes pick it up and execute it.

Task queues are the workhorse of web apps for anything that shouldn't block the request/response cycle, that might take longer than a few hundred milliseconds, or that needs to be retried on failure.

Common Python task queue libraries:

| Library | Description | Brokers Supported |
|---------|-------------|-------------------|
| **Celery** | The most popular, feature-rich (scheduling, retries, monitoring) | RabbitMQ, Redis, AWS SQS, etc. |
| **RQ** (Redis Queue) | Simple, Redis-only, easy to get started | Redis |
| **Dramatiq** | Lightweight, modern, built on top of RabbitMQ/Redis | RabbitMQ, Redis |
| **Huey** | Tiny, SQLite/Redis, single-file | Redis, SQLite |

### How it works: producer, broker, worker

```mermaid
flowchart LR
    A[Web App<br>Producer] -->|enqueue task| B[Broker<br>e.g., Redis/RabbitMQ]
    B -->|dequeue task| C[Worker 1]
    B -->|dequeue task| D[Worker 2]
    C --> E[Result Backend<br>optional]
    D --> E
    E -->|fetch result| A
```

1. **Producer** (your web app) creates a task and sends it to the broker.
2. **Broker** stores the task in a queue (FIFO typically) and persists it (so it survives crashes).
3. **Workers** run as separate processes/containers, continuously polling the broker for new tasks.
4. When a worker finishes, it can store the result in a *result backend* (Redis, database) if the producer cares about the outcome.

### Python example with Celery

**tasks.py**
```python
from celery import Celery
import time

app = Celery('tasks', broker='redis://localhost:6379/0', backend='redis://localhost:6379/1')

@app.task(bind=True, max_retries=3, default_retry_delay=5)
def send_welcome_email(self, user_id):
    try:
        # Simulate sending email
        time.sleep(2)
        print(f"Email sent to user {user_id}")
        return f"success for {user_id}"
    except Exception as exc:
        # Retry on transient failure
        raise self.retry(exc=exc)
```

**producer.py**
```python
from tasks import send_welcome_email

# Enqueue the task; returns immediately
result = send_welcome_email.delay(42)
print(f"Task enqueued: {result.id}")
# Later, you can fetch the result:
# print(result.get(timeout=10))
```

**Run a worker:**
```bash
celery -A tasks worker --loglevel=info
```

Now the web request just calls `send_welcome_email.delay(user_id)` and moves on. The email is sent in the background, with automatic retries if it fails.

### Task queues vs. just using threads?

Threads/processes inside the same app are simpler but fragile: if the web server crashes, in‑memory jobs are lost. Task queues give you:

- **Persistence**: jobs survive restarts.
- **Scalability**: add more workers on separate machines.
- **Retries & dead-letter handling**.
- **Monitoring**: queue length, job failures, processing time.
- **Scheduling**: run at specific times (cron-like).

> [!NOTE]
> You can think of a task queue as a **durable, distributed thread pool**.

### Back pressure in task queues

If your workers are all busy, tasks pile up in the broker. Most brokers (Redis, RabbitMQ) can handle large queues, but memory/disk is finite. You should monitor queue length and set alerts. If queue length grows too much, you need more workers - or you need back pressure at the producer side (e.g., reject new job submissions when the queue exceeds a threshold).

---

## 📨 Message Queues

### What is a message queue?

A message queue is a broader concept than a task queue. It's a **message-oriented middleware** that enables asynchronous communication between different services or components by passing *messages* (not necessarily "tasks"). A message might be a command ("process this order"), an event ("user signed up"), or raw data.

The key difference from a task queue is that message queues often support **publish/subscribe** patterns, **routing**, **fan-out** (one message to many consumers), and are used for **event-driven architectures**.

Popular message brokers:

| Broker | Model | Strengths | Use Cases |
|--------|-------|-----------|-----------|
| **RabbitMQ** | AMQP, queues + exchanges, flexible routing | Reliable delivery, routing patterns, transactions | Task queues, RPC, order processing |
| **Apache Kafka** | Distributed log, publish/subscribe, high throughput | Scalability, replayability, stream processing | Event sourcing, analytics, data pipelines |
| **AWS SQS** | Managed simple queue | No ops, auto-scaling, dead-letter queues | Cloud-native task/message queues |
| **Redis Pub/Sub** | In‑memory pub/sub | Low latency, simple, but no persistence | Real‑time notifications, chat |

### The core components

- **Producer**: sends messages.
- **Broker**: receives, stores, routes messages (RabbitMQ, Kafka, etc.).
- **Consumer**: receives and processes messages.
- **Exchange** (RabbitMQ concept): decides which queue(s) a message goes to based on routing rules.
- **Topic** (Kafka concept): a named stream of records, partitioned for scalability.

### Python example with RabbitMQ (using `pika`)

**Producer:**
```python
import pika

connection = pika.BlockingConnection(pika.ConnectionParameters('localhost'))
channel = connection.channel()

# Declare a durable queue
channel.queue_declare(queue='order_events', durable=True)

# Publish a message
channel.basic_publish(
    exchange='',
    routing_key='order_events',
    body='{"order_id": 123, "user_id": 42}',
    properties=pika.BasicProperties(delivery_mode=2)  # make message persistent
)
print("Message sent")
connection.close()
```

**Consumer:**
```python
import pika, json

connection = pika.BlockingConnection(pika.ConnectionParameters('localhost'))
channel = connection.channel()
channel.queue_declare(queue='order_events', durable=True)

def callback(ch, method, properties, body):
    print(f"Received {body}")
    # Process order...
    ch.basic_ack(delivery_tag=method.delivery_tag)  # acknowledge

# Ensure fair dispatch: don't give more than 1 unacknowledged message to a worker
channel.basic_qos(prefetch_count=1)
channel.basic_consume(queue='order_events', on_message_callback=callback)

print('Waiting for messages. To exit press CTRL+C')
channel.start_consuming()
```

### Kafka example (simplified, using `confluent_kafka`)

```python
# Producer
from confluent_kafka import Producer

p = Producer({'bootstrap.servers': 'localhost:9092'})

def delivery_report(err, msg):
    if err is not None:
        print(f'Message delivery failed: {err}')
    else:
        print(f'Message delivered to {msg.topic()} [{msg.partition()}]')

p.produce('user_events', key='user42', value='{"event":"login"}', callback=delivery_report)
p.flush()
```

```python
# Consumer
from confluent_kafka import Consumer, KafkaError

c = Consumer({
    'bootstrap.servers': 'localhost:9092',
    'group.id': 'my-group',
    'auto.offset.reset': 'earliest'
})
c.subscribe(['user_events'])

while True:
    msg = c.poll(1.0)
    if msg is None:
        continue
    if msg.error():
        if msg.error().code() == KafkaError._PARTITION_EOF:
            continue
        else:
            print(msg.error())
            break
    print(f'Received: {msg.value().decode()}')
```

### Message queues vs task queues: a practical distinction

- **Task queue** is about *executing a function* asynchronously (like Celery). The unit of work is code to run.
- **Message queue** is about *moving data* between systems. The consumer decides what to do with it.
- A task queue often *is* built on top of a message queue (Celery uses RabbitMQ/Redis as the transport). But message queues are more general: you can use them for event-driven architectures, stream processing, and connecting microservices without implying a specific function call.

> [!IMPORTANT]
> **Message queues enable decoupling at the architectural level.** Service A publishes events to a topic; service B subscribes. A doesn't know B exists. If B is down, messages are stored in the broker (if persistent) and delivered later. That's huge for microservices.

### Back pressure in message queues

In RabbitMQ, you can set a **queue length limit** (e.g., `x-max-length`). When the limit is reached, the broker can drop messages or reject new publishes (with `x-overflow: reject-publish`). That's back pressure on the producer.

In Kafka, back pressure is trickier because Kafka is a log, not a queue. Consumers are expected to keep up; if they fall behind, their offset lags but messages are not lost (they stay in the log). Back pressure is applied by monitoring consumer lag and scaling consumers or pausing producers via application-level logic.

---

## ⚖️ Back Pressure vs Task Queues vs Message Queues

| Aspect | Back Pressure | Task Queue | Message Queue |
|--------|--------------|------------|---------------|
| **Primary purpose** | Flow control; prevent overload | Run background jobs asynchronously | Decouple services via message passing |
| **What it operates on** | Data stream or queue | Units of work (functions/tasks) | Messages (events, commands, data) |
| **Typical tool** | Bounded queues, reactive streams, TCP window | Celery, RQ, Dramatiq | RabbitMQ, Kafka, SQS |
| **Persistence** | Usually in-memory (unless part of a durable queue) | Durable (jobs survive restarts) | Often durable (but Redis pub/sub is not) |
| **Delivery semantics** | N/A (it's a mechanism) | At-least-once or at-most-once | At-least-once, at-most-once, exactly-once (Kafka transactions) |
| **Consumer model** | Single consumer (typically) | Multiple workers pull tasks from a shared queue | Can be competing consumers (queue) or pub/sub (topic) |
| **Relationship** | Applied *to* queues/streams | Often uses a message broker underneath | The underlying infrastructure for many patterns |
| **When to focus on** | When you have a fast producer and slow consumer | When you need to offload slow work from request handlers | When you need to integrate multiple services asynchronously |

They are not mutually exclusive. In a real system, you might have a task queue (Celery + Redis) that uses bounded queues internally and applies back pressure to the web app when the queue is full. Or you might have a message queue (Kafka) feeding a stream processor that applies back pressure to its source.

---

## ⚠️ Common Mistakes & Gotchas

### 1. Unbounded queues

The #1 production disaster. If your queue can grow without limit, memory or disk will run out, and the whole system crashes. Always set a max size and decide what to do when full:

- Drop new items (and log/alert).
- Apply back pressure (block the producer).
- Use a dead-letter queue for overflow.

> [!WARNING]
> In Celery, the broker (Redis) can grow unbounded if workers can't keep up. Monitor `celery inspect active_queues` and set up alerts on queue length.

### 2. Forgetting idempotency

If a worker crashes after doing the work but before acknowledging the message, the broker will redeliver it. Your task will run twice. That's why tasks should be **idempotent**: running them multiple times has the same effect as running once.

- Use unique keys and `INSERT ... ON DUPLICATE KEY UPDATE` in databases.
- For non-idempotent actions (like sending email), design for at-least-once and accept duplicates, or use a deduplication table.

### 3. Not handling poison messages

A message that always causes an exception will be retried forever, blocking the queue and burning resources. Use a **max retry count** and then route to a **dead-letter queue** for manual inspection. In Celery, set `max_retries` and `autoretry_for`. In RabbitMQ, use a dead-letter exchange.

### 4. Ignoring back pressure signals in microservices

If service A calls service B synchronously and B is slow, A's thread pool can saturate, affecting all of A's operations. Instead, make the call asynchronous (message queue) or use timeouts and circuit breakers with back pressure (e.g., reject requests when your own queue is full).

### 5. Overcomplicating with a message queue when a simple `asyncio.Queue` suffices

Not every background job needs a distributed broker. For a single process, Python's `queue.Queue` or `asyncio.Queue` is fine. Only reach for Celery/RabbitMQ when you need persistence, multiple workers across machines, or complex routing.

### 6. Not monitoring queue depth and consumer lag

You can't manage what you don't measure. Set up dashboards for:

- Queue length (tasks waiting).
- Processing time per task.
- Error rate and retry rate.
- Consumer lag (Kafka) or number of unacknowledged messages (RabbitMQ).

### 7. Assuming message order is guaranteed

Most brokers only guarantee order within a single partition/queue under specific conditions. In Kafka, order is per partition, not global. In RabbitMQ, with competing consumers, order can be lost. If you need strict ordering, use a single consumer or partition key carefully.

---

## ✅ When to Use It (and When Not To)

### Use asynchronism (queues/back pressure) when:

- A request handler is doing slow I/O (database writes, external API calls, image processing, email).
- You have variable traffic bursts and need to smooth the load.
- You want to decouple microservices so one can be down without taking down others.
- You need to retry failed operations automatically.
- You need to scale processing independently from the API tier.

### Do NOT use it when:

- The operation is fast (<50ms) and you don't expect bursts - a simple synchronous call is simpler and easier to reason about.
- You need the result immediately and the client must wait (e.g., user login validation). But you can still make it async with polling or websockets.
- The system is small and single-process; a thread pool or `asyncio` might be enough.
- You don't want to deal with the operational overhead of a broker (Redis/RabbitMQ/Kafka) - though managed services lower that cost.

> [!TIP]
> **Start simple.** If a single background thread can handle your workload, don't introduce Celery + Redis + workers. You can always add a queue later when you outgrow it.

---

## 📝 TL;DR / Cheatsheet

- **Asynchronism** = decouple production of work from consumption, using buffers (queues) and workers.
- **Back pressure** = signal from consumer to producer to slow down when the buffer is full. Implement via bounded queues, reactive streams, or protocol-level flow control. Without it → unbounded growth → crash.
- **Task queue** = durable pool of background jobs. Use Celery/RQ/Dramatiq in Python. Brokers: Redis, RabbitMQ.
- **Message queue** = general messaging infrastructure for services to communicate asynchronously. Use RabbitMQ (flexible routing), Kafka (high-throughput log), or SQS (managed).
- **Key patterns**:
  - Bounded queue → back pressure.
  - Idempotent tasks → safe retries.
  - Dead-letter queue → handle poison messages.
  - Monitor queue length and consumer lag.
  - Use `asyncio.Queue(maxsize=...)` for in-process back pressure.

### Quick Python snippets

**In‑process back pressure:**
```python
q = asyncio.Queue(maxsize=10)
await q.put(item)  # blocks when full
```

**Celery task:**
```python
@app.task(bind=True, max_retries=3)
def my_task(self, arg):
    try:
        # do work
        pass
    except Exception as e:
        raise self.retry(exc=e)
```

**RabbitMQ publish:**
```python
channel.basic_publish(exchange='', routing_key='queue', body='data', properties=BasicProperties(delivery_mode=2))
```

**Kafka produce:**
```python
producer.produce('topic', key='k', value='v')
```

---

## 🔗 Further Reading

- [Celery Documentation](https://docs.celeryq.dev/) – the standard Python task queue.
- [RabbitMQ Tutorials (Python)](https://www.rabbitmq.com/tutorials/tutorial-one-python.html) – official, hands‑on.
- [Kafka: The Definitive Guide](https://www.confluent.io/resources/kafka-the-definitive-guide/) – free e‑book.
- [Reactive Streams Specification](https://www.reactive-streams.org/) – the back pressure standard.
- [AWS SQS](https://aws.amazon.com/sqs/) – managed queues.
- [asyncio Queue docs](https://docs.python.org/3/library/asyncio-queue.html) – for in‑process back pressure.

