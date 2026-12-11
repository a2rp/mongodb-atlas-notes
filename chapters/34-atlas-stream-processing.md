# Chapter 34: Atlas Stream Processing

Atlas Stream Processing is designed for continuously arriving event data. A stream processor reads from a configured source, applies an aggregation pipeline, and can write results to a supported sink. It is different from running a one-time query over documents already stored in a collection.

## Learning goals

- Describe a streaming source, processor, window, and sink.
- Understand event-time aggregation at a high level.
- Read a small tumbling-window pipeline.
- Plan for late events, failures, permissions, and cost.

## Stream processing concepts

A **source** emits records, such as messages from a supported streaming platform or changes from a MongoDB change stream. A **processor** applies filtering, transformation, grouping, or window logic. A **sink** receives results, often another collection or supported destination.

A window groups events over time. A tumbling window divides time into consecutive non-overlapping intervals. A hopping window uses overlapping intervals. A session window groups events separated by periods of activity. The appropriate window depends on the question the application is answering.

## Example: summarize sensor readings

This illustrative processor reads sensor messages, groups them in 10-second tumbling windows by sensor, calculates average temperature, and writes results to an Atlas collection. First configure the source and sink connections in a stream-processing workspace. Replace names and field paths with your own schema, then check current documentation for supported source options and required settings.

~~~json
{
  "name": "sensorSummary",
  "pipeline": [
    {
      "$source": {
        "connectionName": "sensorSource",
        "topic": "readings"
      }
    },
    {
      "$tumblingWindow": {
        "interval": { "size": 10, "unit": "second" },
        "pipeline": [
          {
            "$group": {
              "_id": {
                "sensorId": "$sensorId",
                "windowStart": { "$meta": "stream.window.start" }
              },
              "averageTemperature": { "$avg": "$temperature" }
            }
          }
        ]
      }
    },
    {
      "$merge": {
        "into": {
          "connectionName": "atlasSink",
          "db": "telemetry",
          "coll": "sensor_summaries"
        }
      }
    }
  ]
}
~~~

This example assumes incoming messages have numeric `temperature` and a `sensorId`. It is a learning template, not a production-ready configuration. Authentication, timestamp handling, late events, error routing, and output idempotency need deliberate design.

## Event time and late messages

Events can arrive late or out of order. Decide whether the window uses event timestamps or processing time and what to do with late records. A late event can change a previously calculated window or be routed to a dead-letter destination, depending on pipeline configuration and current feature behavior. Test delayed messages rather than assuming the stream arrives perfectly ordered.

## Operate safely

Start with a sample source and bounded test stream. Monitor processor status and per-stage statistics where available. Check throughput, lag, failed records, window behavior, and sink write load. Define how to restart or resume after a failure and whether output writes are safe to repeat. Stream processing can consume ongoing resources; review current tier limits and pricing.

## Exercises

1. Identify source, processor, window, and sink in the JSON example.
2. What is one difference between a tumbling window and a hopping window?
3. Why should event timestamps and late-arriving records be considered?
4. Name three metrics or behaviors to monitor after starting a processor.
5. Why should a stream pipeline be tested with duplicate or delayed messages?

### Exercise answers

1. `$source` reads messages, `$tumblingWindow` groups them, `$group` calculates the average, and `$merge` writes results to Atlas.
2. Tumbling windows are consecutive and non-overlapping; hopping windows overlap according to their interval/advance settings.
3. Events may arrive out of order, changing which time period they belong to and whether a prior summary must be revised.
4. Processor state, input throughput/lag, errors, stage utilization, window output, and sink write load are useful signals.
5. Retries or delayed delivery can otherwise create duplicate summaries, missed events, or incorrect aggregates.

## Challenge: real-time service alerting

Design a processor that summarizes fictional service response times by service name every minute. Define the source schema, window, average and maximum metrics, sink collection, late-event policy, and a validation test with known sample data.

### Challenge solution outline

Use a supported source that emits `service`, `timestamp`, and numeric `durationMs`. Configure a one-minute window based on the intended event-time field, group by service and window start, calculate average and maximum duration, then merge into a summary collection. Define how late events are handled, whether summaries are upserted or append-only, and how retries avoid duplicates. Test with a small known sequence including one delayed event, then compare expected aggregates.

## Chapter checklist

- [ ] I can identify source, processor, window, and sink.
- [ ] I understand the chosen time basis and late-event policy.
- [ ] I test retries, errors, and output behavior with sample events.
- [ ] I check capacity, monitoring, and ongoing costs.

## Further reading

- [Atlas Stream Processing documentation](https://www.mongodb.com/docs/atlas/atlas-stream-processing/)
- [Stream Processing quickstart](https://www.mongodb.com/docs/atlas/atlas-stream-processing/quickstart/)
- [Stream processor windows](https://www.mongodb.com/docs/atlas/atlas-stream-processing/windows/)
- [Tumbling window stage](https://www.mongodb.com/docs/atlas/atlas-stream-processing/sp-agg-tumbling/)
