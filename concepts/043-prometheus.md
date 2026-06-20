# CONCEPT 043 — What is Prometheus?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Prometheus is an open-source monitoring system that collects numeric
time-series metrics from application endpoints at regular intervals.
It stores them for querying, alerting, and dashboarding.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a hospital nurse doing rounds:
  Prometheus = The nurse visiting each patient every 15 seconds
  /metrics endpoint = The patient's vitals chart on the clipboard
  Histogram = Recording not just heart rate, but the full
    distribution of heart rate over time
  Scrape interval = How often the nurse checks each patient
  If heart rate spikes above threshold → trigger an alert

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. PULL-based model — Prometheus scrapes /metrics; apps don't push
  2. collectDefaultMetrics() gives CPU, memory, event loop, GC stats for FREE
  3. Labels (method, route, status_code) allow fine-grained PromQL filtering

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  In backend/src/app.js, we use the prom-client npm package:

  1. System metrics (automatic):
     promClient.collectDefaultMetrics()
     → CPU usage, memory, event loop lag, garbage collection

  2. Custom histogram:
     new promClient.Histogram({
       name: 'http_request_duration_seconds',
       help: 'Duration of HTTP requests in seconds',
       labelNames: ['method', 'route', 'status_code'],
       buckets: [0.1, 0.3, 0.5, 1, 3, 5]
     })

  3. Middleware (records every request):
     const end = httpDuration.startTimer()
     res.on('finish', () => {
       end({ method, route, status_code })
     })

  4. Endpoint:
     GET /metrics → Returns all metrics in Prometheus text format

  Bucket meaning:
    How many requests completed in under 0.1s? Under 0.3s? Under 5s?
    This lets you calculate p50, p95, p99 percentile latencies.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  TrackSphere Backend (Express)
  ┌──────────────────────────────────┐
  │  Every Request:                  │
  │    Middleware: startTimer()      │
  │    → records duration + labels   │
  │                                  │
  │  GET /metrics:                   │
  │    http_request_duration_seconds │
  │    nodejs_heap_size_bytes        │
  │    process_cpu_seconds_total     │
  └──────────────┬───────────────────┘
                 │ scrape every 15s
                 ▼
  ┌──────────────────────────────────┐
  │  Prometheus Server               │
  │  Time-Series Database (TSDB)     │
  │  PromQL Query Engine             │
  └──────────────────────────────────┘
                 │ query
                 ▼
          Grafana Dashboards

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: tracksphere/backend/src/app.js (lines 13-44)
  Library:       prom-client (npm)
  Metrics:       System defaults + http_request_duration_seconds
  Labels:        method, route, status_code
  Buckets:       [0.1, 0.3, 0.5, 1, 3, 5] seconds
  Endpoint:      GET /metrics (Prometheus text format)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"I instrumented the Node.js backend with prom-client. I used
collectDefaultMetrics for system-level metrics and created a
custom histogram called http_request_duration_seconds with labels
for method, route, and status_code with buckets from 0.1s to 5s.
A middleware records the duration of every HTTP request, and the
/metrics endpoint exposes everything in Prometheus text format
for scraping. This gives us full visibility into API latency
and system health."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Using high-cardinality labels (user IDs, request IDs)
✅ This explodes the time-series count and crashes Prometheus.
   Only use low-cardinality labels (method, route, status_code).

❌ Forgetting collectDefaultMetrics()
✅ You miss free Node.js system metrics (CPU, memory, GC)
   that are essential for infrastructure monitoring.

❌ Not setting appropriate histogram buckets
✅ Default buckets may not match your API's latency profile.
   [0.1, 0.3, 0.5, 1, 3, 5] works well for web APIs.
