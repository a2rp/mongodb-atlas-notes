# Chapter 38: Capstone, Exercises, Challenges, and Answers

This capstone combines Atlas setup, safe connectivity, document design, CRUD, validation, indexes, monitoring, backup planning, and cost awareness. Build a small reading-list API using fictional data. The goal is to practice the full workflow, not to create a production-ready service without further review.

## Project requirements

The application should allow a user to:

- Add a book with title and author.
- List books with pagination or a small result limit.
- Mark a book as read or unread.
- Filter by author or read status.
- Reject invalid input and return useful error responses.
- Connect to an Atlas learning deployment using a protected URI.

For this capstone, authentication for end users may be out of scope, but the README must say so. Never expose a database credential in client-side code.

## Phase 1: plan the data model

A simple book document could be:

~~~json
{
  "title": "Dune",
  "author": "Frank Herbert",
  "read": false,
  "addedAt": "BSON Date value"
}
~~~

In a real insert, `addedAt` should be stored as a BSON Date, not the literal text shown above. MongoDB will add an `_id` if one is not supplied. Decide whether an ISBN or other stable identifier is needed and whether it must be unique.

Write down the primary queries before choosing indexes:

1. List a user's most recently added books.
2. Filter by read status.
3. Find a book by a stable identifier.

If users are part of the application, include ownership in the model and enforce it in every relevant query. A database role alone does not determine which end user owns an individual record.

## Phase 2: prepare Atlas safely

1. Use a dedicated project and disposable learning deployment.
2. Review current deployment options, region, and pricing.
3. Create a database user scoped to the app database and required operations.
4. Add a narrow network rule for the app's development environment.
5. Store the URI in a local secret provider or runtime environment.
6. Verify TLS and test connectivity using a supported driver.

Keep `.env`, local credentials, exports, and generated secret files out of Git. If a real secret is exposed, rotate it immediately.

## Phase 3: implement CRUD

Keep request validation and database access in clear layers. At minimum:

- Validate title and author are non-empty after trimming.
- Create a document with a server-generated timestamp.
- Use filters with parameters from the driver, not concatenated raw query text.
- Limit and sort list operations.
- Update by `_id` or another verified unique key.
- Return not-found when no document matched.

A mongosh example for marking a sample book read is:

~~~javascript
db.books.updateOne(
  { _id: ObjectId("<SAMPLE_ID_FROM_YOUR_DOCUMENT>") },
  { $set: { read: true } }
)
~~~

Replace the placeholder with a real ID only in your practice shell. Do not paste real records or IDs from a private production system into public documentation.

## Phase 4: validate and index

Add database validation for required fields and expected types after reviewing existing documents and application behavior. Candidate indexes depend on the actual query patterns. For example, if the collection is scoped by `userId` and sorted by `addedAt`, a candidate could be `{ userId: 1, addedAt: -1 }`. A unique ISBN index is only appropriate if ISBN is present and duplicate policy is clear.

Use explain statistics with representative sample data. An index should demonstrate a useful benefit that justifies its storage and write cost.

## Phase 5: test

Write unit tests for validation and service behavior, plus integration tests against a disposable database when appropriate. Cover:

- Valid book creation.
- Blank title rejection.
- Listing with a limit and stable sort.
- Read-state update for an existing book.
- Not-found behavior for an unknown ID.
- Authentication/authorization behavior in the API if implemented.
- Database unavailable or timeout handling.

Do not make tests depend on personal data or a developer's local path. CI should not use production credentials.

## Phase 6: operate and review

Set actionable monitoring and alerts for the app and database. Define what to do on connection failure and on accidental changes. Verify backup options and practice restoring into a separate target if the data matters. Track resource ownership and remove temporary resources when the course is done.

Before calling the app finished, review:

- Git diff and repository secrets.
- Tests and build from a clean checkout.
- Database user roles and network rules.
- Query plans and expected data growth.
- Pricing, alerts, backups, and recovery owner.
- README setup instructions and known limitations.

## Exercises

1. Draw the architecture from HTTP request to Atlas document.
2. Write three sample book documents with different read states.
3. List the API validations needed for creating a book.
4. Propose indexes for the three planned queries and explain which are candidates only.
5. Describe a safe credential rotation after a URI is accidentally committed.
6. Write a smoke test for the deployed API that does not reveal secret data.
7. Explain which capstone features are missing before production use.

### Exercise answers

1. Client calls API; API authenticates/validates, uses a driver with a server-side secret, reaches Atlas through permitted network and TLS, and performs a role-authorized operation.
2. Use fictional titles/authors, boolean read values, and BSON Date values for `addedAt`.
3. Trim title/author, check required values and length limits, validate identifier formats, and enforce any duplicate policy.
4. A stable identifier lookup may use a unique index; a user-scoped newest-first query may use `{ userId: 1, addedAt: -1 }`; a read-status filter may need a candidate index depending on selectivity and sort. Validate with real query plans and workload.
5. Revoke/rotate the credential, update the secret store and legitimate app instances, verify connectivity, inspect activity, remove exposed copies from history where possible, and notify the owner. Do not rely on deleting the line alone.
6. Send a request using a test account and assert status, response shape, and a known non-sensitive result; avoid logging credentials or full private documents.
7. Possible gaps: end-user authentication/authorization, abuse controls, rate limiting, production migrations, observability, tested recovery, privacy/legal review, and resilience testing.

## Final challenge: production-style review

Present your capstone to a reviewer. Demonstrate one create, read, update, and validation failure using fake data. Show the network and role design without revealing credentials. Explain index evidence, backup/recovery assumptions, estimated cost source, and what happens if Atlas is unreachable.

### Challenge answer guide

A strong walkthrough shows the app sends requests to a server, not directly from an untrusted browser to Atlas; credentials are stored securely; the database user has narrow privileges; and only approved network sources can connect. CRUD results are verified in a test database. Invalid inputs are rejected clearly. Index choices are supported by explain evidence. Backup and cost statements link to current Atlas configuration/docs. If Atlas is unreachable, the app applies bounded retries, returns a safe error, and alerts operators rather than retrying forever or exposing secrets.

## Course completion checklist

- [ ] I can create a deployment and connect safely.
- [ ] I understand Atlas organizations, projects, roles, and network access.
- [ ] I can model documents, validate writes, and perform CRUD.
- [ ] I can use indexes and explain plans to investigate queries.
- [ ] I can describe backup, restore, monitoring, and scaling tradeoffs.
- [ ] I know the risks and current availability caveats for Atlas services.
- [ ] I can build and test an application without committing secrets.
- [ ] I check official documentation for version-specific features and prices.

## Keep learning

Atlas, driver APIs, service tiers, and console screens evolve. Before applying a chapter to a real system, verify the current official documentation, your organization's security policy, and the current billing details. These notes are a learning guide, not a substitute for a production architecture or compliance review.

- [MongoDB Atlas documentation](https://www.mongodb.com/docs/atlas/)
- [MongoDB drivers](https://www.mongodb.com/docs/drivers/)
- [Atlas security](https://www.mongodb.com/docs/atlas/security/)
- [Atlas billing](https://www.mongodb.com/docs/atlas/billing/)
