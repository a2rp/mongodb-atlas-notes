# Chapter 29: .NET and Java Driver Workflows

MongoDB provides supported drivers for both .NET/C# and Java. Each driver maps language types and application lifecycle to MongoDB operations. Use the current driver documentation for compatible package versions, connection settings, and asynchronous APIs.

## Learning goals

- Add the .NET or Java driver to a project.
- Read an Atlas URI from secure configuration.
- Connect, query, insert, and update sample data.
- Reuse a client according to the application's lifecycle.

## .NET driver

Add the official MongoDB .NET/C# driver package using the current NuGet instructions. Read the connection URI from an environment variable or secret provider. This short illustrative console example uses `BsonDocument` to avoid needing a model class:

~~~csharp
using MongoDB.Bson;
using MongoDB.Driver;

var uri = Environment.GetEnvironmentVariable("MONGODB_URI");
if (string.IsNullOrWhiteSpace(uri))
    throw new InvalidOperationException("MONGODB_URI is not configured");

var client = new MongoClient(uri);
var database = client.GetDatabase("reading_list");
var books = database.GetCollection<BsonDocument>("books");

var filter = Builders<BsonDocument>.Filter.Eq("title", "Dune");
var book = await books.Find(filter).FirstOrDefaultAsync();
Console.WriteLine(book is null ? "Book not found" : book["title"]);
~~~

In a long-running app, create and reuse the client through the application's dependency injection/lifecycle. Do not make a new client for each request. Use typed models when they improve clarity, and validate input before database writes.

## Java driver

Add the official MongoDB Java sync driver using the current Maven or Gradle instructions. The example uses environment configuration and a try-with-resources block for a short-lived command-line app:

~~~java
import com.mongodb.client.MongoClient;
import com.mongodb.client.MongoClients;
import com.mongodb.client.MongoCollection;
import com.mongodb.client.MongoDatabase;
import org.bson.Document;

String uri = System.getenv("MONGODB_URI");
if (uri == null || uri.isBlank()) {
    throw new IllegalStateException("MONGODB_URI is not configured");
}

try (MongoClient client = MongoClients.create(uri)) {
    MongoDatabase database = client.getDatabase("reading_list");
    MongoCollection<Document> books = database.getCollection("books");
    Document book = books.find(new Document("title", "Dune")).first();
    System.out.println(book == null ? "Book not found" : book.getString("title"));
}
~~~

For a server application, create the client once and close it during application shutdown rather than inside every request handler. The Java driver's synchronous and reactive APIs have different lifecycle patterns; follow the selected framework and current driver docs.

## Insert and update idea

Both drivers let you insert a document and update by its returned identifier. The core safety pattern is the same: validate values, target a known record, check operation results, and avoid logging credentials.

~~~text
validate title -> insert document -> retain inserted ID -> update by ID -> verify result
~~~

Use typed models or BSON documents consistently. Avoid accepting a client-provided raw database filter without validation and authorization.

## Exercises

1. In your selected language, add the driver package and read `MONGODB_URI` from the environment.
2. Query for a book by title and handle the not-found case.
3. Insert a fictional book and update its availability by inserted ID.
4. Explain when a short script should close its client and how a server should manage it.
5. Test the app with a missing URI and confirm the error does not reveal a secret.

### Exercise answers

1. Use current NuGet or Maven/Gradle instructions and configure the environment variable outside committed files.
2. Build a filter for the title, retrieve one document, and branch on a null/not-found result.
3. Use the driver's insert result to obtain the inserted identifier, then issue an update with that identifier in the filter.
4. A one-off script closes its client at the end; a server normally reuses a singleton/application-scoped client and closes it during shutdown.
5. The app should stop with a clear configuration message without printing the URI or password.

## Challenge: cross-language catalog example

Implement the same “find one available book by title” behavior in a C# console project and a Java console project. Use the same sample Atlas collection, select only the fields needed, and make both programs handle missing results and connection errors safely.

### Challenge solution outline

Use the official driver in each project, read the secret from the environment, filter by title and availability, and project title/author. Avoid printing full BSON documents if they may contain private fields. Catch/log errors safely and set nonzero exit status for unexpected failures. Use a shared disposable dataset, not production credentials.

## Chapter checklist

- [ ] I can add the official driver package in either .NET or Java.
- [ ] I read connection secrets from secure runtime configuration.
- [ ] I reuse long-lived clients in server applications.
- [ ] I validate input and handle missing documents and errors.

## Further reading

- [MongoDB .NET/C# driver](https://www.mongodb.com/docs/drivers/csharp/current/)
- [MongoDB Java driver](https://www.mongodb.com/docs/drivers/java/sync/current/)
- [Atlas connection guide](https://www.mongodb.com/docs/atlas/connect-to-database-deployment/)
