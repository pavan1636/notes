# CONCEPT 044 — What is Grafana?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Grafana is an open-source dashboarding and alerting tool. It connects
to data sources like Prometheus, queries them using PromQL, and
visualises the results as real-time graphs, gauges, and tables.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a car dashboard:
  Prometheus = The sensors under the hood measuring RPM,
    temperature, fuel level, and speed
  Grafana = The dashboard display in front of the driver
    that shows all those sensor readings as dials and gauges
  Alert = A warning light that turns on when temperature
    exceeds the safe zone — the driver takes action

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Grafana does NOT collect metrics — Prometheus does. Grafana only visualises.
  2. Dashboards use PromQL queries to fetch and display data
  3. Alerts notify you (Slack, email) when thresholds are breached

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Add Prometheus as a data source in Grafana
     URL: http://prometheus-server:9090

  2. Create dashboard panels with PromQL queries:

     Request Rate (requests/second):
       rate(http_request_duration_seconds_count[5m])

     P95 Latency (95th percentile response time):
       histogram_quantile(0.95,
         rate(http_request_duration_seconds_bucket[5m]))

     CPU Usage:
       rate(process_cpu_seconds_total[5m]) * 100

     Memory Usage:
       process_resident_memory_bytes / 1024 / 1024

     Error Rate (5xx responses):
       rate(http_request_duration_seconds_count{status_code=~"5.."}[5m])

  3. Set up alerts:
     IF p95 latency > 2 seconds FOR 5 minutes
       → Send Slack notification
     IF error rate > 5%
       → Page the on-call engineer

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ┌──────────────────────────────────────┐
  │  GRAFANA DASHBOARD                   │
  │                                      │
  │  ┌──────────┐  ┌──────────────────┐  │
  │  │ Request  │  │ P95 Latency      │  │
  │  │ Rate     │  │ Graph            │  │
  │  │ 120 r/s  │  │ ~~~^~~~__        │  │
  │  └──────────┘  └──────────────────┘  │
  │                                      │
  │  ┌──────────┐  ┌──────────────────┐  │
  │  │ CPU      │  │ Memory           │  │
  │  │ 45%      │  │ 180 MB           │  │
  │  └──────────┘  └──────────────────┘  │
  │                                      │
  │  ┌──────────────────────────────────┐ │
  │  │ Error Rate: 0.2% ✅             │ │
  │  │ Alert: IF > 5% → Slack notify   │ │
  │  └──────────────────────────────────┘ │
  └──────────────────────────────────────┘
         ▲
         │ PromQL queries
  ┌──────────────────┐
  │  Prometheus      │
  │  TSDB            │
  └──────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Data source:   Prometheus (scrapes backend /metrics)
  Key metrics:   http_request_duration_seconds, CPU, memory
  Dashboard:     Request rate, latency percentiles, error rate
  Alerts:        High latency (>2s), high error rate (>5%)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"Grafana connects to Prometheus and visualises metrics using PromQL.
We built dashboards showing request rate, p95 latency using
histogram_quantile, CPU/memory usage, and error rate. We set up
alerts that notify Slack when p95 latency exceeds 2 seconds or
error rate exceeds 5%. This gives us real-time visibility into
application health and lets us detect incidents before users report them."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Building dashboards but not setting up alerts
✅ Dashboards are useless at 3am when nobody is watching.
   Alerts ensure someone gets notified automatically.

❌ Using rate() without a time window (e.g. rate(metric))
✅ PromQL requires a range vector: rate(metric[5m]).
   Without [5m], the query returns an error.

❌ Creating too many dashboard panels (information overload)
✅ Focus on the 4 golden signals: latency, traffic, errors,
   and saturation. Keep dashboards clear and actionable.
