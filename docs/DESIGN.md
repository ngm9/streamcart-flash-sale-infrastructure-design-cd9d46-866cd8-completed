# StreamCart flash sale infrastructure

**Proposed design · us-east-1 · capacity and recovery targets pending rehearsal**

[Editable Excalidraw diagram](streamcart.excalidraw) · [Original two-host system and incident history](CURRENT.md)

Keep the Node API and PostgreSQL transaction model. Remove synchronous mail, image serving and local session state from API hosts. This addresses three observed failures directly. SMTP blocked the event loop for over three seconds, image writes exhausted the disk and a shared security group exposed PostgreSQL. Managed compute, storage and automated promotion let six engineers operate one region without maintaining a cluster control plane.

## Request paths

```mermaid
flowchart LR
  C[Web and mobile] -->|Route 53 assets alias| F[CloudFront]
  F -->|Signed origin reads| S[Private versioned S3]
  C -->|Route 53 API alias / HTTPS| L[ALB + WAF]
  subgraph VPC[Two application AZs]
    L -->|3000| A[Private Fargate API A]
    L -->|3000| B[Private Fargate API B]
    A & B -->|TLS 5432| W[Aurora PostgreSQL writer]
    A & B -->|Catalog| R[Promotion tier 0 reader]
    W --- D[Shared storage across three AZs]
    R --- D
    P[Private campaign producer] -->|Opt-in pages| R
  end
  A & B -->|Gateway endpoint| K[DynamoDB sessions and carts]
  A & B -->|Validated uploads| S
  E[EventBridge Scheduler] --> P
  P --> Q[SQS Standard]
  Q --> M[Lambda workers]
  Q -->|Five receives| X[Dead-letter queue]
  M --> T[DynamoDB delivery ledger]
  M --> H[SES]
```

### Network and access

- Route 53 resolves separate API and asset aliases. Accept TLS 1.2+ with ACM certificates. WAF limits login bursts and abusive traffic. Cache immutable image keys at CloudFront with stale-on-error. Disable public S3 access and restrict origin reads to this distribution via OAC. Allow the upload role scoped writes only. Keep prior versions for recovery.
- In each AZ, put the ALB and outbound NAT gateway in public subnets, tasks without public IPs in private subnets and database instances in isolated subnets without internet routes. Route private egress via the local NAT. Use S3 and DynamoDB gateway endpoints with resource policies. Restrict other egress to required HTTPS destinations.
- Security groups allow internet → ALB 443, ALB → API 3000 and API → DB 5432 only. Separately allow producer → DB 5432 with a read-only database user. No SSH or public DB access. Require verified database TLS, encryption at rest with KMS, rotating Secrets Manager credentials and separate execution, API, producer and worker roles. Scheduler may run only the campaign task. Producer can enqueue, worker can consume, update its ledger and send from the verified identity.
- DynamoDB on demand survives task replacement. Use opaque session keys, strongly consistent auth reads, explicit expiry checks at 24 hours and TTL cleanup. Logout deletes the key. Keep carts under user IDs with conditional version updates. Fail closed on session errors. Never cache authenticated pages at the edge.

### Checkout and read consistency

Route stale-tolerant catalog queries to the reader. Show stock as indicative. Index active products by creation time and ID, use cursor pagination and cap deep offsets. Use the writer for order history requiring read-after-write consistency, payment state and checkout. Fall back to the writer on reader failure and shed expensive browsing before starving checkout.

Keep the ordered inventory locks in `src/db.ts`. Require a client-generated idempotency key stable across retries. Under a unique constraint on (user, key), claim the key inside the transaction, bind it to a canonical request hash, lock products in stable ID order, recheck quantity and price, decrement stock and insert order, payment and response atomically. Return success after commit. Reject conflicting payloads. On a lost commit response, query the writer and return the stored result or retry under the same constraint. A new random order ID alone cannot prevent duplicate purchases.

The supplied payment code records a fingerprint locally. If a real payment gateway is introduced, persist a pending payment and outbox event together, use the same provider idempotency key and reconcile ambiguous captures before retry. Never hold inventory locks across a network call. Retain orders online for at least 24 months. At current growth, plan for 320 + 24 × 18 = 752 GB of relational data before overhead.

## Capacity and latency

12,000 requests/minute divide into 180 reads and 20 writes per second within five minutes. Size for every request reaching the origin. These are starting assumptions to verify with representative payloads.

| Tier | Sizing and control | Page budget |
|---|---|---:|
| Client, DNS and TLS | Reuse connections, offload 2.4 TB/month of images to CDN | 150 ms |
| ALB and WAF | Two zones, rehearse at 300 requests/s and check quotas | 40 ms |
| Fargate API | 1 vCPU and 2 GB per task, assume 50 requests/s at acceptable latency | 160 ms |
| Session and cart | Test 600 operations/s including strong reads and conditional writes | 30 ms |
| Aurora PostgreSQL | Two db.r6g.large instances in different AZs, including a full-size hot reader | 250 ms |
| Client render | Measure on web and mobile | 100 ms |

The 730 ms allocation leaves 70 ms of headroom. Measure end-to-end page p95 directly. Adding percentile measurements would not establish the page percentile.

- Hold two tasks at 6–9 requests/s. Raise the minimum to ten 15 minutes before each sale and verify five healthy tasks per AZ. Five survivors × 50 = 250 requests/s. Target 1,800 requests/target/minute or 55% CPU, scale out on either signal with a 30-second cooldown, cap at 16. Restore the floor of two after the sale and drain only after ten quiet minutes with both signals low.
- With three distinct SKUs, budget eight SQL calls per checkout including BEGIN, lock, three updates, two inserts and COMMIT. That is 180 + 20 × 8 = 340 calls/s plus deduplication and status queries. Test 510 calls/s plus overhead at 1.5×. Cap API pools at eight per task, 128 total. Verify at least 160 usable connections and reserve 32 for producer, maintenance and recovery. Keep rollout surge within that limit. A single hot row at 20 orders/s needs mean lock hold well below 50 ms. Measure wait time separately from execution.
- Ramp from 9 to 200 requests/s in five minutes, hold 15 minutes and stress at 300. Include cold caches, hot SKUs, login hashing, retries and concurrent campaigns. Require p95 below 800 ms at 200, steady CPU below 70%, 5xx below 1%, no oversells and no duplicate charges. Repeat with one zone unavailable. Tune query plans or increase both DB instances if necessary. Reprice before rollout.

## Sale email and backpressure

EventBridge Scheduler launches one private Fargate job per campaign. Claim a unique sale ID, page opted-in users by stable key on the reader and persist a durable manifest and cursor in DynamoDB. Pause on database distress. Publish recipient IDs in batches of ten to encrypted SQS Standard, checkpoint only acknowledged entries and retry partial failures with jitter. Resume from the last confirmed cursor after a crash. Orders never depend on queue availability.

- Pause on throttling, in-flight saturation or more than 100,000 queued messages. Resume below 50,000 when healthy. Keep the manifest until every entry is terminal. Reconcile missing entries after outages. Use four-day queue retention, 90-second visibility, a 15-second Lambda timeout, partial batch responses and a 14-day DLQ after five receives. Alarm on any DLQ entry. Investigate, fix and rate-limit redrive of eligible unsent keys only.
- Use a shared token bucket capped at 300 sends/s and bounded worker concurrency. Confirm SES production access, daily allowance above 248,317 and sufficient per-second quota. At full rate a campaign takes about 828 seconds, excluding retries. Backlog throttling protects checkout at the cost of delayed promotions.
- Conditionally claim a 60-second lease on (sale, recipient). Recheck opt-outs, skip sent keys, mark sending before SES and tag events with the key. Record provider message ID and sent state before acknowledging SQS. On explicit transient failure release and retry with backoff. If a worker dies before sending starts, reclaim the expired lease. If acceptance is uncertain, hold for SES event reconciliation and operator review. A sent record makes a lost queue acknowledgement safe. External delivery cannot be guaranteed exactly once.
- Inject duplicate batches, provider throttling, a full queue and worker termination before and after acceptance. Reconcile manifest totals with sent, suppressed, pending and dead-letter records. Verify that checkout latency and order counts remain within targets.

## Operations and recovery

| Failure | Response and acceptance test |
|---|---|
| Task or zone loss | ALB checks /ready every five seconds, removes unhealthy targets after two failures and routes to surviving tasks. ECS replaces failed tasks. Keep process liveness independent of shared DB health to avoid fleet-wide restart loops. |
| Writer AZ lost | Target zero acknowledged order loss through Aurora durable storage. Budget 35 s for detection and tier-0 promotion, 10 s for reconnection and 10 s for replay. Drop stale pools, refresh writer DNS within 5 s, use 2 s connect timeouts, jitter retries up to 2 s and reject read-only connections. Return 503 with Retry-After while unavailable. |
| Failover verification | Force promotion and simulate loss of each zone separately at 200 requests/s. Probe a write every second. Measure from last good commit to sustained successful writes. Block release at 60 s or more, or on any missing acknowledged order, duplicate payment or stock discrepancy. The 55 s budget is a test target, not an AWS guarantee. |
| Corruption or operator error | Enable 35 days of encrypted continuous backups. Monthly and before launch, restore to an isolated cluster just before a seeded bad write. Check timestamps, counts, foreign keys, stock, order and payment totals. Replay a synthetic checkout twice with one key. Fence old writes, reconcile subsequent valid transactions with source and provider records and switch endpoints only after validation. Target ≤5 min recovery point lag and ≤2 h through verified checkout. Record results and retest failures. |

Send structured, redacted stdout logs and metrics to CloudWatch. Correlate request IDs with sampled X-Ray traces. Before each sale run a synthetic checkout, verify backups and healthy targets in both zones, exercise SNS paging and check service quotas. Page on page p95 above 750 ms for two minutes, 5xx above 1%, DB connections above 80%, oldest mail above ten minutes or any DLQ entry. Track event-loop lag, lock waits, replication lag, pool wait and queue depth. Pause fan-out on DB pressure, roll back a bad deployment or drain unhealthy targets as appropriate.

## Monthly planning estimate

Assume us-east-1, 730 hours, four two-hour elevated windows including warm-up, on-demand compute, no credits and mostly North American image delivery. Rounded unit prices are planning inputs. Validate against the actual region, traffic mix and service quotas before purchasing capacity.

| Item | Calculation or allowance | USD/month |
|---|---|---:|
| Aurora Standard | 2 × 730 × $0.29 + 320 GB × $0.10 + 150M I/Os × $0.20/M | 485 |
| Fargate API | (2 × 730 + 8 × 4 × 2) task-hours × $0.05 | 76 |
| ALB and NAT | Two NAT gateways ~$66, ALB ~$16, ~$28 for capacity units, addresses and processing | 110 |
| CloudFront and S3 | 2,400 GB × $0.085 + 180 GB × $0.023 + ~$17 requests | 225 |
| SES | 4 × 248,317 × $0.10 per thousand | 100 |
| Other | $30 logs/traces, $25 WAF/DNS, $20 workers/SQS/DynamoDB, $19 backups, secrets and keys | 94 |
| **Total** | **About $100 below the reported $1,190 baseline, subject to usage** | **1,090** |

Scaling down from ten tasks avoids roughly $289/month versus keeping ten running. The hot database pair stays provisioned to protect failover time. Each additional TB of image traffic costs about $85 at the assumed rate. Storage grows about $2.08/month at 18 GB relational and 12 GB image growth, excluding versions and backups. Track API egress, log ingestion and database I/O separately. A 10% variance can erase the projected savings. Excludes tax, support and temporary migration resources.

## Migration from the supplied implementation

1. Provision repeatable networking, IAM, monitoring and encrypted stores through infrastructure as code. Copy images with checksums and backfill PostgreSQL using a consistent snapshot plus change replication. Verify counts, sequences and constraints. Rehearse restore and failover first.
2. In a rollout branch, replace local Redis in `sessionStore.ts` with DynamoDB and migrate active sessions with remaining TTL. Move `imageStore.ts` to S3 and authorize admins before processing uploads. Point `routes.ts` at CDN keys. Add the missing cart and order-read handlers and the idempotency migration in `db.ts`. Replace insecure defaults in `config.ts` and validate the DB certificate chain.
3. In `index.ts`, remove inline cron, local files and startup DDL. Bind the container to its task interface, add readiness and drain on termination. Run schema migrations once. Retire the public cron route and synchronous `emailCron.ts` path before enabling Scheduler. Replace `nightlyBackup.ts` with managed recovery.
4. Canary reads, briefly fence legacy writes, drain replication lag, reconcile, then move all writes to one authoritative writer. Roll back application traffic only to a compatible build using that same writer. Never route writes back to a stale copy. Decommission the old hosts after an observed sale and a successful restore drill.
