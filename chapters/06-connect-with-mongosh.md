# Chapter 06: Connect with mongosh

`mongosh` is MongoDB's interactive shell. It lets you connect to a deployment, switch databases, inspect collections, and run MongoDB queries directly. It is useful for learning and administration, but commands run in the selected deployment, so check the target before changing data.

## Learning goals

- Install or locate `mongosh` using official instructions.
- Connect to Atlas with a database user and approved network access.
- Select a database and collection.
- Run basic read and write commands safely.

## Prepare a secure connection

You need an Atlas deployment, database user, and network rule permitting your current source. Install a current `mongosh` release from the official MongoDB download page. In Atlas, use the deployment's connection instructions and select the shell option if available.

A connection command may use a URI like this:

~~~powershell
mongosh "mongodb+srv://<cluster-host>/reading_list" --username <dbUser>
~~~

Replace placeholders with the values from Atlas; do not type a real password into a command that may be stored in shell history. The shell can prompt for a password when configured to do so. The exact command options may vary, so follow current mongosh documentation. Avoid copying credentials into screenshots, logs, or a Git repository.

## First commands

After connecting, inspect the current database and list available databases/collections:

~~~javascript
db
show dbs
show collections
~~~

Select a database by name. MongoDB may create the database when you first write data:

~~~javascript
use reading_list
~~~

Insert a sample document into a practice collection:

~~~javascript
db.books.insertOne({
  title: "Dune",
  author: "Frank Herbert",
  publishedYear: 1965,
  available: true
})
~~~

Read it back:

~~~javascript
db.books.find({ available: true })
~~~

The shell uses a JavaScript-like query language. It is not the same thing as executing arbitrary JavaScript inside Atlas server-side code. Use documented MongoDB shell commands and query operators.

## Update and delete carefully

An update filter selects the document; the update operator changes a field:

~~~javascript
db.books.updateOne(
  { title: "Dune" },
  { $set: { available: false } }
)
~~~

Delete only a known sample document:

~~~javascript
db.books.deleteOne({ title: "Dune" })
~~~

Before broad updates or deletes, run the same filter with `find` and confirm the count and exact records. A missing or overly broad filter can affect more data than intended.

## Common problems

- `mongosh` command not found: install it or correct PATH, then open a new terminal.
- Timeout: check network allowlist, firewall, DNS, and deployment status.
- Authentication failure: check the database username and authentication settings.
- Command uses wrong database: inspect `db` and use the intended database before running mutations.
- Password appeared in shell history: rotate it and remove any exposed copy; do not rely only on editing history.

## Exercises

1. Connect to a practice deployment and run `db` and `show collections`.
2. Switch to a practice database and insert two fake books.
3. Find all books where `available` is true.
4. Update one fake book using `$set`, then read it again.
5. Before deleting a sample, run a find query that shows exactly the target record.

### Exercise answers

1. `db` shows the active database context and `show collections` lists collections accessible in that database.
2. Use `use reading_list`, then call `insertOne` or `insertMany` with fictional data.
3. Run `db.books.find({ available: true })`.
4. Use `db.books.updateOne({ title: "Dune" }, { $set: { available: false } })`, then query by title to verify.
5. Run `db.books.find({ title: "Dune" })`, inspect the result, and only then delete the known practice document.

## Challenge: safe update workflow

In a practice collection, set `available` to false for one known document. Show the matching document before the update, run the update, then confirm the result and modified count. Explain what you would do differently before applying a bulk update in production.

### Challenge solution outline

Use a unique filter such as a known `_id`, preview with `find`, run `updateOne`, inspect the acknowledged and modified-count result, then query the same `_id` again. For production, test the filter on a read-only query, estimate affected records, review the change, take or verify a backup when appropriate, and use an approved deployment/change process.

## Chapter checklist

- [ ] I can connect using `mongosh` without exposing a password.
- [ ] I verify the selected database before changing data.
- [ ] I understand filters and update operators at a basic level.
- [ ] I preview records before destructive operations.

## Further reading

- [mongosh documentation](https://www.mongodb.com/docs/mongodb-shell/)
- [Connect to an Atlas deployment](https://www.mongodb.com/docs/atlas/connect-to-database-deployment/)
- [MongoDB CRUD operations](https://www.mongodb.com/docs/manual/crud/)
