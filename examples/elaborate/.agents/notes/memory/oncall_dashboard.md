---
name: Oncall Dashboard
section: reference
description: grafana.internal/d/api-latency is the page-on-red dashboard
created: 2026-01-15
updated: 2026-01-15
---

The oncall page-on-red dashboard is `grafana.internal/d/api-latency`.
If you're touching anything in the request path (controllers,
middleware, query builders), check this dashboard before merging — a
P99 spike on this board pages someone.
