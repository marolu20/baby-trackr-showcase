# BabyTrackr Reports RFC

> Original design proposal, retained for context. The implementation notes below distinguish the current behavior from the initial proposal. Performance requirements are targets, not measured results.

## Implementation notes

- The current reporting service uses repository date-range queries and Kotlin `groupBy` / `sumOf` aggregation, rather than the proposed dynamic SQL aggregation.
- The nine supported period/granularity combinations remain as designed. Aggregated reports generate missing buckets with zero values.
- Aggregated reports use calendar-to-date ranges in UTC; historical detail reports separately support rolling seven-day, month-to-date, and custom ranges.
- The frontend uses Nivo rather than the originally suggested Chart.js.
- Current aggregated responses contain `overall` and `buckets`; the original trend and average response sketches were proposals.

---

## Original proposal

## Problem

Currently, the application does not provide a visual representation of event patterns over a period of time. This prevents users from experiencing a holistic view of the child’s data from a visual perspective. 

## Goals

The goal of reporting is to have a visual representation of events over a period of time to make historical data easy to view and understand. Users should be able to see reports across feeding, sleeping and diaper events and easily be able to identify patterns and trends without needing to sift through logs. 

## Non Goals

Only feeding, sleeping and diaper events should be included. Other reports are not included in this initiative.

## Functional Requirements

### Backend

A new Controller and Service is implemented in the baby-analytics-service where data is read from the summary detail tables (daily_feed_summary, daily_sleep_summary, and daily_diaper summary). The summary tables are necessary because they provide data points that can be aggregated into daily, weekly, and monthly granularity.  Thus, the application can fulfill all necessary data points spanning several combinations of period durations and granularity outputs.

API endpoints (defined later) are exposed so the frontend client can call the service. The client passes two parameters: the period (length of time they want to go back in history) as well as the granularity (how each data point is grouped). Thus, these parameters are required to dynamically build the charts.

The backend controls what reports exist. The frontend controls how reports are displayed.

**Time Semantics**

The start of the week will be Monday

Day - Covers the current calendar day up to the current time

Week - Covers the calendar week leading up to the current day

Month - Covers the calendar month leading up to the current month to date

Year- Covers the calendar year to date 

The tradeoff: during the current period, the data is incomplete leading to unbalanced metrics. However, this can be noted in the chart that is taking the current metric as is.

**Chart Types**

Sleep Events

- Line, Bar, 

Feed Events 

- LIne, Bar

Diaper Events

- Donut, Cluster Bar 

Params

- period (day, week, month, year)
- granularity(day, week, month, year)

The backend queries the data. This can be done using a JpaSpecification to handle dynamic querying.

SELECT DATE_TRUNC(‘month’, date) ::date AS feed_totals, SUM(total_ounces)

FROM daily_feed_summary

WHERE date = {period}

AND baby_id = {babyId}

### Frontend

The frontend interacts with a javascript library (i.e. [chart.js](http://chart.js) or similar) to easily build dynamic charts for the backend to interpret.

Line Charts

- Y - Axis represents the event’s variable (feedingAmount, sleepDuration
  - Average Trend Line to represent the average amount over the specified duration
- X - Axis represents the period of time
  - This can be over week, month, year

ClusterBar

- Y - Axis represents the number of events occurring 
- X - axis represents the type of even (i.e diaper type)

Circle Graphs

- For non nominal types (diaper) a circle or donut graph to represent the comparison against types where each segment represents the type (i.e diaper type)

Filter Time Periods

- Users should be able to dynamically select time periods (daily, weekly, monthly, yearly (year to date) to view these charts against the selected time periods.

Possible Metrics Combinations

- Period: Day, Granularity: Hour VALID -> A day can display data 24 data point to represent the hours in a day UNSUPPORTED
- Period: Day, Granularity: Day VALID -> A single day can display the value of the metric via a kpi card SUPPORTED
- Period: Day, Granularity: Week INVALID -> Each day cannot display various week data points since a week is greater than a day
- Period: Day, Granularity: Month INVALID -> Each day cannot display various months data points since a month is greater than a day
- Period: Week, Granularity: Hour VALID -> A week can display data 7 days x 24 hours data point to represent the hours in a day per week, although it might be excessive, UNSUPPORTED
- Period: Week, Granularity: Day -> VALID -> A week can display a data points for each day of the week SUPPORTED
- Period: Week, Granularity: Week VALID -> A single week can display the aggregated data point value for as single week, however it would likely be a kpi card SUPPORTED
- Period: Week, Granularity: Month INVALID -> A week cannot be granularized to display a month’s of data points since a month is greater than a week
- Period: Month, Granularity: Hour VALID but not practical -> A month can display data points across each hour 30 days x 24, although it may be excessive UNSUPPORTED
- Period: Month, Granularity: Day VALID -> A month’s worth of data can be displayed across data points for each day since there can be 30-31 data points for each month, SUPPORTED
- Period: Month, Granularity: Week VALID but not practical -> A month’s worth of data can be displayed across data points for each week since there can be 4-5 data points for each month SUPPORTED
- Period: Month, Granularity: Month VALID -> A single month can display the aggregated data point value for as single month, however it would likely be a kpi card SUPPORTED
- Period: Year, Granularity: Hour -> A year can display data points for all each hour covering 365 days, although it is excessive UNSUPPORTED
- Period: Year, Granularity: Day VALID -> A year can display data points for all 365 days UNSUPPORTED
- Period: Year, Granularity: Week VALID -> A year can display data points for all 52 weeks SUPPORTED
- Period: Year, Granularity: Month VALID -> A year can display data points for all 12 months SUPPORTED
- Period: Year, Granularity: Year VALID -> A year can display a single aggregated data point, although this likely will be a kpi card SUPPORTED

## Non Functional Requirements

- Each reports renders in 5.0 seconds or less in the frontend
- Report page should handle 50 users on page simultaneously 

## API Contract

Report Endpoints: 

- /v1/reports/babies/{babyId}/feedings
- /v1/reports/babies/{babyId}/sleep
- /v1/reports/babies/{babyId}/diapers

Request Params: 

- period (day, week, month, year)
- granularity (day, week, month, year)

## High Level Design

Step 1: Client sends request to baby-analytics-service

Step 2: Included in the request are parameters which invokes the application layer

Step 3: Application/Service Layer validates params Step 4: Application/Service Layer sends query to repository

Step 5: Repository Layer executes query from summary tables

Step 6: Database performs performs sql query

Step 7: Application/Service Layer performs computations to derive the data needed for specified report

Step 8: Application/Service Layer transforms the data into expected response 

Step 9: Application/Service Layer returns response

Visual Design

Event:

[ All | Feeding | Sleep | Diapers ]

Period:

[ Today | Day | Week | Month | Year ]

\------------------------------

Feeding Count

Chart type: [ Bar | Line ]

[ chart ]

Average Feeding Interval

Chart type: [ Line | Area ]

[ chart ]

Feeding Volume

Chart type: [ Bar | Line ]

[ chart ]

## Low Level Design

Step 1: Client sends request to baby-analytics-service’s controller layer API endpoint with babyId path Id and parameters period and granularity

Step 2: The controller layer invokes the application layer getChart() or something similar

Step 3: Application/Service Layer validates params 

Step 4: Application/Service validates period and granularity are acceptable to create chart

Step 5: Within that strategy the application sends a query to a repository with specifications including period and granularity 

Step 6: Repository Layer executes query from summary tabless

Step 7: Database performs performs sql query

Step 8: Application Layer combines results from the summary table

Step 9: Application Layer performs computations to derive the data needed for specified report domain object

Step 10: Application/Service Layer transforms the data into expected response 

Step 11: Application/Service Layer returns response

#### Original response design sketches

The original draft explored metric-specific reports with summary totals, averages, trend comparisons, and data points, including diaper category breakdowns. These sketches were proposals, not the current response contract.

- metric = what are we measuring
  - Feed = feeding_count, feeding_volume
  - Sleep = sleep_count, sleep_duration
  - Diaper = diaper_count, diaper_type
- period = how far back to query
  - Day
  - Week
  - Month
  - Year
- granularity = how are points grouped inside of the period
  - Day
  - Week
  - Month
  - Year
- data = actual data
- summary = totals/averages for the whole requested range
- trend = comparison with the previous range (ranges must be equivalent to the previous period meaning it compares against the identical time period)

supported = [day_day", "week_day","week_week","month_day","month_week","month_month,"year_week, "year_month, "year_year",

} 

An array of possible combinations, where the period and granularity represent the first and second part of the string, respectively.

The incoming params are concatenated and checked against this list. If no match is found, an error message is returned that the chart is unsupported.

Note: If there is a need for the backend to display an error message with a specific invalid vs supported, then I could changed this to be a hashmap wuth the keys representing the same combinations but instead having "valid"/"invalid"/"supported".
