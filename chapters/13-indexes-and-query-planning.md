# Chapter 13: Indexes and Query Planning

An index helps MongoDB find documents without scanning every document in a collection. Indexes can improve query and sort performance, but they take storage and add work to inserts, updates, and deletes. Create indexes for measured query patterns, not every field by default.

## Learning goals

- Explain what an index does.
- Create a single-field and compound index.
- Understand field order in a compound index.
- Review index tradeoffs and uniqueness.

## A single-field index

Suppose an application frequently looks up a book by ISBN. A single-field index can support that query:

~~~javascript
db.books.createIndex({ isbn: 1 })
~~~

The value `1` means ascending order; `-1` means descending. For an equality lookup the direction often does not change the basic lookup behavior, but order matters for compound index sort support.

If each book must have a unique ISBN, a unique index can enforce that rule:

~~~javascript
db.books.createIndex({ isbn: 1 }, { unique: true })
~~~

Before creating a unique index on existing data, find and resolve duplicate or missing values as required. Index creation can fail if current documents violate the constraint.

## Compound indexes

An application may query books by author and sort by publication year. A compound index can support the pattern:

~~~javascript
db.books.createIndex({ author: 1, publishedYear: -1 })
~~~

The order of fields matters. A compound index generally supports queries on its leading field or a prefix of its fields more directly than queries that use only later fields. Design the order around equality filters, sort order, and range conditions, then validate with actual query plans.

## Check a query plan

Use `explain` to inspect how a query is executed:

~~~javascript
db.books.find({ author: "Ursula K. Le Guin" }).explain("executionStats")
~~~

Look for evidence such as the winning plan, documents examined, keys examined, and returned count. A collection scan is not automatically a problem for a tiny collection, and an index scan is not automatically optimal. Compare the plan with realistic data and understand the query's purpose.

## Index costs and maintenance

Every index consumes disk and memory resources and must be maintained as data changes. Too many indexes can make writes slower and increase storage use. Remove unused indexes only after understanding their role and measuring workloads. Some index types, such as TTL, support specific behavior and have rules that differ from ordinary indexes; consult current docs before using them.

## Exercises

1. Create a single-field index on `author` in a practice collection.
2. Create a compound index for filtering by `author` and sorting by year descending.
3. Explain why an index on `{ author: 1, publishedYear: -1 }` may not serve a query filtering only on `publishedYear` equally well.
4. Run `explain("executionStats")` before and after creating an index; compare relevant plan details.
5. List two costs of adding indexes.

### Exercise answers

1. Run `db.books.createIndex({ author: 1 })`.
2. One candidate is `db.books.createIndex({ author: 1, publishedYear: -1 })`; validate against actual filter and sort pattern.
3. Compound indexes are ordered and are most directly useful for their leading field or a prefix. A query on only a later field may not use the index efficiently.
4. Compare winning plans, keys examined, documents examined, and elapsed time, while remembering small sample sizes can mislead.
5. Indexes use storage and add write/maintenance work; they also require planning and may increase memory pressure.

## Challenge: design and validate an index

Your app repeatedly queries orders by `customerId` and newest `createdAt`, then sometimes queries by `status` and date. Propose candidate indexes, explain which query each supports, and state what evidence you would gather before keeping them.

### Challenge solution outline

A candidate for customer history is `{ customerId: 1, createdAt: -1 }`. A separate candidate for status/date queries might be `{ status: 1, createdAt: -1 }`, depending on equality/range filters and sort. Test with realistic distribution and `explain("executionStats")`, measure reads and writes, and check whether existing indexes already support both patterns. Keep only indexes with a clear observed benefit.

## Chapter checklist

- [ ] I understand the read and write tradeoffs of indexes.
- [ ] I can create single-field and compound indexes.
- [ ] I consider the leading-field order in compound indexes.
- [ ] I use query plans and realistic workloads before deciding an index helps.

## Further reading

- [MongoDB indexes](https://www.mongodb.com/docs/manual/indexes/)
- [Compound indexes](https://www.mongodb.com/docs/manual/core/indexes/index-types/index-compound/)
- [Explain results](https://www.mongodb.com/docs/manual/reference/explain-results/)
