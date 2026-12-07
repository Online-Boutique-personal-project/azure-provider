# Lab 16 — Operating a Database, Cache, and Message Broker (Standalone Lab)

**Time:** 4–6 hours across multiple sessions. **Prerequisites:** Lab 05 and backup knowledge from Lab 12; a separate namespace and data. **Cost:** Pods, PVCs, and disks. Run one component at a time during study; do not enable expensive managed services by default.

## Scenario

A synthetic order-processing system uses a database for records, Redis as a cache, and a message broker for asynchronous processing. This is a separate sample workload; it does not imply that Online Boutique already has this pipeline.

## Requirements

1. Draw producer → broker → consumer → database and the cache-read path. Describe ownership, delivery semantics, and failure cases. Choose images with clear provenance/version; use separate RBAC/network scope and internal Services; use demo-only secrets.
2. Deploy a database, Redis, and broker in `data-lab` with requests/limits, probes, and suitable persistent storage. Clearly identify ephemeral versus persistent data and reclaim policy. Record the limits of a single-replica setup.
3. Use a simple producer/consumer or client to send synthetic events with IDs. Prove records are written and observe queue state. Make the consumer idempotent by event ID; simulate a duplicate event and consumer restart, then prove no duplicate record under the designed conditions. Do not claim system-wide exactly-once delivery from a demo.
4. Set a cache TTL. Change source data, reproduce stale cache data, and handle invalidation; record tradeoffs. Disconnect one dependency in the lab namespace, inspect retry/backoff and queue impact, restore it, and verify the data.
5. Back up/restore the database according to Lab 12. Inspect queue-depth metrics, failure handling, and the runbook. Explain the difference between message retention, database backup, and event replay.

## Verification and cleanup

Inspect Services/NetworkPolicy, PVCs, versions, synthetic data before/after failures, queue depth, and timestamped logs. Inspect source/app logic and runtime evidence to verify idempotency; configuration alone is not enough. After checking backups, delete lab workloads and PVCs/disks; preserve evidence that contains no secrets.

## Hints by level

- **Start here:** Choose a specific stack such as PostgreSQL + Redis + RabbitMQ. Deploy components one at a time; do not run them all together if resources are limited. Use a separate namespace and ClusterIP Services. Select trusted images/charts, pin versions, and draw a table of ports, PVCs, and readiness checks.
- **Data:** Create table `processed_events(event_id PRIMARY KEY, ...)`, and insert inside a transaction. Have a producer send the same synthetic ID twice. Learn about consumer acknowledgment and when to acknowledge after commit. This demonstrates idempotency for a database write; it does not guarantee exactly-once behavior for every side effect.
- **Cache:** Add a key with TTL. Update the database without clearing the cache to observe stale data, then test invalidation. Record race conditions; TTL does not guarantee immediate consistency.
- **Broker:** Use a UI/client through localhost `kubectl port-forward`. Restrict users/vhosts and permissions. Stop the lab consumer, observe the queue, restart it, and compare processed IDs. Do not expose the broker publicly; do not use default passwords outside a demo environment.
- **When something fails:** Check `kubectl describe`, events, readiness, NetworkPolicy, and redacted logs. If a Pod is Pending, check PVCs and node capacity before adding nodes. Compare with the Lab 12 restore result.
