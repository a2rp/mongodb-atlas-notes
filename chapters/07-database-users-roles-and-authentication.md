# Chapter 07: Database Users, Roles, and Authentication

Atlas distinguishes people who manage cloud resources from identities that authenticate to MongoDB data. This chapter focuses on database users: accounts used by Compass, mongosh, or an application driver to connect to a database deployment.

## Learning goals

- Create a database user for a specific purpose.
- Understand authentication versus authorization.
- Choose a database role with least privilege.
- Separate human and application credentials.
- Rotate a credential safely when it is exposed.

## Authentication and authorization

Authentication answers “Who are you?” Authorization answers “What are you allowed to do?” A database username and authentication mechanism establish identity. Database roles grant actions on resources such as databases or collections.

A user might authenticate successfully but still receive a permission error when trying to write. That is an authorization issue. Conversely, a user with a role cannot connect if network access, username/password, or TLS configuration is wrong.

~~~text
Client connects
   -> network rule permits source?
   -> authentication proves database identity?
   -> authorization role allows requested operation?
   -> query executes
~~~

## Create an application user

In the intended Atlas project, open the database access area and create a database user using the current supported authentication method. Give it a distinct name such as `reading-list-app-dev`. Choose only the roles required by the application. If the app only reads from one database, do not grant write access to every database. If it must update a collection, scope permissions as narrowly as the platform and application design allow.

Do not use the Atlas account password as the database password. Do not share one credential among unrelated applications or environments. A developer's temporary test user and a production service user should have separate names, permissions, and secrets.

## Role examples

A built-in read-only role can be appropriate for a reporting client that should not change documents. A read/write role scoped to one application database can fit a simple service that needs to create and update that app's records. Exact role choices and built-in roles depend on MongoDB's current role catalog; review the privileges before selecting one.

Custom roles can grant targeted privileges, but they add design and review work. Start with a built-in role scoped to the right database when it satisfies the need. Avoid broad administrative roles for ordinary app code.

## Credential lifecycle

A safe credential process includes creation, secure storage, rotation, and removal. Store app secrets in a local secret manager for development and a managed secret store or workload identity mechanism for production. Rotate credentials when staff changes, an incident occurs, or policy requires it. Update the application configuration, verify the new credential, then disable the old one when safe.

If a secret is committed, assume it is exposed. Revoke or rotate it immediately. Removing the text from the latest file does not remove it from Git history or other copies.

## Exercises

1. An app reads from `catalog` but must not modify data. What permission principle should guide its role?
2. A deployment script manages Atlas projects while a web app reads book documents. Should both use the same identity? Explain.
3. A user authenticates but cannot insert. Which category of issue should you investigate?
4. Write a credential rotation plan with at least four steps.
5. List three places where a database password must not appear.

### Exercise answers

1. Least privilege: grant only read access to the needed database or resources.
2. No. The deployment identity and app database user serve different jobs and should have distinct, narrowly scoped permissions and credential lifecycles.
3. Authorization: inspect the user's database roles and resource scope, after confirming it connected to the intended deployment/database.
4. Create or configure a replacement secret, securely update the app, verify connections and behavior, then revoke the old credential and audit its use.
5. Committed source, screenshots/public docs, terminal history or logs, issue reports, and client-side bundles are unsafe places.

## Challenge: design roles for a small service

A library application has a web API, a read-only analytics job, and a human administrator. Define separate identities and describe the minimum permissions each should receive. Explain how you would test the permissions.

### Challenge solution example

- Web API: a dedicated database user with only the read/write actions needed for the app database.
- Analytics job: a separate user scoped to read-only access to the required collections.
- Human administrator: an individual Atlas account with project-level access appropriate to their operational duties; use a separate database identity only if they need direct database access.

Test using each identity in a practice deployment: confirm expected actions succeed and unintended writes or access to unrelated databases are denied. Review current role definitions and avoid using administrator credentials in application code.

## Chapter checklist

- [ ] I can distinguish authentication from authorization.
- [ ] I use separate identities for people and application services.
- [ ] I scope roles to the required databases and actions.
- [ ] I know how to rotate and revoke exposed credentials.

## Further reading

- [Atlas database users](https://www.mongodb.com/docs/atlas/security-add-mongodb-users/)
- [MongoDB built-in roles](https://www.mongodb.com/docs/manual/reference/built-in-roles/)
- [Atlas access management](https://www.mongodb.com/docs/atlas/access-management/)
