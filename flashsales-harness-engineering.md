# Flashsales Harness Engineering

This page is the wiki-facing operational guide for the flashsales workload.

## Source Of Truth

- Use `AGENT.md` for repo-level operating rules.
- Use the flashsale ADRs for architecture decisions.
- Use this page for a concise operational map of the current workload, validation paths, and known bottlenecks.

## Workload Map

- `user-service`: user persistence and lookup.
- `product-service`: product catalog, stock management, and reservation lifecycle.
- `order-service`: order creation, user validation, reservation orchestration, and order persistence.
- `order-worker`: background reservation terminalization.

## Current Rules Of Thumb

- Keep the synchronous `POST /orders` path as short as possible.
- Treat `reserve`, `confirm`, `cancel`, and `expire` as separate reservation lifecycle steps.
- Prefer durable async terminalization over in-process fire-and-forget work.
- Split foreground API work from background worker work when they fight over CPU, DB pool, or downstream capacity.
- Use service-specific DB pool sizing and timeout budgets instead of one shared default.

## Verification

Preferred checks for flashsales changes:

```bash
bash ./application/flashsale/scripts/e2e-smoke.sh
make concurrency-smoke
make concurrency-hotspot-10tps
make concurrency-baseline
make concurrency-hotspot
python3 ./application/flashsale/perf/python/consistency_harness.py
```

## What To Watch In Grafana

- `POST /orders` p95 / p99.
- `process terminalization batch` duration and backlog.
- `product-service reserve` tail latency.
- DB pool wait / exhaustion.
- lock wait and transaction slow warnings.

## Related Pages

- [Flashsales home](Home)
- [Flashsales change log: 2026-06-04 latency investigation and fixes](2026-06-04-flashsales-latency-investigation-and-fixes)
- [ADR 0001](adrs/0001-hotspot-order-path-and-locking)
- [ADR 0002](adrs/0002-async-reservation-terminalization)
- [ADR 0002-1](adrs/0002-1-order-confirmation-off-synchronous-path)
- [ADR 0003](adrs/0003-isolate-order-worker-and-introduce-per-service-db-pools)
