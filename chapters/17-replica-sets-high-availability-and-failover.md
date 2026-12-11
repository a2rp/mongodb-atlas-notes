# Chapter 17: Replica Sets, Availability, and Failover

A replica set is a group of MongoDB processes that maintain the same data set and coordinate a primary member with secondary members. Atlas manages much of the infrastructure for supported deployments, but application developers should understand what happens during maintenance or an election.

## Learning goals

- Describe primary and secondary members.
- Explain election and failover at a high level.
- Understand that writes and reads have consistency/durability settings.
- Build retry-aware application behavior without hiding errors.

## Replica set basics

In a typical replica set, the primary accepts writes and secondaries replicate the data. If the primary becomes unavailable, eligible members can hold an election and another member may become primary. During a transition, some operations can temporarily fail or pause. The driver and application should handle transient errors according to supported retry behavior and business needs.

Atlas deployment configuration determines topology, region placement, and operational behavior. Do not assume every learning deployment has the same number of members or availability guarantees. Review current Atlas details and the MongoDB manual for the deployment type you use.

## Acknowledgment and consistency

Write concern controls the acknowledgment condition for a write. Read concern controls consistency/isolation properties of reads. Read preference controls which replica-set members can serve reads. These are different controls; changing them has consequences for durability, latency, and potentially stale reads.

For example, an app might want a write to be acknowledged by a stronger set of members before telling a user it is safely stored, but that can affect latency and availability. Select settings based on required semantics and current documentation, not by copying a random URI option.

## Failover behavior in an application

Drivers implement server discovery and some retry behavior. An application still needs timeouts, clear user feedback, idempotency where operations may be retried, and monitoring. Do not retry every failure indefinitely. Distinguish transient topology changes from authentication, validation, and authorization errors that require configuration or code fixes.

An idempotent operation can be repeated without creating an unintended duplicate effect. For example, setting a known record's state to `complete` is often easier to retry safely than blindly inserting a new record on every retry. Unique keys and idempotency tokens can help, depending on application design.

## Exercises

1. Explain the role of a primary and secondary in a typical replica set.
2. What can an application experience during an election?
3. Why are write concern and read preference not the same setting?
4. Name two properties that make a retry safer.
5. Which failures should not be retried forever?

### Exercise answers

1. The primary normally accepts writes; secondaries replicate data and may be eligible to become primary based on the topology and election rules.
2. Temporary errors, brief unavailability, increased latency, or retried operations may occur while a new primary is selected.
3. Write concern controls how a write is acknowledged; read preference controls which members can serve reads.
4. An idempotent operation, unique key, transaction/idempotency token, bounded retry policy, and clear timeout behavior can help.
5. Authentication, authorization, malformed request, validation, and persistent configuration errors need correction, not endless retries.

## Challenge: resilient order submission

An app creates an order and the connection drops before the client receives a response. The client retries. Design a way to prevent duplicate orders and explain how monitoring distinguishes a temporary failover from an invalid credential.

### Challenge solution outline

Assign a client-generated or server-generated idempotency key with a unique constraint and store the order keyed by that value. On retry, return the existing order rather than creating another. Use driver-supported retry behavior and bounded timeouts. Monitor topology events, operation errors, and connection metrics; a failover is temporary and correlated with topology changes, while invalid credentials consistently fail authentication until configuration is fixed.

## Chapter checklist

- [ ] I can describe replica-set members and election behavior.
- [ ] I understand read preference differs from write concern.
- [ ] I design retries around idempotency and bounded timeouts.
- [ ] I distinguish transient connectivity from persistent access errors.

## Further reading

- [Replica set architecture](https://www.mongodb.com/docs/manual/replication/)
- [Write concern](https://www.mongodb.com/docs/manual/reference/write-concern/)
- [Read preference](https://www.mongodb.com/docs/manual/core/read-preference/)
- [Atlas production notes](https://www.mongodb.com/docs/atlas/production-notes/)
