# Chapter 36: Production Readiness and Operations Checklist

A database can be connected and still not be ready for production. Production readiness combines data modeling, security, availability, recovery, observability, performance, cost, and team ownership. This chapter provides a review framework, not a certification or guarantee.

## Learning goals

- Build a practical Atlas readiness checklist.
- Verify security, backups, monitoring, and performance assumptions.
- Define operators, incident paths, and change procedures.
- Separate verified facts from assumptions.

## Readiness checklist

### Architecture and data

- Document the application data model and expected growth.
- Identify critical read/write patterns and validate indexes with representative queries.
- Define schema validation and safe migration procedures.
- Review retention, deletion, and data residency requirements with the appropriate owners.

### Access and security

- Assign least-privilege Atlas and database roles.
- Separate credentials by service and environment.
- Store secrets in approved secret management and define rotation.
- Restrict network sources and consider private connectivity based on architecture.
- Keep TLS verification enabled and review encryption/audit options.
- Test access removal and credential rotation procedures.

### Reliability and recovery

- Confirm the deployment topology and region strategy meet actual requirements.
- Define RPO and RTO with service owners.
- Configure backups and test restore into a safe target.
- Document failover and application retry behavior.
- Plan capacity and scaling boundaries.

### Monitoring and operations

- Monitor app error rate, latency, database operations, connections, and resource health.
- Set actionable alerts with current owners and escalation steps.
- Write a runbook for the most likely incidents.
- Record deployment changes and ensure rollback/forward-fix procedures exist.

### Cost and governance

- Review current pricing and expected growth.
- Assign resource ownership and environment tags where available.
- Set cost notifications and review invoices.
- Remove temporary resources and credentials.

## Example operational runbook entry

~~~text
Symptom: API requests time out when querying Atlas
First checks: recent app deploy, Atlas deployment status, network/IP rules, DNS, client connection pool, current errors
Do not: paste the full URI into a ticket or open unrestricted IP access
Escalate to: service owner and database/network on-call
Evidence: timestamps, request IDs, sanitized error class, relevant metrics
Recovery: follow the tested network or application rollback procedure
~~~

A runbook should be specific to your real architecture. Do not rely on a generic checklist instead of rehearsing a recovery procedure.

## Readiness review example

For a small order API, a review could verify: the service user only accesses the orders database; a staging copy uses separate credentials; the common customer/order query has a tested index; a backup restore drill succeeded; alerts notify an owned team channel; and application errors do not print the connection URI. Each item should include evidence, owner, and date.

## Exercises

1. List three operational questions a production owner must answer before launch.
2. Why should a restore drill record elapsed time?
3. What is one safe item to include in a support ticket and one unsafe item?
4. Why should a checklist item have evidence and an owner?
5. Choose one query and explain how you would verify its index and performance.

### Exercise answers

1. Examples: Who responds to an outage? How much data loss/downtime is acceptable? How is access revoked? How are backups restored? What is the scaling/cost ceiling?
2. It measures whether the recovery time objective is realistic and reveals slow steps.
3. Safe: timestamp and sanitized error category. Unsafe: full connection URI, password, or sensitive document payload.
4. Evidence makes the claim reviewable; an owner ensures unresolved work is addressed instead of forgotten.
5. Use representative data, run explain statistics, inspect examined/returned counts and latency, then validate under realistic load.

## Challenge: production readiness tabletop

Run a tabletop exercise for a connection outage and a mistaken bulk update. For each incident, describe detection, immediate containment, communication, recovery, data verification, and follow-up actions. Include owners and decision points.

### Challenge solution outline

For a connection outage, use alerts and sanitized logs to determine scope, inspect network and deployment events, avoid widening access blindly, and apply a tested rollback or route fix. For a mistaken update, stop further writes, preserve evidence, determine affected records, use backup/point-in-time recovery or a compensating update according to the approved plan, and verify results. Communicate status, record timeline and impact, rotate credentials if exposed, and add a prevention test or control.

## Chapter checklist

- [ ] I have documented least-privilege access and credential handling.
- [ ] I tested backups and recovery against an agreed RPO/RTO.
- [ ] I have actionable monitoring and owned runbooks.
- [ ] I reviewed query, availability, security, and cost assumptions.
- [ ] Readiness claims include evidence and responsible owners.

## Further reading

- [Atlas production notes](https://www.mongodb.com/docs/atlas/production-notes/)
- [MongoDB production checklist](https://www.mongodb.com/docs/manual/administration/production-checklist-operations/)
- [Atlas security](https://www.mongodb.com/docs/atlas/security/)
