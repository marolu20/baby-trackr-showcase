# Analytics Pipeline

## Goal
Maintain activity specific analytical records and daily summaries as events are created, updated, or deleted in the core application.

## Event Lifecycle

1. The core service maps the activity payload and manages the operational record.
2. The core service submits a Kafka message with an event ID, child ID, activity type, operation type, payload and timestamps. The event ID is the message key.
3. The analytics consumer receives the message and routes it by activity type.
4. The analytics service transforms the payload and applies the operation to the activity-specific record and daily summary.
5. The reporting API retrieves analytical data for the client.

For CREATE and UPDATE, the core service saves the record before submitting the message. For DELETE, it submits the message before deleting the record. Publication is asynchronous; database writes and Kafka publication are not one atomic operation.

## Data Model

| Activity | Analytical event table | Daily summary metrics |
| --- | --- | --- |
| Feeding | Feeding events | Count, total ounces |
| Sleep | Sleep events | Session count, total minutes |
| Diaper | Diaper events | Total changes, wet, solid and mixed counts |

Daily summaries are maintained per child and UTC calendar date.

## Incremental Aggregation

| Operation | Summary behavior |
| --- | --- |
| CREATE | Add the event's contribution and increment the count |
| UPDATE (same date) | Apply the difference in amount or duration, or adjust diaper category counts |
| UPDATE (different date) | Remove the previous contribution from the original date and add the corrected contribution to the new date |
| DELETE | Remove the existing event's contribution and decrement the count |

### Example — Feeding Correction

A daily summary contains five feedings totaling 20 ounces. One feeding is corrected from 4 ounces to 6 ounces.

- Difference: 6 − 4 = 2 ounces
- Updated total: 20 + 2 = 22 ounces
- Feeding count remains five.

If the feeding is moved to a different date, the original date loses one feeding and four ounces; the new date gains one feeding and six ounces.

## Reporting
Daily summaries support aggregated reports without scanning every original activity event for each chart request. Activity-specific records also support detailed daily reports and recent activity queries. See the [Reports RFC](reporting-rfc.md).

## Current Limitations
- Analytical data may lag behind operational data.
- End-to-end atomicity, duplicate handling, concurrency safety and recovery behavior require further validation.
- Calendar grouping currently uses UTC; household-local reporting boundaries are a future improvement.
- No throughput or latency benchmark is claimed.
