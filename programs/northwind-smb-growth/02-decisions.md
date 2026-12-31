> **Program simulation.** The company, people, money, dates and results are invented to show how I would run a program of this kind. It is not employment history.

# Options and decisions

## Scoring (1 to 5)
Weights: value 35%, speed 20%, affordability 25%, feasibility 20%.

| Option | Value | Speed | Affordability | Feasibility | Score |
|---|---|---|---|---|---|
| Targeted outreach with onboarding | 4 | 4 | 4 | 4 | 4.0 |
| Paid advertising first | 4 | 5 | 2 | 3 | 3.5 |
| Hire a sales team | 5 | 2 | 1 | 2 | 2.8 |
| Reseller partnerships | 3 | 2 | 4 | 3 | 3.05 |

## Why this approach
**Targeted outreach with onboarding** scores highest and addresses the root causes directly.

## Solution architecture
```mermaid
flowchart LR
  W0["Discovery and baseline"] --> W1
  W1["Segment and offer"] --> W2
  W2["Pipeline and tracking setup"] --> W3
  W3["Outreach pilot"] --> W4
  W4["Onboarding process"] --> W5
  W5["Paid test"] --> W6
  W6["Scale decision gate"] --> W7
  W7["Scale and hand over"]
```

## Trade-offs
- Outreach learns quickly but depends on team time.
- A small paid test is kept to avoid relying on one channel.
- Scale waits for the capacity gate, which may delay revenue.

## Decision log (simulated approvers)
| ID | Decision | Approved by | Status |
|---|---|---|---|
| D1 | Targeted outreach with onboarding | Sponsor (COO) | Approved |
| D2 | Run a pilot before scaling | Sponsor (COO) | Approved |
| D3 | Release contingency only at the gate | Finance | Approved |
| D4 | Extend to a new region or service line | Sponsor (COO) | Pending |
