# Step-free station selection on the London Underground as a quadratic knapsack problem

Choosing which London Underground stations to make step-free, within a budget, to maximise the number of step-free journeys. Because a journey is step-free only if both its origin and destination stations are, the value of upgrading a station depends on which other stations are upgraded: the problem is a quadratic knapsack problem (Gallo, Hammer and Simeone, 1980), solved here through its standard linearisation as an integer programme. A project at the Transport Systems & Logistics Laboratory (TSL), Imperial College London, under [Panagiotis Angeloudis](https://github.com/p-ang), building on his work.

The notebook ranks stations by passenger numbers, maps the network, finds the share of weekly trips that are already step-free and the shortest paths between all station pairs, then selects stations to upgrade with the linearised quadratic knapsack in PuLP. A binary variable x_i marks station i as step-free and y_ij marks journey (i, j) as step-free; the objective maximises demand-weighted step-free journeys, the constraints y_ij ≤ x_i and y_ij ≤ x_j replace the product x_i·x_j, and upgrades cost £10m in Zone 1 and £5m elsewhere, within a £100m budget. A final sweep shows how the number of step-free journeys grows with budgets from £10m to £200m.

## Contents

| Path | What it is |
| --- | --- |
| `CODE_project_stepless.ipynb` | The analysis, with its outputs: rankings and maps (Task 1), step-free trips and shortest paths (Task 2), and the station selection and budget sweep (Task 3). |
| `datasets/` | London Underground stations, links and origin–destination demand (`lu_*.csv`), and the Sioux Falls test network; the notebook does not read these. |

## Data

The notebook reads `stations.csv`, `demand.csv` and `links.csv` from its own folder; these files are not in the repository. They differ from the `lu_*.csv` files in `datasets/`: the stations table needs a `stepfree` column (1 for step-free), the demand table lists journeys by `station1_id`, `station2_id` and `demand`, and the links table has `station1`, `station2`, `line` and `time`.

## Running it

```bash
pip install -r requirements.txt
jupyter notebook CODE_project_stepless.ipynb
```

PuLP ships with the CBC solver. The station selection and the budget sweep take a while to run.

## Reference

Gallo, G., Hammer, P. L. and Simeone, B. (1980). Quadratic knapsack problems. Mathematical Programming Study 12, 132–149. doi:[10.1007/BFb0120892](https://doi.org/10.1007/BFb0120892)

## Licence

MIT, © 2023 Imperial College London. See [LICENSE](LICENSE).
