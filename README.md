# BabyTrackr
<p>
  <img src="https://img.shields.io/badge/Status-Active_Development-success?style=for-the-badge"/>
</p>

## Overview
BabyTrackr is an event-driven, time-series tracking system with near-real-time analytics.
It helps caregivers log, monitor, and analyze baby activities such as feeding, diaper changes, and sleep patterns in a structured, data-driven way.
The system provides visibility into daily, weekly, and monthly behavioral trends to support informed caregiving decisions.

## Application Preview

![Home Dashboard](assets/screenshots/home-dashboard.png)

### Demo

[Watch the application walkthrough](assets/demo/babytracker-demo.mov) (1 min 30 sec)

### Application Features

| Child Profiles                                           | Activity Log                                         |
|----------------------------------------------------------|------------------------------------------------------|
| ![Child Profiles](assets/screenshots/child-profiles.png) | ![Activity Log](assets/screenshots/activity-log.png) |

| Child Profile                                          | Log Event                                      |
|--------------------------------------------------------|------------------------------------------------|
| ![Child Profile](assets/screenshots/child-profile.png) | ![Log Event](assets/screenshots/log-event.png) |

### Analytics & Reporting

![Feeding Report](assets/screenshots/feeding-report.png)

| Sleep Report                                         | Diaper Report                                          |
|------------------------------------------------------|--------------------------------------------------------|
| ![Sleep Report](assets/screenshots/sleep-report.png) | ![Diaper Report](assets/screenshots/diaper-report.png) |

![Historical Report](assets/screenshots/historical-report.png)

### Mobile Experience

<img src="assets/screenshots/mobile-experience.png" alt="Mobile Experience" width="650"/>

*All application screenshots and demo recordings use synthetic data.*

## Motivation
BabyTrackr was inspired by my son and my experience as a first-time mother. I wanted to reduce the mental load of tracking daily activities and make it easier for caregivers to understand their child's routines.

## Problem Statement

Tracking infant routines is often fragmented and mentally demanding.

Caregivers struggle with:
- inconsistent tracking of daily activities
- lack of visibility into behavioral patterns
- cognitive overload from manual logging
- difficulty maintaining structured routines

This can lead to stress, missed events, and difficulty identifying patterns in behavior.
BabyTrackr aims to solve this through structured event tracking and near-real-time analytics.

## System Architecture

![System Architecture](assets/diagrams/baby-trackr-sys-design-flowchart.png)

### High Level Design

At a high level, the design of the system can be categorized into 3 separate flows:
Write, Process, and Read.

**Write**  
User → Client → API Service → Database + Kafka
- Users log baby events (feeding, sleep, diaper changes)
- API service handles CRUD operations
- Events are persisted and activity changes are published asynchronously to Kafka

**Process**  
Kafka → Analytics Service → Analytics Database
- Kafka streams events to the processing layer
- Analytics service consumes CREATE, UPDATE, and DELETE events
- Events are transformed into activity-specific data models
- Daily summaries are incrementally updated
- Results stored in analytics database

**Read**  
User → Dashboard → Reporting API → Analytics DB → Response
- Dashboard queries reporting API
- Reporting API retrieves daily summaries from the analytics database
- Data is aggregated based on the requested period and granularity for aggregated reports
- Users view activity summaries, historical data, and trends

---

## Implementation

### Backend
- Kotlin + Spring Boot REST APIs
- Event-driven architecture with Kafka
- Follows Clean Architecture principles

### Data Layer
- Operational PostgreSQL database for event storage
- Analytics PostgreSQL database for activity-specific records and aggregated time-series data

### Analytics Dashboard & Frontend
- Responsive web application built with React
- Child profile management
- Home dashboard with daily activity summaries and highlights
- Activity log with event creation, modification, and deletion
- Visualization of daily, weekly, monthly, and yearly activity trends
- Historical reports for feeding, sleep, and diaper events
- API-driven data rendering from backend reporting service
- Nivo charts, Tailwind CSS, and Flowbite React

### Observability (Planned)
- Prometheus for metrics
- Grafana for visualization

### Infrastructure
- Dockerized services
- Docker Compose for local development
- Separate PostgreSQL databases for operational and analytical data
- Production deployment (Planned)

## Technical Highlights
- Separation of transactional and analytical workloads
- Asynchronous processing of activity changes
- Incremental aggregation, including corrections to historical activity dates
- Dynamic reporting with validated period and granularity combinations

## Technical Documentation
- [System design](docs/system-design.md)
- [Analytics pipeline](docs/analytics-pipeline.md)
- [Reports RFC](docs/reporting-rfc.md)
- [Development roadmap](ROADMAP.md)

## Phase Roadmap

### Phase 1: Core Application & Analytics (Implemented)
- Child profile management
- Feeding, sleep, and diaper event tracking
- Event-driven analytics pipeline
- Activity dashboard and historical reporting
- Responsive user interface

### Phase 2: Authentication & Multi-User Support (Planned)
This phase transitions BabyTrackr into a secure multi-user system.
- User authentication and authorization
- Multi-user data isolation
- User profile management

### Production Readiness (Planned)
- Application monitoring and observability
- Database migration management
- Development and production environments
- Production deployment and beta testing

### Phase 3: AI-Powered Insights Engine (Planned)
This phase introduces intelligence on top of the event-driven data platform.
- Ask questions about baby activity data using natural language
- Retrieve relevant historical events using a RAG pipeline
- Generate contextual insights using LLMs grounded in real data
- Provide AI-generated summaries alongside existing dashboard analytics

Example:
- “How has my baby been sleeping this week?”
- “When was the last feeding today?”
- “Are there any patterns in nighttime wake-ups?”


---
## Goal
To build a real-time, event-driven analytics platform that evolves into an AI-assisted caregiving system, combining backend systems, data engineering, and applied AI.

The application is in active development. Phase 1 implementation is not a claim of production readiness or measured performance.
