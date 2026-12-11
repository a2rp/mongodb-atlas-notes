# Chapter 10: Data Explorer, CRUD, and Document Basics

CRUD is the short name for Create, Read, Update, and Delete. These are the basic operations an application performs on documents. Atlas Data Explorer provides a browser interface to inspect and work with collections; `mongosh` and application drivers can perform the same kinds of operations through their own interfaces.

## Learning goals

- Create a database and collection through a first write.
- Insert documents and understand the generated `_id` field.
- Find documents with filters and projections.
- Update or delete specific practice records safely.

## Create documents

MongoDB stores BSON documents. A document is written using JSON-like syntax, while BSON supports additional types beyond plain JSON. MongoDB adds an `_id` value when one is not supplied; this identifier is unique within the collection.

In `mongosh`, insert one fictional book:

~~~javascript
db.books.insertOne({
  title: "A Wizard of Earthsea",
  author: "Ursula K. Le Guin",
  publishedYear: 1968,
  genres: ["fantasy"],
  available: true
})
~~~

Insert multiple samples:

~~~javascript
db.books.insertMany([
  { title: "Dune", author: "Frank Herbert", publishedYear: 1965, available: true },
  { title: "Kindred", author: "Octavia E. Butler", publishedYear: 1979, available: false }
])
~~~

Use only fictional or disposable practice data while learning. In Atlas Data Explorer, choose the intended database and collection before using the insert control.

## Read documents

Find all records:

~~~javascript
db.books.find()
~~~

Filter for available books:

~~~javascript
db.books.find({ available: true })
~~~

Find books published after 1970 and return only selected fields:

~~~javascript
db.books.find(
  { publishedYear: { $gt: 1970 } },
  { title: 1, author: 1, _id: 0 }
)
~~~

A filter chooses documents; a projection chooses fields. For a large collection, avoid loading every document into an application at once. Add sort and limit or use pagination.

## Update documents

Use an operator such as `$set` to modify a field without replacing the whole document:

~~~javascript
db.books.updateOne(
  { title: "Dune" },
  { $set: { available: false } }
)
~~~

`updateOne` changes at most one matching document. Check the matched and modified counts. Use a unique key such as `_id` when you need to target exactly one record. `replaceOne` replaces the document body and can remove fields you intended to keep, so understand its behavior first.

## Delete documents

Preview the filter before deleting:

~~~javascript
db.books.find({ title: "Kindred" })
~~~

Then delete a known practice record:

~~~javascript
db.books.deleteOne({ title: "Kindred" })
~~~

A delete operation is generally irreversible without a backup or another copy. In a real system, use an approved data-change process and confirm scope before destructive actions.

## Data Explorer workflow

1. Open the intended project and deployment.
2. Open Data Explorer and select the database and collection.
3. Inspect sample documents and field types.
4. Use a filter to find a small set of records.
5. Preview before updating or deleting.
6. Re-query after the change to verify the result.

Console labels may vary. If you cannot identify the selected database and collection, pause before mutating data.

## Exercises

1. Insert two fictional book documents into a practice collection.
2. Find only books where `available` is true.
3. Find books with a `publishedYear` greater than 1970 and show only title.
4. Change one book's availability using `updateOne` and inspect its result counts.
5. Preview a deletion filter before deleting one sample document.

### Exercise answers

1. Use `insertMany` with two objects containing a title and an author; Atlas assigns `_id` values if omitted.
2. Use `db.books.find({ available: true })`.
3. Use `db.books.find({ publishedYear: { $gt: 1970 } }, { title: 1, _id: 0 })`.
4. Filter by a unique `_id` or unique sample title, update with `$set`, then check matched and modified counts and query again.
5. Run `find` with exactly the same filter, verify the returned practice record, then run `deleteOne` and confirm it no longer appears.

## Challenge: library inventory

Create a practice collection with at least four books. Include title, author, year, and a boolean `available` field. Write queries for available items, books after a chosen year, and a title-only projection. Update one book and delete one sample only after previewing it.

### Challenge solution example

~~~javascript
db.books.find({ available: true })
db.books.find({ publishedYear: { $gt: 1970 } }).sort({ publishedYear: 1 })
db.books.find({}, { title: 1, _id: 0 })
~~~

For a targeted update, first find the exact book and then use `updateOne` with its `_id`. Delete a record only after confirming the matching document. Your own sample titles and years can differ.

## Chapter checklist

- [ ] I can insert one or more documents.
- [ ] I understand filters versus projections.
- [ ] I use update operators for field-level changes.
- [ ] I preview destructive filters and verify the outcome.

## Further reading

- [MongoDB CRUD operations](https://www.mongodb.com/docs/manual/crud/)
- [Insert documents](https://www.mongodb.com/docs/manual/tutorial/insert-documents/)
- [Query documents](https://www.mongodb.com/docs/manual/tutorial/query-documents/)
- [Atlas Data Explorer](https://www.mongodb.com/docs/atlas/atlas-ui/)
