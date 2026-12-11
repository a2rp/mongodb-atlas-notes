# Chapter 28: Python Driver and Application Integration

PyMongo is MongoDB's official synchronous Python driver. It provides MongoClient, database and collection handles, and operations for reading and writing documents. Use Atlas connection instructions to obtain settings, and provide credentials through a protected environment or secret store.

## Learning goals

- Install PyMongo in a virtual environment.
- Connect using a URI stored outside committed source.
- Read, insert, update, and close a short-lived script connection.
- Reuse the client appropriately in a long-running service.

## Install the driver

Create and activate a virtual environment, then install the current PyMongo package using Python's package installer. Keep the environment's dependency manifest and lock strategy appropriate for your project.

~~~powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install pymongo
~~~

On other operating systems, activation commands differ. Do not commit the virtual environment directory. Store `MONGODB_URI` in local environment configuration or an approved secret manager; use a placeholder in any example file.

## Connect and read

~~~python
import os
from pymongo import MongoClient

uri = os.environ.get("MONGODB_URI")
if not uri:
    raise RuntimeError("MONGODB_URI is not configured")

client = MongoClient(uri, serverSelectionTimeoutMS=5000)
try:
    database = client["reading_list"]
    books = database["books"]

    # A ping checks connectivity and authentication without printing secrets.
    client.admin.command("ping")
    book = books.find_one({"title": "Dune"})
    print(book["title"] if book else "Book not found")
finally:
    client.close()
~~~

A short script closes the client in `finally`. A web service generally creates one `MongoClient` for the application process and reuses it; closing it per request would discard connection pooling benefits. Use the framework's startup/shutdown lifecycle.

## Insert and update

~~~python
result = books.insert_one({
    "title": "Kindred",
    "author": "Octavia E. Butler",
    "available": True,
})

update_result = books.update_one(
    {"_id": result.inserted_id},
    {"$set": {"available": False}},
)
print(update_result.matched_count, update_result.modified_count)
~~~

Validate user input before inserting. Use document validation and unique indexes where appropriate. Never create filters by directly interpolating untrusted input into raw query strings.

## Read bounded results

~~~python
cursor = (
    books.find(
        {"available": True},
        {"title": 1, "author": 1},
    )
    .sort("title", 1)
    .limit(20)
)

for book in cursor:
    print(book.get("title"), book.get("author"))
~~~

MongoDB automatically returns `_id` unless the projection excludes it. Cursors can be iterated gradually. Select only fields and results needed by the application.

## Common problems

- Package installed globally but not in the active environment: activate the project virtual environment.
- `MONGODB_URI` missing: configure it in the shell or run environment.
- Server selection timeout: check network access, DNS, firewall, and deployment status.
- Authentication failure: verify database credentials and auth settings without printing the URI.
- Unexpected memory use: avoid converting an unbounded cursor to a list.

## Exercises

1. Install PyMongo in a virtual environment and record its version.
2. Run the example without `MONGODB_URI`; explain the result.
3. Insert one fake book and update it by the returned `_id`.
4. Query the first five available books sorted by title.
5. Explain why one MongoClient should normally be reused in a service process.

### Exercise answers

1. Activate the environment and use `python -m pip show pymongo` to inspect installed metadata.
2. The program stops with the explicit configuration error before attempting a network connection.
3. Use `insert_one`, then pass `result.inserted_id` in the update filter and inspect matched/modified counts.
4. Use `books.find({"available": True}, {"title": 1}).sort("title", 1).limit(5)`.
5. The client maintains discovery and connection pools; reusing it avoids repeated connection setup and supports efficient concurrency.

## Challenge: small catalog service

Write a function that adds a book after validating title and author, then returns a safe representation of the inserted record. Use dependency injection or a repository wrapper so you can test validation without connecting to Atlas. Add tests for missing title and valid input.

### Challenge solution outline

Trim and validate title/author, insert through a service or repository, then return selected fields and a string form of the inserted ID if needed. Keep the MongoClient outside the function and reuse it. Unit-test validation with a fake repository, then run a separate integration test against a disposable Atlas database using a protected URI. Never print the URI in test failures.

## Chapter checklist

- [ ] I use a virtual environment for Python dependencies.
- [ ] I keep the Atlas URI outside tracked source.
- [ ] I reuse MongoClient in a long-running app.
- [ ] I bound queries and avoid converting huge cursors to lists.

## Further reading

- [PyMongo documentation](https://www.mongodb.com/docs/languages/python/pymongo-driver/current/)
- [Connect PyMongo to Atlas](https://www.mongodb.com/docs/languages/python/pymongo-driver/current/connect/)
- [PyMongo CRUD operations](https://www.mongodb.com/docs/languages/python/pymongo-driver/current/crud/)
