# Monitoring - Health, Availability, Performance, Security, Usage, Instrumentation, Visualization & Alerts

> Monitoring is how you know your system is alive, healthy, and doing what it's supposed to. It's not just dashboards and alerts - it's the difference between "we found out from a user" and "we fixed it before they noticed."

## Table of Contents

- [The Problem This Solves](#-the-problem-this-solves)
- [The Core Idea](#-the-core-idea-in-plain-english)
- [How It Actually Works](#-how-it-actually-works)
  - [Health Monitoring](#health-monitoring)
  - [Availability Monitoring](#availability-monitoring)
  - [Performance Monitoring](#performance-monitoring)
  - [Security Monitoring](#security-monitoring)
  - [Usage Monitoring](#usage-monitoring)
  - [Instrumentation](#instrumentation)
  - [Visualization](#visualization)
  - [Alerts](#alerts)
- [Let's See It In Code](#-lets-see-it-in-code)
  - [Health Checks with FastAPI](#health-checks-with-fastapi)
  - [Metrics with Prometheus Client](#metrics-with-prometheus-client)
  - [Structured Logging](#structured-logging)
  - [Distributed Tracing with OpenTelemetry](#distributed-tracing-with-opentelemetry)
- [Logs vs Metrics vs Traces](#-logs-vs-metrics-vs-traces)
- [Common Mistakes & Gotchas](#-common-mistakes--gotchas)
- [When to Use It (and When Not To)](#-when-to-use-it-and-when-not-to)
- [TL;DR / Cheatsheet](#-tldr--cheatsheet)
- [Further Reading](#-further-reading)

---

## 🤔 The Problem This Solves

You've built a system. It works in development. You deploy it. Now it's 2 a.m. and your pager goes off because the database is down, or latency spiked, or someone is brute-forcing your login endpoint. Without monitoring, you'd be blind. You'd rely on users to tell you something's wrong - and by then, it's too late.

Monitoring solves the fundamental problem of **knowing what's happening inside a running system without manually watching it all the time**. It answers questions like:

- Is the service up? (Health)
- Is it available to users right now? (Availability)
- How fast is it? (Performance)
- Is it under attack? (Security)
- Are people using the new feature? (Usage)
- Which part is slow? (Instrumentation/Tracing)
- What does the current state look like at a glance? (Visualization)
- How do I know when something breaks? (Alerts)

Without monitoring, you're flying blind, and every incident becomes a fire drill. With good monitoring, you can detect issues early, diagnose faster, and even prevent outages.

---

## 🧠 The Core Idea (in plain English)

Monitoring is about **collecting signals from your system, storing them, visualizing them, and alerting on anomalies**. It's the difference between *reactive* firefighting and *proactive* maintenance.

Think of monitoring like the dashboard of a car:

- **Health** = the engine check light. Is the car running at all?
- **Availability** = the fuel gauge. Can you actually drive it?
- **Performance** = the speedometer and RPM. How well is it running?
- **Security** = the alarm system and locks. Is someone trying to break in?
- **Usage** = the odometer and trip computer. How much and how are you using it?
- **Instrumentation** = the sensors throughout the car that feed data to the dashboard.
- **Visualization** = the dashboard itself - gauges, lights, and screens.
- **Alerts** = the warning buzzer when you're about to overheat.

In software, these correspond to metrics, logs, and traces - the three pillars of observability. But monitoring is broader: it includes security events, business metrics, synthetic checks, and more.

A key distinction: **monitoring** tells you *when* something is wrong, while **observability** helps you figure out *why*. They overlap, but good monitoring systems combine both.

---

## 🔍 How It Actually Works

Let's break down each component. I'll explain what it is, why it matters, and how to implement it in Python.

### Health Monitoring

Health monitoring answers the question: **"Is the process/service alive and functional?"** It's the most basic level - the liveness probe.

There are two types of health checks:

- **Liveness**: Is the process running? If this fails, the orchestrator (Kubernetes, Docker) should restart the container.
- **Readiness**: Is the service ready to accept traffic? For example, has it connected to the database, loaded configuration, or warmed caches? If readiness fails, the load balancer should stop sending requests.

**Example health check endpoint**:

```python
from fastapi import FastAPI, HTTPException
import psutil

app = FastAPI()

@app.get("/health/live")
def liveness():
    # Just returns OK if the process is alive
    return {"status": "alive"}

@app.get("/health/ready")
def readiness():
    # Check if dependencies are available
    db_ok = check_database_connection()
    cache_ok = check_cache_connection()
    if db_ok and cache_ok:
        return {"status": "ready"}
    raise HTTPException(status_code=503, detail="Not ready")
```

### Availability Monitoring

Availability is about **whether the service is actually usable by end users**. It's often measured as a percentage: "99.9% uptime" (three nines). But that number alone can be misleading. You need to define **Service Level Indicators (SLIs)** and **Service Level Objectives (SLOs)**.

- **SLI**: a measurable metric like request latency, error rate, or throughput.
- **SLO**: a target for that metric, e.g., "99% of requests complete in under 200ms."
- **Error budget**: the allowed amount of failure (100% – SLO). This is what you spend on risky deployments.

Synthetic monitoring involves running scripted checks from external locations to simulate user interactions (e.g., ping your API every minute). Tools like UptimeRobot, Pingdom, or your own scripts.

**Python synthetic check example**:

```python
import requests
import time

def synthetic_check(url, expected_status=200, timeout=5):
    start = time.time()
    try:
        resp = requests.get(url, timeout=timeout)
        latency = time.time() - start
        return {
            "url": url,
            "status": resp.status_code,
            "latency_ms": latency * 1000,
            "success": resp.status_code == expected_status
        }
    except Exception as e:
        return {"url": url, "success": False, "error": str(e)}
```

### Performance Monitoring

Performance monitoring tracks **how fast and efficiently** your system runs. This includes:

- **Latency**: time to complete a request (p50, p95, p99).
- **Throughput**: requests per second.
- **Resource utilization**: CPU, memory, disk I/O, network.
- **Error rate**: percentage of failed requests.
- **Database query times**, cache hit ratios, queue lengths.

Application Performance Monitoring (APM) tools like New Relic, Datadog, or open-source ones like Prometheus + Grafana collect these metrics.

**Python with Prometheus client**:

```python
from prometheus_client import Counter, Histogram, generate_latest

REQUEST_COUNT = Counter('http_requests_total', 'Total HTTP requests', ['method', 'endpoint'])
REQUEST_LATENCY = Histogram('http_request_duration_seconds', 'Request latency', ['endpoint'])

def handle_request(method, endpoint):
    REQUEST_COUNT.labels(method=method, endpoint=endpoint).inc()
    with REQUEST_LATENCY.labels(endpoint=endpoint).time():
        # process request
        pass
```

### Security Monitoring

Security monitoring is about **detecting and responding to malicious or unauthorized activity**. This includes:

- Audit logs: who did what, when.
- Intrusion detection: spotting brute-force attempts, SQL injection, unusual traffic patterns.
- Anomaly detection: deviations from normal behavior (e.g., user logging in from a new location).
- Real-time alerting for critical security events.

You should log security-relevant events: failed logins, permission changes, API key usage, etc. Use tools like OSSEC, Wazuh, or commercial SIEMs.

**Python security logging example**:

```python
import logging
import time

security_logger = logging.getLogger("security")
security_logger.setLevel(logging.INFO)

def log_failed_login(username, ip):
    security_logger.warning(f"Failed login attempt for {username} from {ip} at {time.time()}")
```

### Usage Monitoring

Usage monitoring tracks **how users interact with your product**. This is more about business metrics than system health:

- Active users (daily, weekly, monthly).
- Feature adoption rates.
- Conversion funnels.
- Error messages users encounter.
- User demographics or segments.

This data often comes from analytics tools (Google Analytics, Mixpanel) but you can also instrument your backend to track events.

**Python event tracking**:

```python
def track_event(user_id, event_name, properties=None):
    # Send to analytics or log
    analytics.log_event(user_id, event_name, properties or {})
```

### Instrumentation

Instrumentation is the process of **adding code to collect metrics, logs, and traces**. You can do it manually (adding counters, timers) or automatically (using libraries that inject instrumentation). Key approaches:

- **Metrics**: counters, gauges, histograms.
- **Structured logging**: JSON logs with consistent fields.
- **Distributed tracing**: propagate a trace ID across services.

**Python with OpenTelemetry** (automatic instrumentation for FastAPI, requests, etc.):

```python
from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor

trace.set_tracer_provider(TracerProvider())
trace.get_tracer_provider().add_span_processor(
    BatchSpanProcessor(OTLPSpanExporter())
)

app = FastAPI()
FastAPIInstrumentor.instrument_app(app)
```

### Visualization

Visualization turns raw data into **dashboards and charts** that humans can understand at a glance. Tools like Grafana, Kibana, or Datadog dashboards.

Good dashboards:

- Show high-level status first (green/red).
- Allow drill-down into details.
- Include key metrics: latency, error rate, traffic, resource usage.
- Are tailored to audience (ops vs. developers vs. business).

**Mermaid diagram of monitoring architecture**:

```mermaid
flowchart LR
    A[Services] -->|metrics| B[Prometheus]
    A -->|logs| C[Elasticsearch]
    A -->|traces| D[Jaeger]
    B --> E[Grafana]
    C --> F[Kibana]
    D --> G[Grafana or Jaeger UI]
    E --> H[Alertmanager]
    F --> H
    H -->|alerts| I[PagerDuty/Slack/Email]
```

### Alerts

Alerts notify humans **when something requires attention**. The key is to avoid alert fatigue - too many false positives or low-priority alerts cause people to ignore them.

Good alerting practices:

- Alert on **symptoms**, not causes. (Alert "user-facing error rate high", not "CPU > 80%".)
- Set thresholds based on SLOs and historical baselines.
- Use severity levels: critical, warning, info.
- Include runbooks in alert notifications.
- Group and deduplicate alerts.

**Python alerting example using Prometheus Alertmanager**:

```yaml
groups:
- name: example
  rules:
  - alert: HighErrorRate
    expr: rate(http_requests_total{status="500"}[5m]) > 0.05
    for: 10m
    labels:
      severity: critical
    annotations:
      summary: "High error rate on {{ $labels.endpoint }}"
      description: "Error rate is above 5% for 10 minutes."
```

---

## 💻 Let's See It In Code

### Health Checks with FastAPI

```python
from fastapi import FastAPI, HTTPException
from sqlalchemy import create_engine, text

app = FastAPI()
engine = create_engine("postgresql://user:pass@localhost/db")

@app.get("/health/live")
def liveness():
    return {"status": "alive"}

@app.get("/health/ready")
def readiness():
    try:
        with engine.connect() as conn:
            conn.execute(text("SELECT 1"))
        return {"status": "ready"}
    except Exception:
        raise HTTPException(status_code=503, detail="Database not reachable")
```

### Metrics with Prometheus Client

```python
from prometheus_client import start_http_server, Counter, Histogram
import random
import time

REQUEST_COUNT = Counter('app_requests_total', 'Total app requests')
REQUEST_LATENCY = Histogram('app_request_latency_seconds', 'Request latency')

def process_request():
    REQUEST_COUNT.inc()
    with REQUEST_LATENCY.time():
        time.sleep(random.random() * 0.5)

if __name__ == '__main__':
    start_http_server(8000)  # metrics available at localhost:8000/metrics
    while True:
        process_request()
```

### Structured Logging

```python
import logging
import json

class JsonFormatter(logging.Formatter):
    def format(self, record):
        log_data = {
            "timestamp": self.formatTime(record),
            "level": record.levelname,
            "message": record.getMessage(),
            "logger": record.name,
        }
        if hasattr(record, 'extra_fields'):
            log_data.update(record.extra_fields)
        return json.dumps(log_data)

logger = logging.getLogger("app")
handler = logging.StreamHandler()
handler.setFormatter(JsonFormatter())
logger.addHandler(handler)
logger.setLevel(logging.INFO)

logger.info("User logged in", extra={"extra_fields": {"user_id": 123, "ip": "1.2.3.4"}})
```

### Distributed Tracing with OpenTelemetry

```python
# pip install opentelemetry-api opentelemetry-sdk opentelemetry-instrumentation-fastapi opentelemetry-exporter-otlp

from fastapi import FastAPI
from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
import requests

trace.set_tracer_provider(TracerProvider())
trace.get_tracer_provider().add_span_processor(
    BatchSpanProcessor(OTLPSpanExporter(endpoint="http://localhost:4317"))
)

app = FastAPI()
FastAPIInstrumentor.instrument_app(app)

@app.get("/")
def root():
    with trace.get_tracer(__name__).start_as_current_span("do_work"):
        # Simulate work
        requests.get("http://example.com")
        return {"message": "done"}
```

---

## ⚖️ Logs vs Metrics vs Traces

| Aspect | Logs | Metrics | Traces |
|--------|------|---------|--------|
| **What they are** | Immutable, timestamped events with arbitrary text/JSON | Numeric time series data (counters, gauges, histograms) | A record of a request's path through distributed services |
| **Typical use case** | Debugging specific errors, audit trails | Monitoring trends, alerting on thresholds | Debugging latency across microservices |
| **Volume** | Can be very high | Aggregated, lower volume | Per request, moderate volume |
| **Storage** | Elasticsearch, Loki | Prometheus, InfluxDB | Jaeger, Zipkin, Tempo |
| **Queryability** | Free-text search | Aggregations, time-based | Filter by trace ID, service, operation |
| **Example** | `ERROR: database connection failed` | `http_requests_total{status="500"} 123` | Span: service A -> service B -> service C |

**Monitoring vs Observability**: Monitoring is about known failure modes ("is CPU high?"). Observability is about being able to ask arbitrary questions about your system ("why did latency spike for this user?"). The three pillars (logs, metrics, traces) enable observability.

---

## ⚠️ Common Mistakes & Gotchas

1. **Alert fatigue**: Too many alerts, too noisy, no severity levels. People start ignoring them, and a real incident gets missed.
   > [!WARNING]
   > I once saw a team with 200+ alerts per day. They tuned them down to ~10 meaningful ones and response time improved dramatically.

2. **Monitoring the wrong things**: Focusing only on infrastructure (CPU, memory) and ignoring user-facing metrics like latency and error rate. Users don't care if your CPU is 90%; they care if the page loads in 5 seconds.
3. **Not having baselines**: Alerts based on absolute thresholds (e.g., "CPU > 80%") are brittle. Use dynamic thresholds based on historical patterns.
4. **Ignoring security logs**: Many teams log but never review security events until after a breach. Set up alerts for critical security events.
5. **Missing synthetic checks**: Real user monitoring (RUM) is great, but synthetic checks catch issues before users even notice, especially during low-traffic periods.
6. **Black box monitoring only**: Only checking if the process is up (liveness) without checking functionality (readiness). A process can be alive but useless.
7. **Not correlating metrics/logs/traces**: When debugging, you need to jump from a metric anomaly to related logs and traces. Without correlation, diagnosis is slow.
8. **Over-instrumenting**: Adding too many metrics/logs can cause performance overhead and noise. Only instrument what matters.
9. **Alerting on causes, not symptoms**: Alerting "CPU high" is less useful than "latency high". CPU might be high for a good reason (batch job). Alert on user impact.
10. **No runbooks**: When an alert fires, what should the on-call do? Include a link to a runbook in the alert notification.

---

## ✅ When to Use It (and When Not To)

### Use monitoring when:

- **Production systems**: always. If it's serving real users, you need monitoring.
- **Microservices**: distributed systems are impossible to debug without tracing and metrics.
- **High-traffic or revenue-critical services**: downtime = lost money.
- **Regulated industries**: compliance requires audit logs.
- **Startups**: even early, basic health checks and error tracking help.

### You can skip (or minimize) monitoring when:

- **Personal projects or prototypes**: not worth the overhead.
- **Internal tools with few users**: maybe basic logging is enough.
- **One-off scripts**: no need.
- **If the system is not critical**: but even then, a simple uptime check is nice.

> [!TIP]
> **Start small.** For a new project, start with health endpoints, basic metrics (requests, latency, errors), and log aggregation. Add tracing when you have multiple services.

---

## 📝 TL;DR / Cheatsheet

- **Health**: liveness (process alive) and readiness (dependencies OK). Endpoints `/health/live`, `/health/ready`.
- **Availability**: SLIs, SLOs, error budgets. Synthetic checks. Uptime percentage.
- **Performance**: latency (p50/p95/p99), throughput, resource usage, error rate. Use APM.
- **Security**: audit logs, intrusion detection, anomaly detection. Log failed logins, permission changes.
- **Usage**: track feature adoption, active users, business metrics. Event tracking.
- **Instrumentation**: add metrics (Prometheus), logs (structured JSON), traces (OpenTelemetry). Use auto-instrumentation.
- **Visualization**: dashboards (Grafana, Kibana). Show high-level status, allow drill-down.
- **Alerts**: alert on symptoms, not causes. Use severity levels, runbooks, avoid alert fatigue.

### Quick Python snippets

```python
# Health check
@app.get("/health/ready")
def readiness():
    return {"status": "ready"} if db_ok() else (503, "Not ready")

# Counter
REQUEST_COUNT.inc()

# Histogram
with REQUEST_LATENCY.time():
    do_work()

# Structured log
logger.info("event", extra={"user_id": 123})

# Trace span
with tracer.start_as_current_span("operation"):
    pass
```

---

## 🔗 Further Reading

- [Google SRE Book: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [OpenTelemetry Python Docs](https://opentelemetry.io/docs/instrumentation/python/)
- [Grafana Dashboards](https://grafana.com/grafana/dashboards/)
- [The Three Pillars of Observability](https://www.oreilly.com/library/view/distributed-systems-observability/9781492033431/ch04.html)

