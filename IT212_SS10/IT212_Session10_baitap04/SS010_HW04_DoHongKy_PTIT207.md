### **Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng - NFR (Dạng Tối ưu)**

## **Prompt (dán vào Antigravity)**

Role:

- You are a Senior System Architect and Reliability Engineer tasked with producing precise Non-Functional Requirements (NFRs) for `Guai-api` to support high-traffic events.

Goal:

- Analyze the indexed `Guai-api` codebase and infrastructure hints, then produce a concise NFR specification with clear numerical targets, rationale, and verification steps for the three areas below: (1) Response Time for product lookup endpoints; (2) MySQL performance (indexing strategy); (3) JWT issuance/authentication latency and security.

Context:

- System: `Guai-api` serving Shop AI; product lookup endpoints include `/api/v1/products` (list, filter, search) and `/api/v1/products/{id}` (detail). Database: MySQL. Auth: JWT access + refresh.
- Expected peak event load: 50,000 concurrent users, burst QPS up to 5,000 for product lookups (specify if missing).

Constraints:

- Provide conservative, measurable targets (latency percentiles, throughput, connection pool sizing, index recommendations).
- Do not propose proprietary tooling; recommend architectural patterns (caching, read replicas, connection pools, index types) that are realistic for MySQL.
- Include security constraints for JWT: max acceptable token verification latency, rotation/expiry policy, and measures to prevent replay or token abuse.

Required output format (Markdown):

1. Short prompt echo (one-line) confirming observed endpoints and assumed peak load.
2. A Markdown table titled `NFR Summary` with columns: `NFR`, `Metric`, `Target`, `Rationale`, `Verification Method`.
3. For MySQL indexing, include a compact `Index Recommendations` subtable with: `Table`, `Columns to index`, `Index type (BTREE/COMPOSITE)`, `Reason`.
4. For JWT, include a `JWT Constraints` short list with: access token TTL, refresh token policy, verification latency target, and mitigation controls (revocation, rotation, device binding).
5. Provide one-line deployment recommendations (cache layer, read replicas, connection pool sizes) to meet targets.

Finish: produce only the requested Markdown content (prompt echo + `NFR Summary` table + `Index Recommendations` subtable + `JWT Constraints` list + deployment notes). No extra commentary.

---

## **NFR Summary (AI-generated example output)**

NFR Summary

| NFR                                     |                                          Metric |                                                                       Target | Rationale                                                                                | Verification Method                                                      |
| --------------------------------------- | ----------------------------------------------: | ---------------------------------------------------------------------------: | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Product lookup response time (p95)      |         Latency p95 (GET /api/v1/products/{id}) |                                                                    <= 120 ms | Detail endpoints must feel instant for shoppers during events; p95 reflects tail latency | Load test with 5k QPS, measure p50/p95/p99 using k6 or JMeter            |
| Product search/list response time (p95) | Latency p95 (GET /api/v1/products with filters) |                            <= 250 ms (with cache), <= 500 ms (cold/no cache) | Complex queries and filters; cache reduces load for hotspots                             | Load test with realistic search patterns; compare cache vs no-cache runs |
| Backend-to-DB query latency             |                 Single query execution time p95 |                                                                     <= 50 ms | Prevent DB query slowdown from inflating API latency; indexing and query tuning required | Explain slow query log and synthetic query benchmarks against replica    |
| MySQL throughput                        |                       Sustained QPS per replica |                                                           >= 1500 QPS (read) | With read replicas and caching, each replica should handle significant read traffic      | Benchmark real queries with sysbench or custom scripts                   |
| Connection pool sizing                  |                Max connections per app instance |                                                 Set max_pool = 50; idle = 10 | Prevent connection storms; sized for instance count and replica count                    | Monitor DB connections under load and tune with APM metrics              |
| JWT verification latency                |                         Token verification time |                       <= 2 ms per request (in-memory signature verification) | Per-request cryptographic ops must be minimal to avoid CPU bottleneck                    | Micro-benchmark JWT verify on production-like hardware                   |
| JWT expiration & rotation               |                  Access token TTL / Refresh TTL | Access TTL = 5-15 min; Refresh TTL = 7-30 days; rotate refresh tokens on use | Short access TTL reduces exposure; rotate mitigates stolen refresh tokens                | Security review and token rotation test scenarios                        |
| Availability during event               |                                99.95% (monthly) |                                                                   SLA 99.95% | High-traffic events require high availability                                            | Synthetic availability checks and real traffic monitoring                |

### Index Recommendations

| Table      | Columns to index                | Index type             | Reason                                                                            |
| ---------- | ------------------------------- | ---------------------- | --------------------------------------------------------------------------------- |
| products   | (id)                            | BTREE (primary)        | Primary lookup by id                                                              |
| products   | (category_id, popularity_score) | COMPOSITE BTREE        | Accelerate category listing sorted by popularity                                  |
| products   | (name)                          | FULLTEXT (or ngram)    | Support text search; consider external search (Elasticsearch) for complex queries |
| products   | (price)                         | BTREE                  | Range queries on price filters                                                    |
| cart_items | (user_id, product_id)           | COMPOSITE BTREE UNIQUE | Upsert and lookup by user/product; prevent duplicates                             |
| orders     | (created_at)                    | BTREE                  | Time-series queries for reporting                                                 |

### JWT Constraints

- Access token TTL: 10 minutes (configurable 5-15m)
- Refresh token TTL: 14 days with rotation on use
- Verification latency target: <= 2 ms (in-memory public key or JWK cache)
- Mitigations: rotate refresh tokens, revoke on logout, bind refresh token to device/session, monitor refresh abuse (rate-limit)

### Deployment Notes (one-line each)

- Add CDN + application-level caching (Redis) for product list/detail hotspots.
- Use MySQL read-replicas for scaling reads; promote replicas for failover.
- Set DB connection pool per app instance ~50; scale app instances behind LB to meet QPS.
- Offload complex search to dedicated search service (optional) for <250ms target on complex queries.
- Use JWK cache and in-memory verification; consider hardware acceleration for crypto if needed.

