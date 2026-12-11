# Chapter 03: Atlas Console and Resource Navigation

The Atlas console is the web interface for viewing and managing organization and project resources. Navigation labels and layouts can change, so focus on the resource hierarchy and current documentation rather than memorizing one screenshot.

## Learning goals

- Locate organization, project, deployment, and security settings.
- Understand the difference between a status indicator and a full health assessment.
- Find connection instructions and resource documentation.
- Make changes deliberately and verify their effect.

## Find your way around

After signing in, check the selected organization and project before changing anything. A common source of mistakes is editing the wrong project. The project overview typically provides access to deployments, data services, security settings, monitoring, alerts, and billing-related views. The exact menu structure depends on current product design and account permissions.

A careful console session follows this pattern:

1. Confirm the organization and project name.
2. Locate the resource you intend to change.
3. Read the current value and any warnings.
4. Understand the impact and cost before saving.
5. Apply one change at a time.
6. Verify the new status and test the intended behavior.

For example, when adjusting a network access rule, confirm that the rule belongs to the intended project and that the address belongs to the trusted development environment. Do not add a broad rule just to make a connection work without understanding the exposure.

## Status, events, and activity

A green or healthy indicator is useful but does not prove your application is functioning correctly. The database can be available while the app has an invalid URI, insufficient role, or query bug. Check deployment status, recent events, metrics, application logs, and an actual connection test.

Keep a short record of meaningful administrative changes: date, project, setting, reason, and verification. This is especially helpful when several people share project access.

## Read-only exploration first

Before creating or deleting resources, explore the console in read-only mode. Identify where Atlas shows:

- Current organization and project.
- Deployments and deployment status.
- Database access and network access settings.
- Monitoring metrics and alerts.
- Backup and restore controls when available.
- Connection instructions and driver snippets.

Some features may be unavailable for your deployment type or plan. Treat a disabled option as a prompt to check documentation, not as an invitation to change plans without considering cost.

## Exercises

1. Sign in and write down the organization and project currently selected. Do not include private account information in a public note.
2. Find the deployment list and note which deployment is for learning.
3. Locate the area that displays database users and the area that displays network access rules. Explain the difference.
4. Find a monitoring view and identify one metric. State what it can and cannot tell you.
5. Practice describing a proposed setting change before saving it.

### Exercise answers

1. Use the names shown in your own Atlas console; these values differ for each learner.
2. The deployment name and status should be visible within the selected project; label its purpose yourself if the console does not.
3. Database users authenticate to the database; network access rules decide which source addresses can attempt a network connection.
4. A metric might show resource use or operations over time. It provides evidence about one aspect of system behavior but does not prove the whole app is healthy.
5. Include the current value, intended new value, expected benefit, possible security/cost impact, and verification step.

## Challenge: console change review

Choose a non-destructive setting in a practice project, such as an alert threshold or a temporary description. Record the current value, intended change, and how you will verify it. Apply the change only if it is safe, then verify and restore it if it was only for practice.

### Challenge solution example

For an alert threshold, record the alert name and current condition. Change a test alert threshold, save it, revisit the alert settings to verify it, and restore the original value. Do not trigger costly scaling changes or loosen network security just for an exercise. If you cannot identify the effect, do not apply the change; locate its documentation first.

## Chapter checklist

- [ ] I confirm organization and project before making changes.
- [ ] I can locate deployment, security, monitoring, and connection areas.
- [ ] I treat status indicators as one signal, not a complete diagnosis.
- [ ] I verify changes after saving and consider cost/security impact.

## Further reading

- [Atlas project settings](https://www.mongodb.com/docs/atlas/project-settings/)
- [Atlas monitor deployments](https://www.mongodb.com/docs/atlas/monitor-cluster/)
- [MongoDB Atlas documentation home](https://www.mongodb.com/docs/atlas/)
