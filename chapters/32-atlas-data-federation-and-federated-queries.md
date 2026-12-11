# Chapter 32: Atlas Data Federation and Federated Queries

Atlas Data Federation provides a way to query supported data sources through a federated interface. It can create virtual databases and collections that map to data held in Atlas clusters, cloud object storage, online archives, or other currently supported sources. A virtual collection is a view over configured sources; it does not necessarily mean that all source data was copied into one database.

## Learning goals

- Explain a federated database instance and virtual collection.
- Identify supported-source and region constraints before configuring access.
- Run a simple query through a federated connection.
- Consider latency, data volume, permissions, and cost.

## Core ideas

A federated database instance contains virtual databases and collections. Its storage configuration maps those logical names to one or more data sources. Atlas routes supported queries to the mapped source and returns results through a MongoDB-compatible interface.

Data Federation can reduce the need to copy every source into one operational database for analysis. It is not a magic solution: the sources must be configured, credentials and permissions must be correct, and query capabilities/limits vary by source and feature. Large scans can be expensive or slow.

## Example virtual collection

Imagine a federated virtual collection named `metrics.hardware` that maps to hardware metric documents. A basic query might look like:

~~~javascript
db.getSiblingDB("metrics").hardware.find({
  serverType: "M60",
  storageUtilization: { $gt: 90 }
})
~~~

The names in the example are illustrative. You must configure the federated database instance's data stores and mappings before the query works. Use current Atlas documentation for the exact supported source, region, permissions, and configuration format.

## Plan access and query shape

Before connecting a source, determine who can read it, whether the source contains sensitive data, which region the federated instance uses, and whether cross-provider traffic has cost or policy implications. Use least privilege for cloud storage and database credentials. Avoid broad bucket permissions.

Push filters and projections early when supported to reduce work and data transfer. Test with small bounded queries before running broad aggregations. Verify whether a requested aggregation operator and data type are supported for the configured source.

## Exercises

1. What is a virtual collection?
2. Name three possible data source categories supported by Data Federation, after checking current documentation.
3. Why might a federated query be slower or costlier than expected?
4. Give one way to reduce unnecessary data transfer in a query.
5. What permission should a read-only analyst receive for the source data?

### Exercise answers

1. It is a logical collection mapped to data in one or more configured sources; it may not store a separate physical copy of every record.
2. Examples in current docs include Atlas collections, cloud object storage, online archives, and supported HTTP sources; verify the current support matrix.
3. The query may scan a large source, cross regions/providers, use unsupported pushdown, or incur source and service processing costs.
4. Apply selective filters and project only required fields, where supported by the source/query path.
5. A narrowly scoped read permission on the required bucket, collection, or federated resource—not broad write/admin rights.

## Challenge: analyze archived metrics

A team stores recent operational metrics in an Atlas collection and older files in object storage. Design a federated query to compare one server type across recent and archived data. Include source permissions, time filter, projection, result limit, and a cost/performance test plan.

### Challenge solution outline

Create a federated database instance using supported mappings for the Atlas collection and archive source. Grant read access only to the necessary database/collection and object prefix. Query one server type within a bounded time range, project timestamp and utilization fields, and limit results during testing. Compare returned values against a small known sample. Measure elapsed time and data processed; avoid unbounded scans and check cross-region/provider constraints before production use.

## Chapter checklist

- [ ] I understand virtual databases and collections.
- [ ] I verify supported source, region, and query limitations.
- [ ] I apply source-level least-privilege permissions.
- [ ] I filter and project data to control work and transfer.

## Further reading

- [Atlas Data Federation overview](https://www.mongodb.com/docs/atlas/data-federation/)
- [Data Federation key concepts](https://www.mongodb.com/docs/atlas/data-federation/adf-overview/key-concepts/)
- [Query a federated database](https://www.mongodb.com/docs/atlas/data-federation/query/query-federated-database/)
