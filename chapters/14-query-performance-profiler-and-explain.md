# Chapter 14: Query Performance, Profiler, and Explain Plans

A slow query can come from an inefficient plan, missing index, large result set, network latency, high resource pressure, or an application issue. Query profiling and explain plans provide evidence about database operations. Use them carefully and with representative data.

## Learning goals

- Tell query latency apart from application response time.
- Use explain output to inspect a query plan.
- Recognize examined-versus-returned document counts.
- Use Atlas monitoring/profiling views without exposing sensitive data.

## Start with a reproducible query

Write down the exact filter, sort, projection, expected result size, and approximate data volume. Measure the full application path and, when possible, the database operation separately. A page may feel slow because it downloads too much data, even when the database query itself is acceptable.

Example query:

~~~javascript
db.orders.find(
  { customerId: "customer-42", status: "open" },
  { customerId: 1, status: 1, createdAt: 1, total: 1, _id: 0 }
).sort({ createdAt: -1 }).limit(20)
~~~

A reasonable candidate index might involve `customerId`, `status`, and `createdAt`, but the best index depends on workload and data distribution. Do not add it just because the field names appear in the query.

## Use explain

~~~javascript
db.orders.find({ customerId: "customer-42", status: "open" })
  .sort({ createdAt: -1 })
  .limit(20)
  .explain("executionStats")
~~~

Inspect the winning plan, `nReturned`, `totalDocsExamined`, and `totalKeysExamined`. If many documents are examined to return very few, investigate whether a more suitable index or filter is needed. A collection scan can be appropriate for a small collection. Explain output fields and plan stages vary by server version and query shape.

## Atlas query insights and profiler

Atlas may provide query monitoring or profiler features depending on deployment type and current product offering. Use these views to find frequent or slow query patterns, then inspect the query shape and application call site. Profiler data can include query details or values that deserve careful handling; apply access controls and avoid exposing customer or personal data in screenshots or shared reports.

Profiling has overhead and data-retention considerations. Select a suitable scope and duration, follow current Atlas guidance, and turn off temporary profiling when the investigation ends.

## Common performance causes

- Returning far more documents or fields than the UI needs.
- Missing or poorly ordered compound indexes.
- Unbounded pagination that uses increasingly large offsets.
- Repeating the same query many times in an application loop.
- Network latency or a distant region.
- Resource saturation or noisy workload.
- A client rendering bottleneck mistaken for database slowness.

Use projection, limits, pagination, batching, and caching only when they fit the product's correctness requirements. Caching can serve stale data; pagination can miss or duplicate items if sort keys are not stable.

## Exercises

1. Run an explain plan for a filtered query and note returned, examined documents, and index used.
2. Why is “an index scan is present” not enough to prove a query is efficient?
3. List two reasons an app page can be slow even when a database query is fast.
4. Explain why profiling data should be access-controlled.
5. Propose one improvement for a query that returns 10,000 documents when a page shows only 20.

### Exercise answers

1. The exact values depend on your sample. Record the winning plan and the execution statistics reported by your server.
2. The index may examine many keys, fetch many documents, or require a blocking sort; compare examined counts, latency, and workload impact.
3. Network latency, app-server work, serialization, slow downstream APIs, or browser rendering can dominate.
4. Query details can expose identifiers, filters, or sensitive business information; limit access and share only sanitized output.
5. Return only needed fields and limit/paginate results; create or adjust an index only after validating with representative query plans.

## Challenge: diagnose a slow customer history page

The page displays the latest 20 open orders for one customer. Reproduce the query, collect explain statistics, inspect monitoring for frequency and latency, and propose a candidate index. State how you would test whether it helps and how you would detect write-cost tradeoffs.

### Challenge solution outline

Use a filter on customer and status, sort by a stable creation timestamp, project required fields, and limit results. A candidate compound index begins with equality fields and then the sort field, but validate order against selectivity, other query patterns, and actual plan. Compare before/after explain stats and representative latency. Monitor write latency and index storage; keep the index only if the overall workload benefits.

## Chapter checklist

- [ ] I inspect explain statistics rather than guessing.
- [ ] I compare examined records with returned records.
- [ ] I consider application, network, and database causes separately.
- [ ] I protect profiler output and disable temporary profiling afterward.

## Further reading

- [Explain command](https://www.mongodb.com/docs/manual/reference/command/explain/)
- [Atlas query profiling](https://www.mongodb.com/docs/atlas/tutorial/profile-database/)
- [Optimize query performance](https://www.mongodb.com/docs/manual/core/query-optimization/)
