# Chapter 19: Sharding and Distributed Data

Sharding distributes a collection's data across multiple shards. It can support datasets or workloads that exceed a single replica set's capacity, but it adds design and operational complexity. Most small applications should begin with a well-designed data model and suitable indexes, then consider sharding only when measured requirements justify it.

## Learning goals

- Explain shard key, shard, and router at a high level.
- Understand why shard-key choice matters.
- Recognize scatter-gather queries and hot partitions.
- Plan a sharding decision using measured workload data.

## Main components

A sharded deployment contains shards that hold portions of the data, metadata/configuration components, and routers that direct operations to the right shard. Atlas manages infrastructure for supported deployments, but the application query patterns and shard key influence how efficiently requests can be routed.

A shard key determines how documents are distributed. A strong key distributes data and request load while supporting common queries. A poor key can concentrate writes on one shard, create uneven distribution, or force queries to contact many shards. Changing a shard key later may require significant migration work, so test the design carefully.

## Query routing concepts

A query that includes the shard key can often be routed to a smaller set of shards. A query without enough shard-key information may need to contact multiple shards, sometimes called scatter-gather. Scatter-gather is not always wrong, but can increase work and latency as the cluster grows.

A monotonically increasing key can direct new writes toward a narrow range in some designs, creating a hotspot. A random high-cardinality key may distribute writes but can make range queries harder. Hashed and ranged sharding have different tradeoffs; review current MongoDB documentation and test with representative data.

## Decide whether sharding is needed

Collect evidence first:

- Dataset and growth projections.
- Storage and working-set needs.
- Write/read throughput and latency.
- Resource utilization and index footprint.
- Query patterns and shard-key availability.
- Operational ability to monitor and recover a distributed deployment.

Do not shard just because the dataset is “large” in the abstract. A single deployment with better indexing, projections, pagination, and sizing may meet requirements with less complexity.

## Exercises

1. What is the purpose of a shard key?
2. Why might a query without shard-key fields contact multiple shards?
3. Name one risk of choosing a key that increases monotonically with new writes.
4. Why should sharding follow measurement rather than intuition?
5. List three pieces of evidence you would gather before proposing a sharded deployment.

### Exercise answers

1. It determines how documents are partitioned and helps route operations across shards.
2. The router may not know which shard owns the matching documents, so it may need to ask multiple shards.
3. New writes can concentrate on a narrow range or shard, creating a hotspot instead of distributing load.
4. Sharding adds complexity and cost; a simpler deployment or query/index improvement may solve the actual bottleneck.
5. Workload rates, data growth, resource saturation, query patterns, latency targets, and candidate shard-key distribution are useful evidence.

## Challenge: review a candidate shard key

An event collection has fields `tenantId`, `eventTime`, and `eventType`. The app often queries one tenant over a time range, while writes arrive in time order. Compare a time-only key with a tenant-aware key. Identify potential hotspots and queries to test. Do not claim one key is universally correct.

### Challenge solution outline

A time-only key may align with time-range queries but concentrate ordered new writes. A tenant-aware compound or hashed design may distribute workload differently and support tenant isolation, but can affect cross-tenant/time queries and distribution. Test cardinality, tenant skew, write distribution, common query targeting, and balancing behavior with representative data. Review current sharding strategies and obtain experienced review before applying a production shard key.

## Chapter checklist

- [ ] I can explain the shard key's role.
- [ ] I understand routed versus scatter-gather queries.
- [ ] I know shard-key distribution can create hotspots.
- [ ] I gather workload evidence before recommending sharding.

## Further reading

- [Sharding in MongoDB](https://www.mongodb.com/docs/manual/sharding/)
- [Shard key selection](https://www.mongodb.com/docs/manual/core/sharding-choose-a-shard-key/)
- [Atlas sharded clusters](https://www.mongodb.com/docs/atlas/sharded-cluster/)
