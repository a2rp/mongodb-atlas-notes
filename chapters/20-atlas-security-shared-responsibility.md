# Chapter 20: Atlas Security and Shared Responsibility

Cloud security is shared. MongoDB operates and secures the managed platform, while customers configure their accounts, identities, network access, data permissions, application behavior, and data policies. Exact responsibilities depend on the service and contract. Review the current Atlas shared responsibility documentation for your use case.

## Learning goals

- Explain shared responsibility without assuming the provider secures every app decision.
- Apply least privilege to people and application identities.
- Review network access, credentials, and data handling.
- Build a basic security review checklist.

## Security layers

A practical review considers several layers:

1. **Account and organization:** protect sign-in, enforce suitable authentication and access policies, and remove former users.
2. **Project access:** assign Atlas roles based on required administrative tasks.
3. **Database access:** create separate users with scoped database roles.
4. **Network:** limit allowed sources and use private networking where appropriate.
5. **Transport and storage:** verify encryption controls and certificate validation for the selected configuration.
6. **Application:** validate inputs, authorize requests, and avoid exposing credentials or data.
7. **Operations:** monitor changes, rotate secrets, plan backups, and review access regularly.

No single control is enough. A strong password does not make an open network rule safe, and a private network does not replace user authentication.

## Least privilege

Least privilege means granting only the access required for a task and removing it when the task ends. Use separate identities for administrators, applications, reporting jobs, and temporary contractors. Avoid shared accounts because they obscure accountability and make revocation harder.

Review privileges periodically and after changes in ownership. When possible, separate the ability to manage cloud resources from the ability to read application data.

## Security incident basics

If a credential or API key is exposed, revoke or rotate it immediately, identify affected environments, review audit/activity information where available, inspect access logs and data activity, and notify the appropriate security owner. Removing the secret from the latest file does not remove copies from Git history, caches, logs, or forks.

## Exercises

1. Explain the customer's security responsibilities even when using a managed database.
2. A developer needs to read one collection for debugging. What is safer than granting full administration?
3. Name three security controls that complement each other.
4. What steps should follow a leaked database credential?
5. Why are shared team database accounts difficult to manage securely?

### Exercise answers

1. The customer still configures identity, roles, network access, application authorization, data policies, secret handling, and operational practices.
2. Create a temporary, scoped read-only database identity for the needed resource and remove it after debugging.
3. Identity/least privilege, narrow network access, TLS, input validation, secret storage, and monitoring are examples; each addresses a different layer.
4. Rotate or revoke it, update legitimate consumers securely, inspect use/activity, remove unsafe copies where possible, and notify the responsible owner under policy.
5. Actions cannot be attributed clearly, permissions tend to become broad, and removing one person's access can require changing a shared secret for everyone.

## Challenge: security review a practice project

Create a checklist to review account access, project roles, database users, network rules, secret storage, TLS behavior, backups, and monitoring. Mark each as verified, needs work, or not applicable. Do not paste real secrets into your report.

### Challenge solution outline

Document the setting and evidence without sensitive values. Confirm each identity and its role; remove unused users; restrict network rules; verify credentials are external to source; keep certificate verification enabled; confirm backup/restore arrangements if data matters; and define an alert contact. Assign an owner and date for each unresolved item. A review checklist is useful only when findings lead to action.

## Chapter checklist

- [ ] I understand Atlas security is shared between provider and customer.
- [ ] I assign least-privilege access to people and services.
- [ ] I combine identity, network, transport, application, and operational controls.
- [ ] I know how to respond to an exposed credential.

## Further reading

- [MongoDB Atlas shared responsibility model](https://www.mongodb.com/resources/products/fundamentals/shared-responsibility)
- [Atlas security](https://www.mongodb.com/docs/atlas/security/)
- [Atlas access management](https://www.mongodb.com/docs/atlas/access-management/)
