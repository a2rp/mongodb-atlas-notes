# Chapter 05: Connect with MongoDB Compass

MongoDB Compass is a graphical desktop tool for exploring MongoDB databases, collections, documents, and queries. It is useful for learning because you can see the shape of documents while you practice. Compass is still a client: Atlas network rules and a database user's authentication determine whether the connection succeeds.

## Learning goals

- Install Compass from MongoDB's official source.
- Connect to an Atlas deployment without leaking credentials.
- Browse a database and collection.
- Insert and inspect sample documents safely.

## Prerequisites

You need an Atlas deployment that is ready, a database user with the necessary data permissions, and a network rule that allows your current trusted source. Create a dedicated practice user and do not reuse your Atlas website password. If no deployment is available, read the connection instructions without copying or sharing any secret URI.

## Connect from Compass

1. Install a current MongoDB Compass release from the official MongoDB download page.
2. In Atlas, select the intended project and deployment.
3. Open its connection flow and choose Compass if offered, or copy the standard driver URI format.
4. In Compass, paste the URI into the connection field. Treat it as secret if it contains a username or password.
5. Check that the hostname, authentication database, and database username are correct.
6. Connect and select the intended database and collection.

A URI commonly resembles this pattern:

~~~text
mongodb+srv://<dbUser>:<password>@<cluster-host>/<database>?retryWrites=true&w=majority
~~~

The placeholders are not literal values. Atlas may show additional options or a different recommended format; follow the current connection instructions. If credentials contain reserved characters, use the correct URI encoding or let the tool handle authentication fields. Never post a real URI in a public issue or commit.

## Browse data

After connecting, Compass shows accessible databases and collections. You can inspect documents, filter results, and run queries. Use a disposable database for practice. Before editing or deleting a document, confirm the database and collection name because the GUI action affects real stored data immediately.

Example filter for books with a publication year after 2000:

~~~json
{ "publishedYear": { "$gt": 2000 } }
~~~

Example projection that returns title and author but hides the MongoDB identifier:

~~~json
{ "title": 1, "author": 1, "_id": 0 }
~~~

Compass's query bar uses MongoDB query syntax. The exact UI controls can differ by version; check tooltips and current Compass docs.

## Common connection errors

- **IP not allowed:** add only the trusted development source address to the project's IP access list, then retry.
- **Authentication failed:** confirm you created a database user, not just an Atlas account; check username, password, and authentication settings.
- **Host or DNS error:** re-copy the current URI and confirm DNS/network access.
- **TLS or certificate error:** use supported current Compass and system certificate settings; do not disable certificate checks as a permanent workaround.
- **Connection times out:** check both the source IP rule and network/firewall path.

## Exercises

1. Install Compass from the official source and open the connection dialog.
2. Connect to a practice deployment and write down only the database and collection names, never the credentials.
3. Insert one fake book document and confirm it appears.
4. Filter for books where `available` is true.
5. Use the projection example to display only title and author.
6. Disconnect and explain how to clear a saved connection containing credentials.

### Exercise answers

1. Download Compass from MongoDB's official Compass page and follow the current installation instructions for your operating system.
2. Record safe resource names only. If a URI was copied, treat it as private and remove it from clipboard history where your system supports that.
3. Use a harmless sample title and verify its fields in the chosen practice collection.
4. Use `{ "available": true }` as the filter.
5. Use `{ "title": 1, "author": 1, "_id": 0 }` in the projection field.
6. Use Compass's saved-connection management to remove the entry and ensure you also rotate any credential that was exposed or stored insecurely.

## Challenge: build a tiny sample catalog

Create a practice database with a `books` collection containing three fake documents. Use Compass to filter available items, sort by title, and show only title plus author. Delete one fake record and verify the collection count changes.

### Challenge solution example

A filter can be `{ "available": true }`, a sort can be `{ "title": 1 }`, and a projection can be `{ "title": 1, "author": 1, "_id": 0 }`. Confirm the selected database and collection before deleting a sample. Do not use real personal or customer records for this exercise.

## Chapter checklist

- [ ] I understand Compass is a client, not the Atlas database itself.
- [ ] I know the difference between Atlas login and database-user authentication.
- [ ] I can browse, filter, project, and sort sample documents.
- [ ] I keep connection strings and credentials private.

## Further reading

- [MongoDB Compass documentation](https://www.mongodb.com/docs/compass/current/)
- [Connect Compass to Atlas](https://www.mongodb.com/docs/compass/current/connect/)
- [Atlas connect to a deployment](https://www.mongodb.com/docs/atlas/connect-to-database-deployment/)
