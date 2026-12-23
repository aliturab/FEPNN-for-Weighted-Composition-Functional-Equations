 ## FEPNN for Weighted-Composition Functional Equations

FEPNN uses a neural network to find approximate solutions to functional
equations on $[0,1]$. Each approximate solution satisfies both endpoint
conditions exactly.

We keep the hidden layer fixed and use linear least squares to find the
output weights. We then calculate an upper bound on the error over the
whole interval.

## Numerical Results

We tested FEPNN on three problems.

- A problem with slow Picard convergence.
- A problem with positive and negative weights.
- A problem with trigonometric weights.

For each problem, we tested five network widths and three shifts per width.

All 45 main fits achieved the required accuracy of $10^{-4}$ over
the whole interval. We verified these results using two independent
calculations.

We also tested nine additional fits on the first problem at a network
width of 24. We changed the input to the hidden layer, the fitting
points, or both. None of these nine fits achieved the required accuracy.

## Comparison with Other Numerical Methods

We compared FEPNN with seven other numerical methods using a
behavioral model with two choices.

We tested four error tolerances and performed 96 rounds for each
tolerance. Each method returned values at 257 points.

All eight methods reported error bounds within the required tolerance
in every round.

The following table shows which method achieved the lowest value
for each measure.

| Tolerance | Median Run Time | Maximum Online Error Bound | Maximum Sampled Discrepancy |
|---|---|---|---|
| $10^{-6}$ | FEPNN | FEPNN | FEPNN |
| $10^{-7}$ | FEPNN | Nested grid Picard | Recursive Picard |
| $10^{-8}$ | FEPNN | FEPNN | Recursive Picard |
| $10^{-9}$ | FEPNN | FEPNN | Recursive Picard |

### Main Findings

- FEPNN had the lowest median run time at all four tolerances.
- FEPNN had the smallest maximum online error bound at three tolerances.
- Recursive Picard had the smallest maximum sampled discrepancy at
  three tolerances.

The online error bound gives an upper limit on the error reported
by each method.

The sampled discrepancy measures the difference between the computed
values and the reference values at the test points.

These results apply to the problem and computing environment used
in this study.

## Code and Data Availability

The research paper is currently in preparation.

This repository contains selected numerical results. The complete
source code, detailed numerical results, and verification files
remain private.
