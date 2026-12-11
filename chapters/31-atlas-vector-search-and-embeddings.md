# Chapter 31: Atlas Vector Search and Embeddings

Vector search retrieves items based on numerical representations of meaning or other learned features. A model converts text, images, or other inputs into an embedding: a list of numbers. Atlas Vector Search can index and query vectors alongside application data, subject to current deployment and feature requirements.

## Learning goals

- Explain embeddings and semantic similarity.
- Create a basic vector-search index conceptually.
- Query using `$vectorSearch` and understand the result limit.
- Keep embedding model, dimensions, and data handling consistent.

## What is an embedding?

An embedding is a vector produced by a model. Texts with related meanings may have vectors that are close under a chosen similarity measure. The vector itself is not a readable summary and does not guarantee that two documents are factually equivalent.

For real applications, use the same embedding model and compatible preprocessing for stored documents and user queries. The vector dimension in the index must match the model output. Changing the model may require regenerating vectors and rebuilding indexes.

## Store a vector

A document can store text and its vector together:

~~~json
{
  "title": "How to grow basil indoors",
  "category": "gardening",
  "embedding": [0.12, -0.08, 0.44]
}
~~~

The three-number vector above is only synthetic for illustrating shape. Real embedding models usually produce many dimensions; never invent vectors and expect meaningful semantic results.

## Vector Search index shape

A current-style Vector Search index definition has a `fields` array. The example below assumes a toy three-dimensional embedding and includes a category filter field; use the actual model's dimension and check current feature requirements.

~~~json
{
  "fields": [
    {
      "type": "vector",
      "path": "embedding",
      "numDimensions": 3,
      "similarity": "cosine"
    },
    {
      "type": "filter",
      "path": "category"
    }
  ]
}
~~~

Create the index through the current Atlas interface, supported driver, or API. Wait until its status indicates readiness. Index JSON syntax and supported field types may evolve; verify before using it in production.

## Run a vector query

~~~javascript
db.articles.aggregate([
  {
    $vectorSearch: {
      index: "articles_vector_index",
      path: "embedding",
      queryVector: [0.12, -0.08, 0.44],
      numCandidates: 50,
      limit: 5
    }
  },
  {
    $project: {
      title: 1,
      category: 1,
      score: { $meta: "vectorSearchScore" }
    }
  }
])
~~~

The query vector must be generated with the same compatible model and have the dimensions expected by the index. `numCandidates` and `limit` affect search work and result count; tune them using accuracy and latency measurements. The sample query vector is synthetic and will not produce useful semantic search by itself.

A pre-filter can restrict eligible documents, but the filter field must be configured appropriately in the vector index. Use current docs for exact syntax. Always apply user authorization separately; similarity score is not access control.

## Hybrid retrieval and responsible use

Vector search can be combined with keyword search, metadata filters, or application ranking. Measure whether the combination improves the actual task. Evaluate retrieval quality with a representative test set and human review. Avoid sending private text to an embedding service unless its data handling is approved.

## Exercises

1. Explain what an embedding represents and why it is not a human-readable answer.
2. Why must the query vector use a compatible model and dimension?
3. Create a practice index definition for a vector field named `embedding` and a filter field named `category`.
4. What do `numCandidates` and `limit` broadly control?
5. Why must authorization not depend on vector similarity score?

### Exercise answers

1. It is a model-generated numeric representation used for similarity calculations; it does not itself prove factual meaning.
2. The index expects a fixed vector shape and model space. Incompatible dimensions or model spaces make results invalid or meaningless.
3. Use a vector field with its path, dimension count, and similarity, plus a filter field mapping for category.
4. `numCandidates` controls how many potential neighbors are considered for approximate retrieval; `limit` controls how many results are returned.
5. A high similarity score says a record is close to a query vector, not that the requester has permission to view it.

## Challenge: semantic help search

Design a help-center search that stores article text, category, and vectors. Users can ask a natural-language question and receive the top three relevant articles. Include model/version, privacy, authorization, result-quality, and fallback checks.

### Challenge solution outline

Choose an approved embedding model, store the model/version and vector dimensions alongside data or in deployment configuration, and generate query vectors consistently. Build a vector index and any needed metadata filter fields. Query top candidates, then apply authorization and any ranking rules before returning snippets. Test with labeled questions, include no-match and outdated-content cases, protect private text sent for embedding, and fall back to ordinary keyword search or a helpful no-result response.

## Chapter checklist

- [ ] I can explain vectors and embeddings at a high level.
- [ ] I match the index dimensions and query embedding model.
- [ ] I understand that synthetic sample vectors are not semantic data.
- [ ] I evaluate search quality and enforce authorization separately.

## Further reading

- [MongoDB Vector Search](https://www.mongodb.com/docs/atlas/atlas-vector-search/)
- [Index fields for Vector Search](https://www.mongodb.com/docs/vector-search/indexes/vector-search-type/)
- [$vectorSearch aggregation stage](https://www.mongodb.com/docs/manual/reference/operator/aggregation/vectorsearch/)
