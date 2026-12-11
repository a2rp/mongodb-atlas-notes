# Chapter 35: Billing, Cost Planning, and Resource Tags

Atlas cost depends on the resources and services you configure. Prices can vary by cloud provider, region, deployment type, size, storage, backups, network transfer, and optional data services. Always use the current Atlas pricing and project billing views before creating or scaling a resource.

## Learning goals

- Identify common sources of Atlas charges.
- Estimate cost using current project settings and official pricing.
- Set ownership, budgets/alerts, and cleanup routines.
- Avoid surprise costs during learning and testing.

## Common cost drivers

Potential charges can include database compute, provisioned or used storage, backup retention, data transfer, private networking, search or stream-processing capacity, federated queries, and other configured services. Exact billing units and inclusions change over time. Free, trial, shared, flex, or dedicated options may have limits and eligibility conditions; never assume a plan is always free or unchanged.

A practice deployment that remains active after a lesson may continue to incur charges. A database that receives little traffic is not necessarily cost-free. Review the resource lifecycle and billing behavior before relying on idle periods.

## Estimate before creating

Use the current Atlas pricing pages and project cost tools. Record the provider, region, deployment type, size, storage, backup configuration, expected runtime, and any additional services. Estimate both normal use and a growth scenario. For class or temporary environments, decide when resources will be removed and who owns cleanup.

Tags or names can help identify team, application, and environment when supported. Use non-sensitive values such as `team=learning` or `environment=dev`; do not put credentials, customer identifiers, or confidential details into tags.

## Budget and alert practices

Configure billing contacts and cost alerts where available. A cost alert is an early signal, not necessarily a hard spending cap. Set resource-level limits where the service supports them, restrict who can scale deployments, review invoices regularly, and remove unused resources. Understand how budgets behave and whether they notify or block activity.

For a course or workshop, assign one owner to verify cleanup of deployments, backups, temporary federation instances, and unused credentials after the exercise.

## Exercises

1. Name five potential cost drivers to check before creating a learning project.
2. Why is a low-traffic database not automatically free?
3. What is the difference between an alert and a hard spending limit?
4. Make a cleanup checklist for a one-day workshop.
5. Where should you check exact current prices for your configuration?

### Exercise answers

1. Compute/deployment runtime, storage, backups, data transfer, region, and optional services such as search or stream processing are examples.
2. Some resources may incur time-based or storage charges independent of request volume.
3. An alert notifies someone when a condition is met; a hard limit would prevent or stop usage, and may not exist for every resource/service.
4. List deployments, temporary database users, network rules, backup settings, API keys, federation/stream resources, exported files, and owner/date for removal.
5. Use Atlas's current pricing page and the billing/cost interface for the selected organization/project and configuration.

## Challenge: create a cost-aware learning plan

Plan a short workshop for ten learners. Choose isolated resources, define who owns them, estimate cost using current Atlas tools, set notifications, and write a cleanup procedure. The plan must prevent learners from using shared production credentials or creating resources without oversight.

### Challenge solution outline

Use a dedicated workshop project with fake data and scoped users. Have an instructor or owner create/approve deployments and check current per-resource pricing before the session. Set billing contacts and alerts, restrict creation privileges where practical, record start and cleanup times, and verify all resources and temporary access are removed after the workshop. Keep the actual estimate with the date and configuration because prices change.

## Chapter checklist

- [ ] I check current pricing before creating or scaling resources.
- [ ] I understand alerts may notify without imposing a hard cap.
- [ ] I assign ownership and cleanup dates to temporary resources.
- [ ] I use non-sensitive resource tags and review costs regularly.

## Further reading

- [MongoDB Atlas pricing](https://www.mongodb.com/pricing)
- [Atlas billing](https://www.mongodb.com/docs/atlas/billing/)
- [View project costs](https://www.mongodb.com/docs/atlas/billing/view-project-costs/)
