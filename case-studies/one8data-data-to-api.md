# One8Data: Data-to-API product delivery

**Type:** Actual professional experience · Product Manager · May to December 2026

## Summary
I led product development from scratch for a Databricks-native, no-code platform that turns governed data into REST APIs.

## Problem and context (plain English)
> 🟡 **Draft for Shailly to confirm:** suggested wording, not yet confirmed.

Teams often have data they cannot easily share with other systems. Building each connection by hand takes engineering time, and access must stay controlled.

## What I owned
Product strategy, requirements, feature planning, development coordination and execution. Engineering implementation was done with the development side; this is a program and product ownership case, not a coding one.

## Solution architecture
```mermaid
flowchart LR
  D[(Governed data: Unity Catalog)] --> Q[SQL query, including multi-table joins]
  Q --> A[REST API generated]
  K[Authentication and API keys] --> A
  A --> U[Consuming application]
```

## Key product choices and their trade-offs
> 🟡 **Draft for Shailly to confirm:** suggested wording, not yet confirmed.

These describe the product as delivered. They are not a record of a formal options review.

| Choice | Benefit | Trade-off |
|---|---|---|
| Databricks-native | Uses the data platform's existing governance | Tied to one platform |
| No-code | Non-developers can publish an API | Less flexibility than custom code |
| Dynamic SQL | One API can serve varied requests | Needs careful access and input controls |
| API key management | Access can be issued and controlled | Keys need lifecycle handling |

## Stakeholders
> 🟡 **Draft for Shailly to confirm:** suggested wording, not yet confirmed.

Product (me), development, data users and API consumers.

## Results
- 27 of 27 live tests successful
- About 1-second API response times

Test load and conditions are not published here, so read the response time as an observed test result, not a service guarantee.

## What I would do differently
> 🟡 **Draft for Shailly to confirm:** suggested wording, not yet confirmed.

Agree written acceptance criteria and performance conditions before testing, so results are easier to interpret.
