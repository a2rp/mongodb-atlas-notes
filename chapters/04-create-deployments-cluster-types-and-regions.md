# Chapter 04: Create Deployments, Types, and Regions

An Atlas deployment is the managed MongoDB environment your application connects to. Creation choices affect supported features, performance, resilience, network options, and cost. Exact names and availability change, so always compare the options currently shown in your Atlas project with the official pricing and deployment documentation.

## Learning goals

- Select a deployment for learning without assuming a particular plan is always free.
- Understand why cloud provider and region matter.
- Identify cost and lifecycle details before creating resources.
- Make a deployment in the correct project and verify it is ready.

## Before creating anything

Confirm the selected organization and project. Review available deployment types and current billing terms. Consider the data sensitivity, expected workload, availability needs, and whether the resource is temporary. Do not upload real customer or confidential data to an experimental deployment.

The lowest-cost option may have limits or be unavailable in a particular region. A larger deployment can incur charges even when your application is idle, depending on current product terms. Review cost estimates, storage, backups, network features, and whether resources continue billing after you stop using them.

## Choose a location deliberately

The cloud provider and region affect latency, data residency, available features, and possible network costs. For a local learning exercise, choose a region reasonably close to you if an appropriate option exists. For a real service, choose based on where users and dependent services live, legal requirements, disaster-recovery design, and cloud-provider architecture.

Do not select a region solely because it is geographically close if the application's data rules or platform requirements say otherwise. Data residency and regional availability require careful review.

## Creation workflow

Atlas console screens change, but a typical flow is:

1. Open the intended project and choose the action to create a database deployment.
2. Compare the current deployment types, tiers, provider choices, and included features.
3. Select a region and configuration appropriate to the learning goal.
4. Review storage, backup, scaling, and security options.
5. Name the deployment without putting secrets or private customer details in the name.
6. Review price and terms, then create the resource.
7. Wait until Atlas reports it is ready before trying to connect.
8. Record how to remove it when the exercise is complete.

The console may offer sample data. Sample data is useful for practice, but confirm what it creates and whether you want it in this project.

## Verify the result

Check that the deployment appears in the selected project, its status indicates readiness, and the chosen provider/region are correct. Find the connection instructions but do not publish a complete URI containing credentials. A deployment status is not yet proof that a client can connect; network access and database authentication are separate steps covered later.

## Exercises

1. Without creating a deployment, list the deployment options available in a practice project and what each appears suited for.
2. Identify three factors that affect region choice.
3. Write a pre-create checklist that includes cost, security, location, and cleanup.
4. Explain why an Atlas deployment being ready does not guarantee a successful application connection.
5. If you create a practice deployment, record its project and the steps to remove it safely.

### Exercise answers

1. Options vary by account and date. Compare the current documentation and console descriptions; note limits and included capabilities rather than memorizing a tier name.
2. Latency, data residency, availability of features, cloud-provider dependencies, and disaster-recovery plans can all matter.
3. Confirm project, provider/region, expected charge, data classification, access plan, backup need, and cleanup owner/date.
4. The client also needs a permitted network path, valid database credentials, supported TLS, and a correctly formatted URI.
5. Use the deployment's current Atlas console controls and check for dependencies before deletion. Verify that deleting the deployment will not remove data you need.

## Challenge: choose an environment

A class needs a temporary deployment for students to learn document insertion. A separate company app serves users in a regulated region and needs backups. Explain why the same deployment choice may not suit both cases.

### Challenge solution outline

The class environment should be disposable, low cost, isolated, and use fake data with limited permissions. The company environment needs documented data residency, security review, appropriate availability, backup and restore planning, monitoring, support, and a deployment type that meets required workload and compliance needs. Check current product capabilities and consult the responsible organization before creating production resources.

## Chapter checklist

- [ ] I confirm the organization and project.
- [ ] I compare current deployment options and costs.
- [ ] I choose provider and region based on requirements.
- [ ] I know how to verify readiness and safely remove practice resources.

## Further reading

- [Create a database deployment](https://www.mongodb.com/docs/atlas/create-database-deployment/)
- [Atlas database editions](https://www.mongodb.com/docs/atlas/database-editions/)
- [Atlas billing](https://www.mongodb.com/docs/atlas/billing/)
