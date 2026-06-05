# 2026-06-04 Flashsales Latency Investigation and Fixes

Today was spent tracking down flashsales latency and 503s, then turning the findings into concrete fixes.

## What I saw

- `order-service` had a mix of fast 503s and slow 503s.
- The slow traces usually spent time in `product-service reserve`.
- Product reservation logs showed `psycopg_pool.PoolTimeout: couldn't get a connection after 5.00 sec`.
- The downstream pool timeout was longer than the upstream `order-service` dependency timeout, so the caller could time out before the callee finished.
- The latency-sensitive HTTP path and the background terminalization worker were sharing the same `order-service` workload, which increased contention.

## What I changed

- Split the order worker into its own deployment so background terminalization no longer competes with the request-serving pod.
- Increased DB pool sizes for the services that were getting squeezed.
- Added per-endpoint timeouts in `order-service` instead of using one timeout for every downstream call.
- Kept `product-service` pool starvation as a real error path so the service still surfaces 503s instead of hiding the problem.

## Why this mattered

- The worker split reduced contention between foreground requests and background reservation terminalization.
- The larger pools reduced the chance of connection starvation under bursty traffic.
- Endpoint-specific timeouts made it possible to tune the user lookup path, reserve path, release path, and terminalization path independently.
- The error handling changes ensured that when the pool is actually exhausted, we see a clear failure signal rather than a silent slowdown.

## Root cause

The main issue was not a single slow SQL query.

The real problem was a combination of:

- connection pool starvation in `product-service`
- a short upstream timeout in `order-service`
- background worker contention inside the same service boundary

That combination made the trace look like a long service chain, when the dominant delay was really waiting for connections and then hitting upstream timeout limits.

## Follow-up ideas

- Watch p95/p99 latency after the pool and timeout changes land.
- Keep the worker isolated if more background load is added later.
- If burst traffic grows again, revisit pool sizing and downstream timeout budgets together instead of tuning them independently.

## Follow-up update

- Switched the Helm defaults for `inventoryLockMode` to `optimistic` after confirming the current pessimistic reserve path still exposes lock-wait tail latency in trace logs.
- Added a repo-level rule in `AGENT.md` that flashsale changes should be mirrored in `docs/wiki`, and that ADRs should be mirrored into `docs/wiki/adrs`.
- Added a wiki harness page plus ADR mirrors so the wiki can act as the operational narrative for both changes and architecture decisions.
