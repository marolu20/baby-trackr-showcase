# BabyTrackr — System Design

## Overview
The system is designed to track feeding, sleep, and diaper events and provide historical reports without requiring users to sift through activity logs.

## High Level Design

| Component | Responsibility |
| --- | --- |
| React client | Child profiles, activity logging, dashboards and reports |
| Core service | REST APIs, activity CRUD and event publication |
| Operational database | Child profiles and original activity events |
| Kafka | Asynchronous communication of activity changes |
| Analytics service | Event transformation, daily aggregation and reporting APIs |
| Analytics database | Activity-specific records and daily summaries |

See the [architecture diagram](../README.md#system-architecture) for the Write, Process and Read flows.

## Design Decision 001 — Separation of Transactional and Analytical Workloads

### Design Decision
The system separates transactional and analytical workloads into two independent services, each with its own database.

### Reasoning
The core service is responsible for handling the day-to-day operations of the application, including the creation, retrieval, modification, and deletion of baby activity events. These operations represent the transactional workload (OLTP).

As the application grows, the volume of historical activity data will increase. Generating analytical reports directly from the transactional database could introduce additional load and resource contention, potentially affecting the performance of everyday application operations.

By separating these workloads, the core service can focus on processing incoming requests while the analytics service handles data transformation, aggregation, and reporting.

Another consideration is the potential for downstream consumers. In larger systems, analytical data may be accessed by data engineering teams, business intelligence tools, data marts, or other services. Separating these concerns provides greater flexibility as the system evolves.

### Implementation
BabyTrackr uses two PostgreSQL databases:
- Core database: Stores child profiles and operational activity events.
- Analytics database: Stores activity-specific records and precomputed daily summaries for reporting.

Apache Kafka is used to asynchronously communicate activity changes from the core service to the analytics service. The analytics database supports an analytical workload; it is not a dedicated OLAP engine.

### Trade-offs
- Eventual consistency between the core and analytics databases.
- Additional infrastructure and maintenance requirements.
- The need to handle message delivery failures, duplicate events, and data reconciliation.

## Design Decision 002 — Asynchronous Event Processing Using Kafka

### Design Decision
Apache Kafka is used to communicate activity changes between the core service and the analytics service rather than synchronous REST API calls.

### Reasoning
When selecting a communication mechanism between the two services, the primary considerations were reliability, availability, scalability, and maintenance overhead.

Using synchronous REST API calls would introduce a dependency on the availability of the analytics service whenever an activity event is created, updated, or deleted. Additional implementation would also be required to handle communication failures and retries.

Kafka allows the two services to communicate asynchronously. The core service can focus on handling incoming application requests, while the analytics service processes activity events independently.

Kafka also provides built-in capabilities for message retention, partitioning, producer retries, and consumer groups. These capabilities provide a foundation for handling an increase in incoming events as the application grows.

### Implementation
1. The core service constructs an event message containing the activity type, operation type, event identifier, timestamp, and payload.
2. The message is published to Kafka using the event identifier as the message key.
3. The analytics service consumes the message.
4. The message payload is transformed into an activity-specific data model.
5. The corresponding analytical records and daily summaries are updated.

### Trade-offs
Introducing Kafka requires additional infrastructure and configuration. The asynchronous nature of the communication also introduces eventual consistency between the operational and analytical databases.

Production readiness will require further consideration of message delivery failures, duplicate processing, consumer recovery, security, and monitoring. Kafka's capabilities are not guarantees of the current deployment.

## Related Documentation
- [Analytics pipeline](analytics-pipeline.md)
- [Reports RFC](reporting-rfc.md)
