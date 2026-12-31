> **Program simulation.** The company, people, money, dates and results are invented to show how I would run a program of this kind. It is not employment history.

# Plan, resources and governance

## Roadmap
```mermaid
gantt
  dateFormat YYYY-MM-DD
  title Simulated plan
  Baseline and diagnosis :2027-01-04, 21d
  Intake and brief design :2027-01-18, 21d
  Capacity board :2027-01-25, 21d
  Pilot with 4 brands :2027-02-15, 35d
  Approval windows with clients :2027-02-22, 28d
  Rollout gate :2027-03-22, 7d
  Rollout to 18 brands :2027-03-29, 42d
  Hand over to operations :2027-05-10, 14d
```

## Milestones and owners
| Workstream | Start week | Weeks | Owner |
|---|---|---|---|
| Baseline and diagnosis | 1 | 3 | Program Manager |
| Intake and brief design | 3 | 3 | Account leads |
| Capacity board | 4 | 3 | Design lead |
| Pilot with 4 brands | 7 | 5 | Account leads |
| Approval windows with clients | 8 | 4 | Account leads |
| Rollout gate | 12 | 1 | Sponsor |
| Rollout to 18 brands | 13 | 6 | Program Manager |
| Hand over to operations | 19 | 2 | Program Manager |

## Budget
| Line | Plan $ |
|---|---|
| Program time | 40,000 |
| Workflow tooling | 15,000 |
| Training | 8,000 |
| Overflow support | 20,000 |
| Contingency | 7,000 |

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
