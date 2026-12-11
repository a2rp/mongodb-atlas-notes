# Chapter 27: Node.js Driver and Application Integration

The official MongoDB Node.js driver lets a Node application connect to MongoDB and perform database operations. Atlas provides connection instructions, while the application supplies a secure URI, network access, and a database user with the required role.

## Learning goals

- Install the official Node.js driver.
- Read a connection URI from environment configuration.
- Connect, query, insert, and close the client safely.
- Avoid opening a new database client for every request.

## Prepare the project

Use a supported Node.js version and install the official `mongodb` package in your project:

~~~powershell
npm install mongodb
~~~

Use Atlas's current connection instructions to obtain the URI, then place it in a local environment variable or approved secret store. Do not paste a real URI into a committed source file or console transcript. A local `.env` file must be excluded from Git, and values in an example file must be placeholders only.

## Connect and read one document

This CommonJS example reads the URI from the environment and closes the connection even if a query fails:

~~~javascript
const { MongoClient } = require("mongodb");

async function main() {
  const uri = process.env.MONGODB_URI;
  if (!uri) {
    throw new Error("MONGODB_URI is not configured");
  }

  const client = new MongoClient(uri);
  try {
    await client.connect();
    const database = client.db("reading_list");
    const books = database.collection("books");

    const book = await books.findOne({ title: "Dune" });
    console.log(book ? book.title : "Book not found");
  } finally {
    await client.close();
  }
}

main().catch((error) => {
  console.error("Database operation failed");
  process.exitCode = 1;
});
~~~

The example intentionally does not print the connection string or full error details to a public log. In a real service, use structured logging with a correlation ID and safe error information. A long-running web app typically creates and reuses a client according to the framework's lifecycle instead of connecting and closing for each HTTP request.

## Insert and update examples

~~~javascript
const result = await books.insertOne({
  title: "Kindred",
  author: "Octavia E. Butler",
  available: true
});
console.log(result.insertedId);

const updateResult = await books.updateOne(
  { _id: result.insertedId },
  { $set: { available: false } }
);
console.log(updateResult.matchedCount, updateResult.modifiedCount);
~~~

Validate user input before writing. For example, reject a blank title in the application and consider a database validator for collection-wide consistency. Never construct raw database commands by concatenating untrusted strings.

## Find multiple records safely

~~~javascript
const cursor = books.find(
  { available: true },
  { projection: { title: 1, author: 1 } }
).sort({ title: 1 }).limit(20);

for await (const book of cursor) {
  console.log(book.title, book.author);
}
~~~

A cursor streams results rather than forcing every result into memory at once. Keep filters bounded and select only necessary fields for larger collections.

## Common errors

- Missing URI: configure the environment before starting the app.
- Timeout: inspect Atlas IP rules, firewall, DNS, and deployment readiness.
- Authentication error: verify the database user and auth settings without printing the secret.
- Permission error: grant the minimum role required for that database operation.
- Resource leak: reuse the client appropriately or close it in a `finally` block for a short script.

## Exercises

1. Install the driver and confirm it appears in the project's package metadata.
2. Run the read example with a sample book and without a configured URI.
3. Insert a fictional book, capture its inserted ID, and update it by that ID.
4. Return only the first ten available books sorted by title.
5. Explain why a web server should usually reuse a MongoClient rather than create one for every request.

### Exercise answers

1. `npm install mongodb` adds the dependency to the project manifest and lockfile.
2. With a valid setup, the sample prints the title or not-found message. Without the URI, startup fails with the explicit configuration error.
3. Use `insertOne`, then filter the update by the returned `insertedId` and check matched/modified counts.
4. Use `find({ available: true }, { projection: { title: 1 } }).sort({ title: 1 }).limit(10)` and iterate its cursor.
5. Client setup includes server discovery and connection pooling. Reuse supports efficient connection management and avoids unnecessary repeated setup.

## Challenge: build a safe book endpoint

Implement an API route that accepts a title, validates it, inserts a book, and returns a safe success response. Use one MongoClient for the app lifecycle, handle duplicate or network errors appropriately, and add tests for blank input and successful insertion.

### Challenge solution outline

Validate and normalize the title, use a database validator if appropriate, call `insertOne`, and return the inserted ID or resource location without exposing the URI. Reuse the client from dependency injection or an application service. Map expected validation failures to a client error, log a correlation ID for unexpected failures, and test with a disposable database or mocked repository.

## Chapter checklist

- [ ] I install the official Node.js driver in the project.
- [ ] I read secrets from configuration and do not log them.
- [ ] I close short-lived script connections and reuse clients in services.
- [ ] I use bounded queries and validate input.

## Further reading

- [MongoDB Node.js driver](https://www.mongodb.com/docs/drivers/node/current/)
- [Connect to MongoDB from Node.js](https://www.mongodb.com/docs/drivers/node/current/fundamentals/connection/)
- [Node.js driver CRUD](https://www.mongodb.com/docs/drivers/node/current/crud/)
