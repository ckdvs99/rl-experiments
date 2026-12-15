# Reinforcement learning coursework

Two pieces from CAP 6629 Reinforcement Learning (Spring 2024):

- **Grid-world planning (Assignment 3):** a notebook that builds a random grid
  world with obstacles, solves it with dynamic programming and compares value
  iteration with policy iteration on the same grid.
- **Inverse reinforcement learning (Assignment 2):** a written report on Ng and
  Russell's paper "Algorithms for Inverse Reinforcement Learning" (2000).

This was coursework for Florida Atlantic University's MS in Artificial
Intelligence.

The Problem, Method and Results sections below describe the grid-world
notebook. The report has its own section after them.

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

## Inverse reinforcement learning report

`reports/inverse_rl_paper_report.pdf` is a nine-page review of Ng and Russell's
paper. Ordinary reinforcement learning starts from a known reward and finds
the best behaviour. Inverse reinforcement learning runs the other way: it
watches an expert behave and works out what reward the expert must be
optimising. The report covers:

- **Background:** reinforcement learning as a Markov decision process, and why
  recovering a reward matters for apprenticeship learning and for modelling
  human and animal behaviour.
- **Method:** the Bellman equations, the condition a reward must satisfy for a
  given policy to be optimal, and the paper's linear-programming formulation,
  which prefers rewards that make the expert's action clearly better than the
  alternatives and adds a penalty that keeps the reward simple.
- **Results discussed:** the paper's 5 x 5 grid experiment with 30% action
  noise, where the recovered reward is uneven without the penalty and close to
  the true reward once the penalty weight is tuned.

Notes on the report:

- It is a paper review. It reports the paper's results, not new experiments.
- Figures 1 and 2 are reproduced from Ng and Russell (2000), as cited in the
  report.
- The copy here is the submitted PDF with the student ID removed from the
  title page and page headers. Nothing else was changed.

## Repository layout

| Path | Contents |
|---|---|
| `notebooks/gridworld_value_vs_policy_iteration.ipynb` | Environment, both algorithms, evaluation and plots |
| `reports/inverse_rl_paper_report.pdf` | Review of "Algorithms for Inverse Reinforcement Learning" |

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/gridworld_value_vs_policy_iteration.ipynb
```

Run all cells. The grid is random, so each run produces a different map. The
notebook also runs unchanged in Google Colab.

## License

MIT for the code and the report text. See `LICENSE`. Figures 1 and 2 in the
report belong to Ng and Russell's paper and are not covered by it.
