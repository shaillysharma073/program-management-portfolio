# One8Data: Data-to-API product delivery

**Type:** Actual professional experience · Product Manager · May to December 2026

## Summary
I led product development from scratch for a Databricks-native, no-code platform that turns governed data into REST APIs.

## What the product does

It lets users turn governed data into REST APIs without writing the integration code, with authentication and API key management controlling access.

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

## Results
- 27 of 27 live tests successful
- About 1-second API response times

Test load and conditions are not published here, so read the response time as an observed test result, not a service guarantee.

