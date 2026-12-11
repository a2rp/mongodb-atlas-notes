# Chapter 12: Schema Validation and Data Quality

MongoDB's flexible document model lets records in a collection have different shapes. Flexibility is useful while an application evolves, but accidental inconsistencies can make software difficult to reason about. Schema validation can reject or warn about documents that do not follow expected rules.

## Learning goals

- Explain why validation is useful in a flexible document database.
- Add a basic JSON Schema validator to a practice collection.
- Understand required fields and BSON types.
- Test valid and invalid writes safely.

## Validation at a boundary

Validation can happen in the application, database, or both. Application validation gives users helpful feedback before a database write. Database validation protects the collection from writes that bypass one application path. Neither replaces access control or correct business rules.

A collection validator can require a title string and a boolean availability value. In mongosh, use the documented MongoDB JSON Schema form:

~~~javascript
db.createCollection("validatedBooks", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["title", "available"],
      properties: {
        title: {
          bsonType: "string",
          description: "A non-empty book title is required"
        },
        available: {
          bsonType: "bool"
        },
        publishedYear: {
          bsonType: ["int", "long", "double"]
        }
      }
    }
  },
  validationAction: "error"
})
~~~

This example checks field presence and broad types. It does not necessarily enforce a non-empty title simply because the description says so. Add an appropriate supported schema condition or validate the business rule in application code. Check current MongoDB JSON Schema support before relying on a particular keyword.

Insert a valid document:

~~~javascript
db.validatedBooks.insertOne({ title: "Dune", available: true })
~~~

Try an invalid document in a disposable collection:

~~~javascript
db.validatedBooks.insertOne({ title: 42, available: "yes" })
~~~

With error validation, the invalid write should be rejected. Exact error wording can differ by server version and driver.

## Validation levels and actions

MongoDB supports validation levels and actions for controlling how rules apply to inserts and updates. `strict` generally applies validation to all inserts and updates; `moderate` has different behavior for existing invalid documents. `error` rejects invalid writes, while `warn` records a warning but allows them. Review the current server manual before changing these settings. In production, changing a validator can affect existing write paths, so test compatibility first.

## Evolving a schema

When a field becomes required, existing documents may not satisfy the new rule. A safe rollout can be staged: inspect current data, update the application to write the new shape, backfill old records, then tighten the database validator. For a high-traffic system, coordinate deployment order and monitor rejected writes.

## Exercises

1. Add a validator requiring `title` as a string and `available` as a boolean.
2. Insert one valid document and one with a number for `title`; compare results.
3. Explain the difference between validation in application code and database validation.
4. Why should you inspect existing records before making a required field mandatory?
5. Propose a safe rollout for adding a required `category` field to an existing collection.

### Exercise answers

1. Use `$jsonSchema` with `bsonType: "object"`, a `required` array, and property definitions.
2. The valid record should be accepted; the type-mismatched record should be rejected when `validationAction` is `error`.
3. Application validation can return friendly domain errors; database validation guards writes from different clients and code paths. Using both can provide defense in depth.
4. Existing records may fail validation or later updates, and the application may rely on older data shapes.
5. First deploy code that can read old and new records and writes `category`; backfill existing records; verify completion; then add the required validator and monitor writes.

## Challenge: enforce a course collection

Create a `courses` collection that requires string `title`, non-negative numeric `durationMinutes`, and an array of string `topics`. Test a valid course and at least three invalid documents. Write down the validation error behavior you observe.

### Challenge solution example

~~~javascript
db.createCollection("courses", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["title", "durationMinutes", "topics"],
      properties: {
        title: { bsonType: "string" },
        durationMinutes: { bsonType: ["int", "long", "double"], minimum: 0 },
        topics: { bsonType: "array", items: { bsonType: "string" } }
      }
    }
  },
  validationAction: "error"
})
~~~

A valid example is `{ title: "Atlas basics", durationMinutes: 30, topics: ["documents", "queries"] }`. Invalid examples include a missing title, a negative duration, or a numeric value in `topics`. Verify keyword support in the current MongoDB manual before using the rule in production.

## Chapter checklist

- [ ] I understand why schema validation complements application validation.
- [ ] I can require fields and BSON types.
- [ ] I test both accepted and rejected writes.
- [ ] I plan validator changes around existing documents and application versions.

## Further reading

- [Schema validation](https://www.mongodb.com/docs/manual/core/schema-validation/)
- [JSON Schema validation](https://www.mongodb.com/docs/manual/reference/operator/query/jsonSchema/)
- [Atlas data modeling](https://www.mongodb.com/docs/atlas/data-modeling/)
