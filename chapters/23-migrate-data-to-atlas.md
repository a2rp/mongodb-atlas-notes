# Chapter 23: Migrate Data to Atlas

Moving a database to Atlas is more than copying documents. A migration plan must account for schema and indexes, database version compatibility, users and roles, network access, ongoing writes, downtime limits, validation, and rollback. Select a migration method based on source size, topology, supported versions, and business requirements.

## Learning goals

- Compare a simple export/import with a live or staged migration.
- Inventory a source before moving it.
- Plan validation, cutover, and rollback.
- Protect credentials and personal data during migration.

## Start with an inventory

Record the source MongoDB version and topology, databases and collection sizes, indexes, validators, users/roles, application dependencies, write volume, and maintenance window. Confirm that the source and Atlas target versions/features are compatible. Use current MongoDB migration documentation because supported tools and migration paths change.

A small practice database can use MongoDB Database Tools for dump and restore. Larger or production migrations may require a dedicated Atlas migration workflow or another supported method that keeps data synchronized before cutover.

## Basic dump and restore concept

A dump creates a portable representation of source data; restore loads it into a target. The following commands are examples only. Use secure credential handling and the exact source/target connection instructions for your environment.

~~~powershell
mongodump --uri="<SOURCE_URI_FROM_SECURE_CONFIGURATION>" --archive=reading-list.archive --gzip
mongorestore --uri="<TARGET_URI_FROM_SECURE_CONFIGURATION>" --archive=reading-list.archive --gzip
~~~

Do not paste real URIs into saved shell history, scripts, tickets, or repository files. Follow the Database Tools' current options for prompting or protected configuration. Confirm the dump file is protected and encrypted as required; it may contain the entire dataset.

## Staged migration and cutover

For a production move, a common conceptual sequence is:

1. Prepare the target and network access.
2. Copy an initial snapshot.
3. Keep the target synchronized or plan a controlled write pause, using a supported method.
4. Compare counts, indexes, validators, and representative queries.
5. Pause or route writes according to the tested cutover design.
6. Switch the application configuration securely.
7. Verify reads, writes, latency, and errors.
8. Keep the old source protected until rollback criteria and retention rules allow retirement.

The precise sequence depends on the migration method and consistency requirements. Do not invent a synchronization strategy for production; use a documented supported workflow and involve the database owner.

## Validate the target

Document how you will compare record counts, sample documents, indexes, validation rules, application behavior, and data freshness. Counts alone do not prove data is correct. Run key business queries and compare representative records. Keep migration logs free of secrets and sensitive document contents.

## Exercises

1. List six items to inventory before migration.
2. Why can a simple dump/restore be insufficient for a busy production database?
3. Name four things to verify after restore.
4. Why should the old source not be deleted immediately after cutover?
5. Describe how you will protect a dump file.

### Exercise answers

1. Version/topology, sizes, indexes, validators, users/roles, write rate, compatibility, app dependencies, and downtime target are useful items.
2. Writes occurring during the copy may be missing or inconsistent, and downtime may exceed the allowed window.
3. Counts, sample documents, indexes/validators, recent data, critical application queries, permissions, and error/latency metrics.
4. It may be needed for rollback or verification until the new system is proven and retention/ownership requirements are satisfied.
5. Restrict file permissions, store it only in an approved encrypted location, limit retention/access, and securely remove it when no longer needed.

## Challenge: migrate a small practice database

Move a disposable database with two collections to a separate Atlas learning deployment. Document the method, protect credentials, compare collection counts and indexes, test one application query, and record the cleanup plan. Do not use production or sensitive data.

### Challenge solution outline

Choose a supported Database Tools workflow or current Atlas migration option, create a secure dump, restore to the intended target, and inspect the target database. Compare counts, indexes, and sample records; run the app's read/write test. Keep a record of the target project and remove the dump and temporary resources according to your data-handling policy.

## Chapter checklist

- [ ] I inventory versions, data shape, indexes, and write activity.
- [ ] I select a supported method based on downtime and data size.
- [ ] I verify more than just collection counts.
- [ ] I protect migration files, credentials, and rollback options.

## Further reading

- [MongoDB migration options](https://www.mongodb.com/docs/atlas/migration/)
- [Atlas Live Migration](https://www.mongodb.com/docs/atlas/live-migration/)
- [mongodump](https://www.mongodb.com/docs/database-tools/mongodump/)
- [mongorestore](https://www.mongodb.com/docs/database-tools/mongorestore/)
