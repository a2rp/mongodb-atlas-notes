# Chapter 11: Document Modeling and Relationships

A MongoDB data model describes how an application stores and reads its information. Good modeling begins with the application's queries and update patterns, not by translating every relational table directly into a document. In a document database, related information can be embedded in one document or stored separately and linked by an identifier.

## Learning goals

- Decide when embedding may fit a relationship.
- Decide when referencing may fit better.
- Model one-to-one, one-to-many, and many-to-many relationships.
- Consider document growth, update patterns, and query needs.

## Start with application questions

Before designing collections, list the questions the app must answer:

- What data is displayed together on a common screen?
- Which records are frequently updated independently?
- Can a related list grow without a practical bound?
- Must multiple records change atomically together?
- How often does the application filter or sort by each field?

The model should support the common access patterns while keeping writes, reads, and maintenance understandable.

## Embedding related data

A recipe can embed a small, bounded ingredient list that is normally displayed with the recipe:

~~~json
{
  "title": "Lentil soup",
  "ingredients": [
    { "name": "lentils", "quantity": "1 cup" },
    { "name": "water", "quantity": "4 cups" }
  ]
}
~~~

Advantages include retrieving related information in one document and updating a document as one unit. Embedding works well when related data is bounded, belongs to the parent, and is commonly read together. It can be a poor fit for an array that grows forever or for data shared by many parents.

## Referencing related data

A post may refer to an author by identifier rather than copying the entire author profile into every post:

~~~json
{
  "title": "Atlas notes",
  "authorId": "user-42"
}
~~~

The application can fetch the author separately or use an aggregation lookup when needed. References can reduce duplicated profile data, but may require extra queries and more complex update coordination.

## One-to-many choices

For a blog with a few bounded comments that always appear with the post, embedding may be practical. For a large or unbounded discussion, store comments in their own collection with a `postId` reference. A single parent document should not grow without a bound merely because embedding is convenient at first.

For many-to-many relationships such as students and courses, common designs include arrays of IDs or a separate enrollment collection. Choose based on cardinality, query direction, update frequency, and the need to store relationship attributes such as enrollment date or grade.

## Avoid over-normalizing and over-embedding

Relational normalization reduces duplication. Document modeling often accepts deliberate duplication when it improves common reads and the duplicated value changes infrequently. However, duplicated data can become inconsistent if updates do not reach every copy. Conversely, embedding everything into one giant document can make updates and growth difficult.

There is no universal “embed everything” or “reference everything” rule. Measure representative queries and revisit the design as usage grows.

## Exercises

1. A shopping cart contains a small list of items shown together and changes frequently. Suggest whether embedding might fit and why.
2. A post may receive millions of comments over time. Should all comments remain in one array? Explain.
3. A user profile is displayed on many posts and changes rarely. Give one reason to reference it and one reason to copy a display-name snapshot.
4. Model students enrolling in courses where each enrollment has a date.
5. List five application queries you would gather before designing a library database.

### Exercise answers

1. Embedding line items in the cart can fit because the list is usually read with the cart and is relatively bounded for a typical cart; enforce reasonable limits.
2. An unbounded array creates document growth and update concerns. Store comments separately, linked to the post, and paginate them.
3. Reference the user to avoid duplicating a full profile. A copied display-name snapshot may preserve how the author appeared at posting time, if product requirements need that history.
4. A separate `enrollments` collection can contain `studentId`, `courseId`, and `enrolledAt`, with indexes supporting both query directions.
5. Examples: search books by title, list loans by member, find overdue loans, show a member's recent activity, and display available books by category.

## Challenge: design a reading-list schema

Design collections for users, books, and each user's saved books. A saved book has a date added and personal rating. Decide which values to embed and which to reference. Name two queries and the indexes you might later evaluate.

### Challenge solution example

Use `users`, `books`, and `savedBooks` collections. A saved record can store `userId`, `bookId`, `addedAt`, and `rating`, perhaps with a small snapshot of title/author if the UI needs historical display. A compound unique index on `{ userId: 1, bookId: 1 }` can prevent duplicate saves; another index on `{ userId: 1, addedAt: -1 }` can support recent saved books. Validate the workload before creating indexes, because every index uses storage and affects writes.

## Chapter checklist

- [ ] I choose a model based on application access patterns.
- [ ] I know tradeoffs between embedding and referencing.
- [ ] I avoid unbounded arrays and documents that grow without limits.
- [ ] I can explain the update and consistency tradeoff of duplicated data.

## Further reading

- [MongoDB data modeling](https://www.mongodb.com/docs/manual/data-modeling/)
- [Model relationships between documents](https://www.mongodb.com/docs/manual/applications/data-models-relationships/)
- [Embedding data](https://www.mongodb.com/docs/manual/data-modeling/embedding/)
- [Referencing data](https://www.mongodb.com/docs/manual/data-modeling/referencing/)
