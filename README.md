# Grid-world planning: value iteration vs. policy iteration

Assignment 3 for CAP 6629 Reinforcement Learning (Spring 2024). The notebook
builds a random grid world with obstacles and solves it with dynamic
programming, then compares the two classic planning algorithms on the same
grid.

This was coursework for Florida Atlantic University's MS in Artificial
Intelligence.

## Problem

An agent starts in one corner of a 20 x 20 grid and has to reach a goal cell.
Between 20% and 40% of the cells are random obstacles. Find the optimal policy
with a known model of the environment, and measure how value iteration and
policy iteration differ in iterations to convergence, computation time and the
path they produce.

## Method

- **Environment:** random obstacle placement, with a breadth-first search check
  that regenerates the grid until a path from start to goal exists.
- **Rewards:** +100 at the goal, -100 for an obstacle, -1 per move. Discount
  factor 0.90.
- **Algorithms:** value iteration, and policy iteration (policy evaluation plus
  greedy policy improvement), both written from scratch with NumPy.
- **Metrics:** iterations to convergence, wall-clock time, steps used and total
  reward when following the learned policy.
- **Plots:** the grid, the optimal path, a heat map of the value table, the
  step-to-go curve (max change in the value function per iteration) and the
  sum-of-squared-error curve.

## Results

The result plots are kept in the notebook output. On the saved run both
evaluations converge to the same value table and the same optimal path, and
the max-delta and SSE curves fall to the convergence threshold within the
plotted iterations.

One caveat about the saved run: `evaluate_policy_iteration` calls
`value_iteration`, so the "policy iteration" column of the comparison is a
second value-iteration run. The `policy_iteration` function itself is
implemented in the notebook; change that one call to compare the two
algorithms properly.

## Repository layout

| Path | Contents |
|---|---|
| `notebooks/gridworld_value_vs_policy_iteration.ipynb` | Environment, both algorithms, evaluation and plots |

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/gridworld_value_vs_policy_iteration.ipynb
```

Run all cells. The grid is random, so each run produces a different map. The
notebook also runs unchanged in Google Colab.

## License

MIT. See `LICENSE`.
