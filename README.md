# PackPro - Planning wholesale store locations in Rivemont

Team project for the course *Decision Analytics in the Era of AI* (2026/27, BSc AIDAMS, CentraleSupélec & ESSEC).
Team: Oscar Caudreliez, Alexander Verhaeghe, William Peltier.

## The problem

PackPro sells packaging supplies through cash-and-carry stores and wants to enter a new city, Rivemont.
Among 12 candidate sites (small or large format), we choose where to open stores and which of the
150 potential clients each store serves, to maximize the captured weekly demand with a budget of €1,100,000.

- **Stage 1**: one linear regression predicts each client's demand, then a MILP (Gurobi) picks the stores.
- **Stage 2**: we split clients by loyalty program membership, fit one regression per group, predict
  membership with a linear SVM, solve the MILP again and compare both plans.

## Approach

```mermaid
flowchart LR
    A[Historical clients<br/>1,400] --> B[Demand model<br/>Stage 1: one regression<br/>Stage 2: SVM + one regression per group]
    C[Potential clients<br/>150] --> D
    E[Candidate sites<br/>12] --> D
    B --> D["Demand matrix q[c,s]<br/>forecast for every client-site pair<br/>negative values set to 0"]
    D --> F[MILP with Gurobi<br/>max captured demand<br/>capacity + budget]
    F --> G[Stores, formats<br/>and assignments]
```

The distance to the store is needed by the demand model but depends on the store chosen, so we predict
the demand of each client for each of the 12 sites and let the optimization pick one.

## Main results

| | Stage 1 | Stage 2 |
|---|---|---|
| Stores | S01, S03, S05 (small), S07 (large) | S03, S05, S08, S09 (all small) |
| Opening cost | €1,095,000 | €990,000 |
| Captured demand (scored with Stage 2 forecasts) | 11,671.5 units/week | 11,924.7 units/week |

The Stage 2 plan captures 253 more units per week (+2.2%) and costs €105,000 less. The gain comes from
non-members, whose demand drops quickly with distance.

## Files

| File | Content |
|---|---|
| `PackPro_Stage1.ipynb` | Stage 1: data, regression, demand matrix, MILP, map |
| `PackPro_Stage2.ipynb` | Stage 2: loyalty analysis, classifier, segmented models, comparison with Stage 1 |
| `PackPro_Explanatory_Report.pdf` | Report |
| `PackPro_*.xlsx` | The three datasets |
| `figs/` | Figures used in the report |

## How to run

Python 3 with `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `openpyxl` and `gurobipy` (the free restricted
licence is enough). Keep the Excel files in the same folder as the notebooks and run each notebook from top to bottom.
