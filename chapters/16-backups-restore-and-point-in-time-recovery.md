# Chapter 16: Backups, Restore, and Point-in-Time Recovery

Backups protect against some data-loss events, but having a backup configured is not the same as proving recovery works. Recovery planning includes backup frequency, retention, restore target, recovery point objective (RPO), recovery time objective (RTO), access control, and testing. Atlas backup capabilities depend on deployment type and current plan.

## Learning goals

- Explain snapshots and point-in-time recovery at a high level.
- Define RPO and RTO in plain language.
- Review Atlas backup availability and cost.
- Plan and verify a safe restore without overwriting important data.

## Backup concepts

A snapshot is a copy of database state at a point in time. Point-in-time recovery can restore to a selected moment within a supported window, subject to the current backup configuration. A manual export is a separate copy created through tools and may require additional storage and operational work.

- **RPO:** how much recent data the organization can tolerate losing.
- **RTO:** how long the organization can tolerate the system being unavailable while recovering.

A short RPO may require more frequent or continuous backup features and associated cost. A short RTO requires rehearsed steps, permissions, communication, and a suitable restore target.

## Review backup settings

In the intended Atlas project, inspect backup settings for the deployment and verify schedule, retention, backup type, region/storage considerations, and who can restore data. Feature names and options change. Check current Atlas documentation and pricing, then confirm that the settings satisfy the application requirement.

Do not assume every deployment includes the same backup features. Record the plan and any limitations. Protect backup access as carefully as database access because backups contain sensitive data too.

## Restore safely

For a learning exercise, restore to a separate test deployment or isolated namespace where supported. Confirm the target before starting. A restore may replace or create data and can have cost or downtime implications. Do not test recovery by overwriting production.

A recovery test should verify:

1. The desired restore point is available.
2. The restore operation completes and records are present.
3. Counts and important sample queries match expectations.
4. Application access works with secure credentials.
5. The recovery time is measured and recorded.
6. The temporary restored resource is cleaned up safely.

## Backup is not archival policy

A backup helps restore system state; it does not automatically satisfy long-term retention, legal hold, export portability, or data deletion obligations. Define retention requirements and verify how deletion requests interact with backup retention under current policy and law.

## Exercises

1. Explain RPO and RTO with an example for a photo-sharing app.
2. Find which backup options are available for a practice deployment without starting a restore.
3. Why should a restore test use a separate target?
4. Write six checks for a successful restore drill.
5. Name one reason a backup may exist but still fail your recovery goal.

### Exercise answers

1. If the app accepts uploads every few seconds, the RPO states how much recent upload data could be lost; the RTO states how long users may wait before service returns.
2. Options depend on current deployment and plan. Record schedule, retention, restore window, and any limitations shown in the current console/docs.
3. Restoring over production risks destroying or replacing live data and disrupts users; an isolated target proves recovery without that risk.
4. Verify restore point, operation status, expected records, application query, measured elapsed time, and cleanup/permissions.
5. The backup may be too old, not restorable within the required time, inaccessible to the operators, corrupted, or missing the required data scope.

## Challenge: write a recovery runbook

A small inventory service can lose at most 30 minutes of data and must be restored within four hours. Write a runbook covering backup configuration, role assignment, restore target, verification, communication, and practice schedule. Do not assume a feature is available until you verify it for the selected deployment.

### Challenge solution outline

Translate the limits into RPO of 30 minutes and RTO of four hours. Confirm current Atlas backup features and cost can meet them; configure retention and access accordingly. Document who can start recovery, where to restore, how to verify a sample inventory query, how to switch the app safely, who communicates status, and how to preserve the failed state for investigation. Run a timed drill and revise the plan based on evidence.

## Chapter checklist

- [ ] I can define RPO and RTO.
- [ ] I verified the backup options and cost for the deployment.
- [ ] I have a separate-target restore test plan.
- [ ] I know backups also need access control and retention planning.

## Further reading

- [Atlas backup and restore](https://www.mongodb.com/docs/atlas/backup-restore-cluster/)
- [Restore a cluster](https://www.mongodb.com/docs/atlas/restore/)
- [MongoDB data backup methods](https://www.mongodb.com/docs/manual/core/backups/)
