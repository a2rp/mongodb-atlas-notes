# Chapter 02: Organizations, Projects, and Access

Atlas groups cloud resources into organizations and projects. The hierarchy helps teams separate ownership, billing, access, and deployments. Learning this structure before creating resources makes a later cleanup much easier.

## Learning goals

- Describe organization and project boundaries.
- Distinguish Atlas website users from database users.
- Understand role-based access at a high level.
- Organize practice and production resources separately.

## Organization and project hierarchy

An organization is a top-level container for Atlas users, projects, and organization-level policies. A project contains database deployments and project-specific settings such as network access, database users, and alerts. A deployment is created inside a project. The same person can have different roles across organizations or projects.

~~~text
Organization: Example Learning Team
  Project: Atlas Practice
    Deployment: practice database
    Database user: practice-app
    Network rules and alerts
  Project: Production Service
    Deployment: production database
    Separate users, policies, and monitoring
~~~

Avoid placing every environment into one project if it makes access, billing, or safety confusing. A small learning project is easier to remove when practice is complete. Organizations and projects can have different features or policies depending on the account and current Atlas plan.

## Atlas website users and database users

An Atlas website user signs into the Atlas console or uses administration tools to manage cloud resources. A database user authenticates to a MongoDB deployment and accesses data according to database roles. Do not create a database user with broad permissions just because an Atlas website user needs to create a project.

For teams, invite people using their own accounts rather than sharing one login. Assign the narrowest role that lets each person do their job. Use separate service credentials for applications, and rotate or remove them when no longer needed.

## Access control basics

Role-based access control assigns permissions through roles. A project role might allow viewing or administering project resources; a database role controls data operations such as reading or writing collections. The exact role names and scopes change as Atlas evolves, so use current docs and review what each role permits before assigning it.

A safe access review asks:

- Who needs access?
- Which organization or project do they need?
- Do they need to manage Atlas resources, read database data, or both?
- Is the access temporary or ongoing?
- How will access be removed when the person or service no longer needs it?

## Create a learning structure

1. Sign in using your own Atlas account.
2. Select or create a clearly named organization.
3. Create a project such as `atlas-learning`.
4. Keep practice deployments in that project.
5. Add collaborators only when needed, assigning limited access.
6. Give application code its own database user in the project rather than using a human account.

Names should identify purpose and environment without revealing private details. Avoid putting passwords, customer names, or sensitive infrastructure information in project names.

## Exercises

1. Draw an organization containing separate development and production projects.
2. Explain why a website account should not be used as the app's database login.
3. A teammate only needs to view project metrics. What principle should guide role selection?
4. List four questions to ask before inviting a contractor to a project.
5. Describe one benefit of a separate learning project.

### Exercise answers

1. One organization can contain `app-development` and `app-production`, each with separate deployments, database users, network policy, and monitoring.
2. The website account manages Atlas resources; application database access needs its own scoped identity and credential lifecycle.
3. Least privilege: select a role that allows viewing the needed metrics without granting unrelated administration or data access.
4. Confirm the exact project, required task, minimum role, expiration/removal date, and whether data access is necessary.
5. It isolates test resources and makes it easier to see costs and remove learning-only users, rules, or deployments.

## Challenge: design a team layout

Design Atlas organization and project boundaries for a small team with a practice environment, staging, and production. Identify which credentials belong to people, which belong to apps, and how you would remove temporary access.

### Challenge solution example

Use one organization with projects such as `service-practice`, `service-staging`, and `service-production` when shared organizational policy makes sense. Give developers limited project access, use distinct database users for each environment, and store application credentials in environment-specific secret stores. Use separate least-privilege Atlas roles for administration. Review temporary collaborators on a schedule and remove access immediately when it is no longer needed. Separate organizations may be appropriate when ownership or policy boundaries demand stronger separation.

## Chapter checklist

- [ ] I can explain organization, project, deployment hierarchy.
- [ ] I distinguish Atlas console identities from database identities.
- [ ] I choose roles using least privilege.
- [ ] I separate learning resources from production resources.

## Further reading

- [Atlas organizations](https://www.mongodb.com/docs/atlas/organizations/)
- [Atlas projects](https://www.mongodb.com/docs/atlas/projects/)
- [Atlas access management](https://www.mongodb.com/docs/atlas/access-management/)
