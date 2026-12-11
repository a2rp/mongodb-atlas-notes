# Chapter 21: Encryption, Auditing, and Compliance Concepts

This chapter introduces the questions to ask about protecting data and proving how it is accessed. Encryption and audit features vary by deployment, region, plan, and configuration. Confirm current Atlas documentation and your organization's legal/security requirements before relying on any control.

## Learning goals

- Distinguish encryption in transit from encryption at rest.
- Understand customer-managed encryption keys at a high level.
- Explain what database auditing records and what it cannot prove.
- Avoid treating a cloud feature as automatic compliance.

## Encryption in transit and at rest

Encryption in transit protects data while it travels between a client and database service. Use supported drivers, keep TLS certificate validation enabled, and investigate certificate or hostname errors instead of bypassing validation.

Encryption at rest protects stored data on the underlying storage media. Atlas provides platform security capabilities, and some configurations may support customer-managed keys through a cloud key-management service. Availability and setup are plan- and provider-dependent. Customer-managed keys add responsibilities: key policies, rotation, availability, auditing, and recovery procedures.

Encryption does not replace authorization. A person or service with valid access to decrypt and read data can still misuse it. Strong identity controls and least privilege remain necessary.

## Auditing

Audit logs can record selected administrative or database events where supported and configured. They can help answer who performed an action and when, but they do not automatically explain intent or prove every application-level event. Protect logs, define retention, restrict access, and consider whether logged values could contain sensitive data.

Before enabling an audit policy, define investigation questions: which changes matter, who reviews records, how long records are kept, and where they are stored. Logging everything without a review process can create cost and privacy risks.

## Compliance responsibility

A cloud provider's certifications or compliance reports describe the provider's control environment. They do not automatically make every customer application compliant. The customer must configure the service and application appropriately, handle personal data lawfully, define retention/deletion behavior, and assess contracts and regulations with qualified owners.

## Exercises

1. Explain the difference between data in transit and data at rest.
2. Why does encryption not replace database roles?
3. Name three responsibilities introduced by customer-managed keys.
4. What is one limitation of audit logs as incident evidence?
5. Why does a provider's compliance certification not automatically certify your application?

### Exercise answers

1. In-transit encryption protects communication between endpoints; at-rest encryption protects stored media or backup data.
2. Authorized users may still read decrypted information. Roles decide which identities can perform data operations.
3. Key access policies, rotation, availability, audit, backup, and recovery planning are examples.
4. Logs may omit events, contain incomplete context, have retention limits, or need correlation with application logs to explain intent.
5. Customer configuration, application controls, data handling, access, and regulatory obligations remain the customer's responsibility.

## Challenge: data protection plan

A service stores user email addresses and private notes. Propose controls for transport, stored data, identities, audit review, retention, key management, and incident response. Identify questions that must be answered by the security/legal owner rather than guessed.

### Challenge solution outline

Use TLS with verified certificates, least-privilege app users, secure secret storage, appropriate database access and backups, and a documented retention/deletion policy. Evaluate encryption and customer-managed key options against the current plan and risk requirements. Define audit events, protected storage, reviewers, and incident escalation. Ask the responsible owner about regulatory basis, retention period, data residency, key ownership, and breach notification obligations; these cannot be inferred from the database configuration alone.

## Chapter checklist

- [ ] I understand transport and storage encryption are different.
- [ ] I keep authorization controls even when encryption is enabled.
- [ ] I define audit purpose, access, retention, and review ownership.
- [ ] I do not claim compliance from a platform setting alone.

## Further reading

- [Atlas encryption at rest](https://www.mongodb.com/docs/atlas/security-kms-encryption/)
- [Atlas auditing](https://www.mongodb.com/docs/atlas/database-auditing/)
- [Atlas security](https://www.mongodb.com/docs/atlas/security/)
- [MongoDB Atlas shared responsibility](https://www.mongodb.com/resources/products/fundamentals/shared-responsibility)
