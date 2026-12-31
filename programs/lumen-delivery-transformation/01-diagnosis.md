> **Program simulation.** The company, people, money, dates and results are invented to show how I would run a program of this kind. It is not employment history.

# Problem and diagnosis

## Problem statement
An agency serving 18 brands delivers 38% of work late. Requests arrive in chat, email and calls, and priorities change daily.

## Business context
Two client renewals are due within six months. Leadership proposes hiring four people.

## Diagnosis
| Measure | Baseline | What it points to |
|---|---|---|
| Late deliverables | 38% | No single intake |
| Rework rounds per item | 2.6 | Unclear briefs |
| Approval wait | 4.5 days | No agreed date |
| Team planned utilisation | 96% | No capacity view |

## Root causes
```mermaid
flowchart LR
  C0["No single intake list"] --> P["Missed business goal"]
  C1["Briefs lack required fields"] --> P["Missed business goal"]
  C2["Approval dates are not planned"] --> P["Missed business goal"]
  C3["Work is accepted without a capacity check"] --> P["Missed business goal"]
```

## Stakeholder map
| Stakeholder | Cares about | Influence | Engagement |
|---|---|---|---|
| Sponsor (Managing Director) | Renewals and margin | High | Weekly review |
| Account leads | Client trust | High | Weekly planning |
| Design and development leads | Stable priorities | High | Twice-weekly check |
| Clients | On-time quality | Medium | Onboarding note and review window |
| Finance | Cost | Low | Monthly report |

## Constraints and assumptions
- Budget capped at $90,000
- 20 weeks to show results
- Existing team does the work alongside current duties
- Baselines come from a short sample and are refined in the first weeks
