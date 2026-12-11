# Chapter 33: Atlas Charts and Data Visualization

MongoDB Charts helps turn MongoDB data into visualizations and dashboards. A chart is useful when it answers a clear question, such as “How many orders were placed each week?” A dashboard groups related charts. Data access and sharing settings determine who can view the underlying data, so visualization design must include privacy and permissions.

## Learning goals

- Connect a Charts data source to an appropriate database.
- Choose a chart type that matches the question.
- Use filters and aggregation pipelines to shape data.
- Share or embed a dashboard without exposing sensitive information.

## Prepare chart-friendly data

Charts can use a collection or view from a MongoDB deployment. Data should include fields with useful types, such as dates, numbers, and categories. If dates are stored as inconsistent strings or amounts are mixed between text and numbers, chart aggregation becomes harder and less reliable. Validate and normalize data before creating a dashboard.

Example order document:

~~~json
{
  "createdAt": "2026-01-14T09:30:00Z",
  "category": "books",
  "total": 42.5,
  "status": "paid"
}
~~~

In a real collection, store date values as BSON Date rather than a string when the app needs date filtering and grouping. The sample string is shown only to make the timestamp visually understandable.

## Build a chart

1. Select the intended Atlas project and data source.
2. Choose a collection or view with appropriate access.
3. Pick a chart type that fits the data: a line for change over time, bar chart for category comparisons, or table for exact values.
4. Map fields to axes/series and add necessary filters.
5. Verify totals against a direct query or known sample.
6. Add a title and description that explain units and time range.

For example, to compare paid order totals by category, a bar chart can use category as a grouping dimension and total as a numeric measure. If data volume is large, filter to a relevant time range and consider a pre-aggregated view when appropriate.

## Dashboards and sharing

A dashboard can make related charts easier to explore. Give each dashboard a clear audience and purpose. Atlas Charts supports sharing and embedding options, which may require enabling access both for the data source and the individual chart/dashboard. Public or unauthenticated sharing can expose data to anyone who obtains the link or embed. Use it only for data approved for public viewing.

Prefer authenticated sharing or an approved embedding authentication flow for private data. Test as a user with the intended role. An embedded chart is not a replacement for application authorization; configure it so each viewer sees only permitted information.

## Exercises

1. Choose a chart type for monthly sales over a year and explain why.
2. Choose a chart type for comparing order counts across five product categories.
3. Identify two data-quality problems that can make a chart misleading.
4. Create a dashboard with a chart and a filter using sample data.
5. Why should unauthenticated external sharing be treated as public?

### Exercise answers

1. A line chart communicates change over time; use a date field and consistent time grouping.
2. A bar chart makes category comparisons clear; a table can accompany it when exact values matter.
3. Mixed units, incorrect field types, missing records, duplicate records, and unclear time zones can all distort results.
4. Use a disposable dataset, select the appropriate collection, create one chart, add a relevant filter, and verify against a direct query.
5. Anyone who can access the public link or page may be able to see the chart's data, depending on settings; do not use it for sensitive data.

## Challenge: create a privacy-aware sales dashboard

Build a dashboard for fictional sales data with monthly totals, order count by category, and a date filter. Verify one chart against a database aggregation. Decide whether the dashboard is internal or public and configure sharing accordingly.

### Challenge solution outline

Use BSON dates and numeric amounts, filter to a defined interval, and chart totals with clear currency/unit labels. Compare a month/category total with an aggregation or known test values. For internal data, restrict dashboard and source permissions and require authenticated access. Only enable public embedding if the dataset is intentionally non-sensitive and approved for public release.

## Chapter checklist

- [ ] I choose a chart based on the question and data type.
- [ ] I validate a visualization against source data.
- [ ] I label units, time ranges, and filters clearly.
- [ ] I review data-source and external-sharing permissions before publishing.

## Further reading

- [MongoDB Charts documentation](https://www.mongodb.com/docs/charts/)
- [Charts data sources](https://www.mongodb.com/docs/charts/data-sources/)
- [Embed charts and dashboards](https://www.mongodb.com/docs/charts/embed-charts-and-dashboards/)
- [Dashboard permissions and sharing](https://www.mongodb.com/docs/charts/dashboards/dashboard-access/dashboard-permissions/)
