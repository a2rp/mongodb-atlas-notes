# Chapter 30: Atlas Search and Full-Text Search

Atlas Search provides search capabilities integrated with supported Atlas deployments. It uses search indexes and aggregation stages to find and score text matches. Search indexes are separate from ordinary MongoDB query indexes, and their availability/configuration depends on current Atlas support.

## Learning goals

- Distinguish Atlas Search from a basic equality query.
- Create a search index for text fields.
- Run a simple `$search` aggregation.
- Understand analyzers, mappings, scoring, and search-result validation.

## Search index basics

A search index describes which fields and types Atlas Search indexes and how text is analyzed. Dynamic mapping can index fields automatically for exploration, while static mappings provide more control. Static mappings can reduce unnecessary indexed fields and make behavior more predictable.

Create or manage a search index using Atlas's current interface or supported API. For a learning `books` collection, include the `title` field as a string. Index creation takes time; wait until the index is ready before testing queries. Names and UI fields may vary, so consult current Search documentation.

## Run a text search

The following aggregation searches the `title` field for a term and returns selected fields plus a search score:

~~~javascript
db.books.aggregate([
  {
    $search: {
      index: "default",
      text: {
        query: "dune",
        path: "title"
      }
    }
  },
  {
    $project: {
      title: 1,
      author: 1,
      score: { $meta: "searchScore" }
    }
  },
  { $limit: 10 }
])
~~~

The index name must match the index you created. Search is not always equivalent to exact string equality. Analyzers tokenize and normalize text; search behavior depends on the mapping and analyzer configuration. Test with examples that include case, punctuation, plural forms, and partial words.

## Search and ordinary queries

Use normal MongoDB filters for exact equality, ranges, and common indexed lookups. Use Atlas Search when the product needs text relevance, autocomplete, or supported search operators. A pipeline can combine search with later filtering stages, but filter placement and index support affect performance. Follow current docs for supported compound and filter operators.

Search scores are ranking signals, not truth or authorization. Always enforce access control in the application/database query. Do not let a search result expose records that the user is not allowed to see.

## Exercises

1. Explain why creating a Search index differs from creating a normal MongoDB index.
2. Create a Search index for the `title` field in a practice collection.
3. Run the sample search for a term present in one sample title.
4. Test case or punctuation differences and record the behavior.
5. Why should search score not be treated as a permission check?

### Exercise answers

1. Atlas Search uses a search index and search-specific operators/analyzers; ordinary indexes support MongoDB query planner operations such as equality, range, and sorting.
2. Use Atlas Search's current index editor or API and map `title` as a string; wait for index readiness.
3. Use an aggregation with `$search` and the matching index name, then project title/author and limit results.
4. Results depend on the analyzer and mapping. Adjust those settings based on expected product behavior.
5. Relevance ranks matching documents; authorization determines which documents a user may see and must be enforced separately.

## Challenge: ranked catalog search

Add title and author search to a practice catalog. Return the top five matches with title, author, and score. Test a no-match query, punctuation, and a phrase that appears only in the author. Explain which index mapping changes were needed.

### Challenge solution outline

Create a Search index that covers both title and author, query those fields using an appropriate multi-field path or compound search definition supported by the current docs, project safe fields and score, and limit to five. Confirm index readiness and examine results for edge cases. Keep a separate application authorization filter so search never returns restricted documents.

## Chapter checklist

- [ ] I know Search needs a Search index.
- [ ] I can use `$search` as an aggregation stage.
- [ ] I test analyzer behavior with realistic text.
- [ ] I keep authorization separate from relevance scoring.

## Further reading

- [Atlas Search documentation](https://www.mongodb.com/docs/atlas/atlas-search/)
- [Create a Search index](https://www.mongodb.com/docs/atlas/atlas-search/create-index/)
- [Text operator](https://www.mongodb.com/docs/atlas/atlas-search/text/)
- [Search query tutorials](https://www.mongodb.com/docs/atlas/atlas-search/tutorial/)
