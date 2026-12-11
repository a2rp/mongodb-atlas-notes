# Chapter 37: Troubleshooting Connection and Query Errors

Troubleshooting becomes easier when you identify the layer where a failure occurs. A timeout, authentication error, permission error, and slow query have different likely causes. Capture safe evidence, reproduce the issue, and change one variable at a time.

## Learning goals

- Classify common Atlas connection errors.
- Use a systematic connection checklist.
- Troubleshoot query correctness and performance.
- Share diagnostics without exposing credentials or private data.

## Connection troubleshooting table

| Symptom | Likely areas to inspect | Safe first check |
| --- | --- | --- |
| DNS/host lookup failure | URI hostname, local DNS, network resolver | Re-copy hostname from Atlas; test DNS resolution |
| Connection timeout | deployment state, IP access, routing, firewall | Confirm current source rule and network path |
| Authentication rejected | database user, password, mechanism, auth source | Verify database user exists; rotate if exposed |
| Permission denied | role, database, collection, operation | Check scoped database privileges |
| TLS/certificate error | clock, hostname, trust store, runtime/driver | Verify current driver, system time, certificate chain |
| Slow query | filter, index, data volume, latency, load | Inspect explain plan and Atlas metrics |

Exact driver messages vary. Some clients use “server selection” errors that include several underlying causes. Read the nested error details and correlate timestamps without logging secrets.

## Safe connection checklist

1. Confirm the intended Atlas organization, project, and deployment are ready.
2. Confirm the hostname comes from the current connection flow.
3. Confirm the client's source address is allowed and routed.
4. Confirm the app reads the expected configuration value, without printing it.
5. Confirm a database user has the needed role.
6. Confirm driver/runtime compatibility and TLS validation.
7. Test with a supported client from the same network environment.

If Compass connects from a laptop but the hosted app fails, the environments may have different source addresses, DNS, firewall rules, or secret configuration.

## Query troubleshooting checklist

- Verify the filter and field names match the stored document shape.
- Check BSON types; a string year does not equal a numeric year.
- Use a bounded query and projection.
- Inspect an explain plan and actual data volume.
- Confirm any required ordinary or Search/Vector Search index is ready.
- Compare database time with app serialization, network, and rendering time.

## Avoid unsafe fixes

Do not disable TLS validation, grant full database access, expose all IP addresses permanently, or print the full URI just to make an error disappear. Each may hide a real issue while creating security risk. Fix the cause at the correct layer.

## Exercises

1. Classify each: network timeout, authentication failure, insert permission denied, query takes 8 seconds.
2. Compass succeeds on your laptop, but an app server cannot connect. Name four differences to compare.
3. A query returns no results even though the document exists. Name three checks.
4. What safe information can you include in a bug report?
5. Why should you avoid printing a connection URI while debugging?

### Exercise answers

1. Timeout: network/reachability; authentication failure: credentials/auth settings; permission denied: authorization role; slow query: query plan/load/network/app path.
2. Compare source IP, firewall/routes, DNS, runtime secret, URI, driver version, TLS store, and outbound rules.
3. Check database/collection, exact field names, BSON types, filter values/case, and read preference/visibility behavior.
4. Timestamp, environment name, request/correlation ID, sanitized error class, safe project/deployment identifier, and relevant non-sensitive metrics.
5. The URI may contain a username and password that grant database access; logs and tickets can be widely visible and retained.

## Challenge: debug a failing application host

A Node service on a cloud host reports a server-selection timeout, but the same credentials work in Compass at home. Create a diagnostic sequence that tests network source, DNS, configuration, and server availability without exposing the URI.

### Challenge solution outline

Check deployment readiness and recent events; identify the host's egress address and compare it with the project's IP rules; verify DNS resolution from that host; confirm the service receives the expected secret and host without printing it; test outbound routing/firewall; check TLS/runtime/driver versions; and attempt a supported client connection from the same environment. Add only the specific network source if approved. If the root cause is authentication or role access, solve that separately rather than broadening network access.

## Chapter checklist

- [ ] I classify the failure before changing settings.
- [ ] I compare environments when one client works and another fails.
- [ ] I inspect query types, filters, indexes, and execution stats.
- [ ] I keep credentials and sensitive records out of diagnostics.

## Further reading

- [Atlas connection troubleshooting](https://www.mongodb.com/docs/atlas/troubleshoot-connection/)
- [MongoDB driver troubleshooting](https://www.mongodb.com/docs/drivers/)
- [Query optimization](https://www.mongodb.com/docs/manual/core/query-optimization/)
