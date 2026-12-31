> **Program simulation.** The company, people, money, dates and results are invented to show how I would run a program of this kind. It is not employment history.

# Plan, resources and governance

## Roadmap
```mermaid
gantt
  dateFormat YYYY-MM-DD
  title Simulated plan
  Discovery and baseline :2027-01-04, 21d
  Segment and offer :2027-01-18, 21d
  Pipeline and tracking setup :2027-01-25, 28d
  Outreach pilot :2027-02-15, 42d
  Onboarding process :2027-02-22, 35d
  Paid test :2027-03-15, 28d
  Scale decision gate :2027-04-12, 7d
  Scale and hand over :2027-04-19, 63d
```

## Milestones and owners
| Workstream | Start week | Weeks | Owner |
|---|---|---|---|
| Discovery and baseline | 1 | 3 | Program Manager |
| Segment and offer | 3 | 3 | Marketing lead |
| Pipeline and tracking setup | 4 | 4 | Sales lead |
| Outreach pilot | 7 | 6 | Sales lead |
| Onboarding process | 8 | 5 | Operations lead |
| Paid test | 11 | 4 | Marketing lead |
| Scale decision gate | 15 | 1 | Sponsor |
| Scale and hand over | 16 | 9 | Sales lead |

## Budget
| Line | Plan $ |
|---|---|
| Outreach tools | 18,000 |
| Paid test | 30,000 |
| Contract support | 45,000 |
| Onboarding materials | 12,000 |
| Contingency | 15,000 |

## RACI
| Activity | Sponsor | Program Manager | Workstream lead | Finance |
|---|---|---|---|---|
| Set goals | A | R | C | C |
| Plan and track | I | A/R | C | I |
| Deliver workstreams | I | A | R | I |
| Change scope or budget | A | R | C | C |
| Report progress | I | A/R | C | I |

## Escalation
```mermaid
flowchart LR
  A[Owner flags risk] --> B{Milestone affected?}
  B -->|No| C[Owner fixes]
  B -->|Yes| D[Program Manager brings options]
  D --> E{Budget or goal affected?}
  E -->|Yes| F[Sponsor decides]
  E -->|No| G[Re-plan]
```
