> **Program simulation.** The company, people, money, dates and results are invented to show how I would run a program of this kind. It is not employment history.

# Options and decisions

## Scoring (1 to 5)
Weights: value 35%, speed 20%, affordability 25%, feasibility 20%.

| Option | Value | Speed | Affordability | Feasibility | Score |
|---|---|---|---|---|---|
| Fix intake, approvals and capacity | 4 | 4 | 5 | 4 | 4.25 |
| Hire four people | 3 | 2 | 1 | 3 | 2.3 |
| Replace the project tool | 3 | 2 | 3 | 2 | 2.6 |
| Outsource overflow | 3 | 4 | 3 | 2 | 3.0 |

## Why this approach
**Fix intake, approvals and capacity** scores highest and addresses the root causes directly.

## Solution architecture
```mermaid
flowchart LR
  W0["Baseline and diagnosis"] --> W1
  W1["Intake and brief design"] --> W2
  W2["Capacity board"] --> W3
  W3["Pilot with 4 brands"] --> W4
  W4["Approval windows with clients"] --> W5
  W5["Rollout gate"] --> W6
  W6["Rollout to 18 brands"] --> W7
  W7["Hand over to operations"]
```

## Trade-offs
- Process change is cheaper but asks teams and clients to change habits.
- A small overflow budget is kept for peak weeks.
- Intake adds a few minutes to each request in exchange for less rework.

## Decision log (simulated approvers)
| ID | Decision | Approved by | Status |
|---|---|---|---|
| D1 | Fix intake, approvals and capacity | Sponsor (Managing Director) | Approved |
| D2 | Run a pilot before scaling | Sponsor (Managing Director) | Approved |
| D3 | Release contingency only at the gate | Finance | Approved |
| D4 | Extend to a new region or service line | Sponsor (Managing Director) | Pending |
