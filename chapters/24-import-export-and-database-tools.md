# Chapter 24: Import, Export, and MongoDB Database Tools

MongoDB Database Tools include command-line utilities for moving or inspecting data. They are useful for learning, data exchange, and some administration tasks. A data export is not automatically a complete backup plan: it may not include every deployment setting, user, index, validator, or operational detail in the way you expect.

## Learning goals

- Tell mongodump/mongorestore apart from mongoimport/mongoexport.
- Import a small JSON or CSV sample into a practice collection.
- Export selected data carefully.
- Protect exported files and connection credentials.

## Choose the right tool

- `mongodump` and `mongorestore` work with BSON archive/dump formats for backup/restore workflows supported by the tools.
- `mongoimport` loads JSON, CSV, or TSV data into a collection.
- `mongoexport` exports documents to JSON or CSV for data exchange.

Tool capabilities and flags depend on the current Database Tools version. Read the official reference for the installed version. JSON and CSV are useful interchange formats, but they may not preserve all MongoDB-specific types and database metadata as a BSON-oriented backup does.

## Example JSON import

A newline-delimited JSON file can contain one document per line:

~~~json
{"title":"Dune","author":"Frank Herbert","publishedYear":1965}
{"title":"Kindred","author":"Octavia E. Butler","publishedYear":1979}
~~~

An example command for a disposable practice collection:

~~~powershell
mongoimport --uri="<URI_FROM_SECURE_CONFIGURATION>" --db=reading_list --collection=books --file=books.json
~~~

For a JSON array format, the tool may require an option such as `--jsonArray`; check its current documentation. Avoid including real credentials directly in a saved command or script. Use a secure configuration method and keep the input file free of sensitive information.

## Example export

~~~powershell
mongoexport --uri="<URI_FROM_SECURE_CONFIGURATION>" --db=reading_list --collection=books --out=books-export.json
~~~

The exported file may contain private data. Protect its storage and remove it according to the data-handling policy. Verify the export by inspecting a few sample records in a safe environment; do not publish it to the repository.

## Common import mistakes

- Importing into the wrong project, database, or collection.
- Treating all CSV values as the intended BSON types without checking conversion behavior.
- Running an import that inserts duplicates on every retry.
- Overwriting or dropping existing data without a verified copy.
- Publishing an export containing personal data or credentials.

Before importing, test with a small sample, choose whether data should be appended or replaced according to the tool's supported options, and verify the target. A repeatable import should account for duplicate handling and unique indexes.

## Exercises

1. Match each goal to a tool: restore a dump, load a CSV, export JSON documents.
2. Why is JSON export not necessarily a complete database backup?
3. Import two fake JSON records into a practice collection.
4. Export a small sample and inspect its fields without sharing the file.
5. List three protections for an export file.

### Exercise answers

1. Restore: `mongorestore`; load CSV: `mongoimport`; export JSON: `mongoexport`.
2. It may omit deployment configuration, indexes or metadata depending on method, and JSON may not preserve every BSON type exactly.
3. Use a disposable collection and the current `mongoimport` syntax; verify count and field types afterward.
4. Use `mongoexport` with a limited sample or disposable dataset and inspect locally.
5. Restrict access, store it on an approved encrypted volume, limit retention, and avoid uploading it to Git or public storage.

## Challenge: repeatable catalog import

Prepare a tiny CSV with columns `title`, `author`, and `publishedYear`. Import it into a practice database, verify field types, add a unique key if the data supports one, export a sanitized sample, and write how the import avoids duplicate rows on a second run.

### Challenge solution outline

Use a small fictional CSV, inspect the import conversion behavior, and validate types with a query. Use a stable unique identifier such as a vetted ISBN if available. Choose an idempotent import/update strategy documented for the tool, or stage and reconcile records before inserting. Export only the fields needed and keep the output private. The exact command flags should match the installed Database Tools version.

## Chapter checklist

- [ ] I know the difference between BSON backup tools and JSON/CSV exchange tools.
- [ ] I test imports on a small disposable dataset first.
- [ ] I verify imported field types and duplicate behavior.
- [ ] I protect exports because they may contain sensitive data.

## Further reading

- [MongoDB Database Tools](https://www.mongodb.com/docs/database-tools/)
- [mongoimport](https://www.mongodb.com/docs/database-tools/mongoimport/)
- [mongoexport](https://www.mongodb.com/docs/database-tools/mongoexport/)
- [mongodump and mongorestore](https://www.mongodb.com/docs/database-tools/)
