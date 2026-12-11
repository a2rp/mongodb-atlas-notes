# Chapter 01: MongoDB Atlas and Cloud Databases

MongoDB Atlas is MongoDB's managed cloud database platform. Instead of installing and operating every database server yourself, you create a database deployment in Atlas and connect your application to it. Atlas can handle many infrastructure tasks, but you still choose how data is modeled, who can connect, what access they receive, and how the application behaves.

## What you will learn

- What a database deployment does for an application.
- How Atlas differs from installing MongoDB on your own computer.
- The basic words: organization, project, deployment, database, collection, and document.
- Why cloud data needs both network access and database authentication.
- How to start learning safely with disposable sample data.

## A simple picture

Imagine a reading-list app. The app has a screen for entering a book. When a user saves it, the app sends a request to a server. The server uses a MongoDB driver to connect to MongoDB Atlas, writes a document, and returns a result to the app.

~~~text
Browser or mobile app
        |
        v
Application server and MongoDB driver
        |
        | encrypted database connection
        v
MongoDB Atlas deployment
        |
        +-- database: reading_list
              +-- collection: books
                    +-- document: { title: "Dune", author: "Frank Herbert" }
~~~

The app usually should connect from a trusted server environment. A public browser should not contain a database password. For a small local exercise you may connect a local script directly, but keep its credential out of source control and restrict network access.

## Atlas versus self-managed MongoDB

With a self-managed deployment, your team operates the hosts and is responsible for installation, upgrades, availability, monitoring, backups, and security configuration. With Atlas, MongoDB manages substantial underlying service infrastructure. You still manage your project, database users, network rules, data model, application credentials, data access policies, and many operational choices. Managed service does not mean responsibility-free service.

Atlas runs on supported cloud providers and regions. Available features and deployment options depend on provider, region, deployment type, project configuration, and current product offerings. Check the official documentation and pricing before creating anything intended for real use.

## Key terms

- **Organization:** a top-level Atlas container for people, projects, and organization-wide access.
- **Project:** a workspace for database deployments and related settings. A learning project keeps practice resources together.
- **Deployment:** a running MongoDB database environment in Atlas. The console may show different deployment types and names over time.
- **Database:** a named group of collections inside a MongoDB deployment.
- **Collection:** a group of related BSON documents, similar in purpose to a table in a relational database, though the data model is different.
- **Document:** a record made of fields and values, represented in a JSON-like form and stored as BSON.
- **Database user:** an identity used by an application or database client to authenticate to the database. It is separate from the account used to sign in to the Atlas website.
- **IP access list:** a network rule that determines which source addresses may attempt a connection. Passing this check does not authenticate the database user.

## A sample document

A book document could look like this:

~~~json
{
  "title": "Dune",
  "author": "Frank Herbert",
  "publishedYear": 1965,
  "genres": ["science fiction", "adventure"],
  "available": true
}
~~~

Each document can have fields that fit the kind of record it represents. MongoDB documents support nested objects and arrays, so related information can sometimes live together. That flexibility does not mean every document should be designed differently; a consistent data model makes applications easier to understand and query.

## First safe learning plan

1. Create a dedicated Atlas learning project.
2. Review the current plan and estimated cost before creating a deployment.
3. Choose a deployment suitable for practice and your account's available options.
4. Create a database user with only the access needed for the exercise.
5. Allow only a trusted development source address when practical.
6. Connect using a tool or driver, insert sample records, and verify the results.
7. Remove temporary resources and broad network rules when you finish.

Do not put credentials into a README, screenshot, chat, commit, or shared sample. If you accidentally expose a real password or key, rotate it; deleting the visible text alone does not invalidate it.

## Common misconceptions

- An Atlas login is not the same as a database login. They are separate identities.
- An IP rule is not a password. It only controls whether a network source may attempt a connection.
- A successful connection does not mean the user has safe permissions. Use least privilege.
- A sample deployment may have different limits, features, or charges than another type. Read current terms before use.
- A managed database still needs backups, monitoring, access reviews, and recovery planning suited to your application.

## Exercises

1. In your own words, describe the path from an app button to an Atlas document.
2. Label the organization, project, deployment, database, collection, and document in a pretend reading-list system.
3. Explain why an Atlas website account and a database user should be treated as different identities.
4. Name two responsibilities Atlas may help operate and two responsibilities your application team still owns.
5. Write down three actions you would take before creating a practice deployment.

### Exercise answers

1. The UI asks the application to save; the application server validates the request and uses a database driver to send a protected request to Atlas; Atlas stores the document and returns a result.
2. Organization: the team or personal top-level container; project: Reading List; deployment: the running database environment; database: reading_list; collection: books; document: one book record.
3. The Atlas identity manages cloud resources, while the database identity is used to access database data. Separating them supports safer, narrower access and different lifecycle controls.
4. Atlas can manage underlying infrastructure operations such as provisioning or service monitoring depending on the deployment. The customer still owns data design, application security, database permissions, and network policy choices.
5. Check the currently available deployment and pricing, choose a dedicated practice project, and decide which trusted source address and database-user permissions are needed.

## Challenge: map a small application

Plan an Atlas-backed recipe app without creating a deployment. Draw the connection path, name one database and two collections, write one sample recipe document, and list which credentials must remain private. Explain which component validates a recipe before storing it.

### Challenge solution example

~~~text
Mobile/web client -> application API -> MongoDB driver -> Atlas deployment
Database: recipe_app
Collections: recipes, users
Private items: database password, Atlas API key, signing key
Validation: application API checks required recipe title and valid ingredient structure
~~~

A possible recipe record is:

~~~json
{
  "title": "Lentil soup",
  "servings": 4,
  "ingredients": [
    { "name": "lentils", "quantity": "1 cup" },
    { "name": "water", "quantity": "4 cups" }
  ]
}
~~~

This is one starting model, not a universal design. The best shape depends on how the application searches, updates, and shares recipe data.

## Chapter checklist

- [ ] I can describe how an application reaches an Atlas deployment.
- [ ] I understand the difference between Atlas accounts and database users.
- [ ] I know that network access and authentication are separate checks.
- [ ] I will check current costs and remove temporary learning resources.
- [ ] I can identify which secrets must never be committed.

## Further reading

- [MongoDB Atlas documentation](https://www.mongodb.com/docs/atlas/)
- [MongoDB deployment options](https://www.mongodb.com/docs/deployment/)
- [MongoDB Atlas shared responsibility model](https://www.mongodb.com/resources/products/fundamentals/shared-responsibility)
