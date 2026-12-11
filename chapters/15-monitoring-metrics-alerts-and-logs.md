# Chapter 15: Monitoring, Metrics, Alerts, and Logs

Monitoring helps you notice whether a deployment is healthy and how it changes under workload. Atlas provides monitoring features for supported deployments, while application logs and service metrics explain behavior outside the database. No single chart answers every operational question.

## Learning goals

- Distinguish metrics, logs, and alerts.
- Locate deployment monitoring in Atlas.
- Choose useful alert conditions and recipients.
- Use a repeatable incident investigation path.

## Metrics, logs, and alerts

- **Metrics** are numeric measurements over time, such as operation counts, resource usage, connection counts, or latency indicators.
- **Logs** are event records that provide context about application or service behavior.
- **Alerts** notify a person or system when a defined condition is met.

Exact metric names, resolution, retention, and availability depend on the deployment and current Atlas features. Check the current documentation rather than assuming every metric is visible for every tier.

A useful monitoring setup begins with questions: Is the deployment reachable? Are application requests succeeding? Is latency rising? Are resources approaching a limit? Are backups and replication healthy? Then select metrics and alerts that help answer those questions.

## Create actionable alerts

An alert should have a meaningful condition, severity, recipient, and response plan. Avoid creating alerts for every transient fluctuation. Too many noisy notifications lead people to ignore important signals.

For example, a team might alert when a relevant resource stays above a threshold for a sustained period, or when a replica member becomes unavailable. The exact conditions and available selectors vary. Use Atlas's current alert documentation and choose thresholds based on your normal workload.

Test delivery using a safe alert or configuration preview if available. Ensure recipients are current, escalation is defined, and sensitive details are not sent to an unapproved channel.

## Investigate a symptom

When latency rises:

1. Record when it began and which application endpoints are affected.
2. Check Atlas deployment events and metrics for the same period.
3. Compare application logs, request volume, and downstream services.
4. Inspect query shapes and explain plans for high-impact operations.
5. Check recent deployments, index changes, and traffic patterns.
6. Document the likely cause and what evidence supports it.

A database metric may correlate with an incident without proving its cause. Correlate timestamps across app and database telemetry.

## Exercises

1. Classify “CPU utilization over time,” “connection timeout message,” and “email when condition is met” as metric, log, or alert.
2. Create or draft one useful alert for a practice project and name its owner.
3. Why can alerting on every short spike become harmful?
4. Make an incident timeline using a hypothetical latency increase.
5. Explain why a green deployment status does not prove the application works.

### Exercise answers

1. CPU utilization is a metric; a timeout message is a log; an email triggered by a condition is an alert.
2. Use a condition relevant to your deployment, choose an appropriate duration and recipient, and define who will investigate it.
3. It creates alert fatigue and hides the events that actually need action.
4. Include start time, affected endpoint, deployment changes, metrics, log events, investigation, mitigation, and resolution time.
5. The deployment can be reachable while the app has invalid credentials, insufficient roles, faulty queries, or application-layer errors.

## Challenge: build a small dashboard plan

For a learning API that reads and writes Atlas documents, propose five measurements, three alerts, and a first-response checklist. Keep personal/customer data out of shared output.

### Challenge solution outline

Measurements might include request volume, error rate, database operation latency, connection count, and resource use. Alerts could cover sustained availability/resource symptoms, replication health where applicable, and elevated application error rate. First response: confirm scope/time, check recent changes, compare app and Atlas telemetry, inspect query patterns, and record safe evidence. Exact available signals depend on the hosting setup.

## Chapter checklist

- [ ] I can explain metrics, logs, and alerts.
- [ ] I use actionable thresholds and keep recipients current.
- [ ] I correlate application and database telemetry.
- [ ] I share sanitized monitoring evidence only.

## Further reading

- [Monitor Atlas deployments](https://www.mongodb.com/docs/atlas/monitor-cluster/)
- [Configure Atlas alerts](https://www.mongodb.com/docs/atlas/alerts/)
- [Atlas troubleshooting](https://www.mongodb.com/docs/atlas/troubleshoot-connection/)
