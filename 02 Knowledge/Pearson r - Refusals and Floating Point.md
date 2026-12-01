---
type: concept
cover: https://upload.wikimedia.org/wikipedia/commons/e/ec/Anscombe%27s_quartet_3.svg
status: draft
area: statistics
created: 2026-12-01
updated: 2026-12-01
author: Hanna Desalegn
tags: []
publish-status: draft
---

# Pearson r - Refusals and Floating Point

The theory of covariance and correlation is in [[Association — Covariance, Correlation and Where Numbers Lie]]. This note is about the stateskol code for Core C: what `covariance` and `pearson_r` refuse, and what floating point does to them when nobody is looking.

![[pearson r (Hanna Desalegn).tldr]]

## Definition

Over n complete pairs, with dx = x - x̄ and dy = y - ȳ ([[Ross — Introduction to Probability and Statistics|Ross §2.6]]):

- Sxy = Σ dx·dy, Sxx = Σ dx², Syy = Σ dy²
- covariance = Sxy / (n - ddof), ddof = 1 by default
- r = Sxy / sqrt(Sxx · Syy), always in [-1, 1]

## Hand-worked audit

x = 1 2 3 4 5, y = 2 4 5 4 5. x̄ = 3, ȳ = 4.

| x | y | dx | dy | dx·dy | dx² | dy² |
|---|---|---|---|---|---|---|
| 1 | 2 | -2 | -2 | 4 | 4 | 4 |
| 2 | 4 | -1 | 0 | 0 | 1 | 0 |
| 3 | 5 | 0 | 1 | 0 | 0 | 1 |
| 4 | 4 | 1 | 0 | 0 | 1 | 0 |
| 5 | 5 | 2 | 1 | 2 | 4 | 1 |
| | | | sum | 6 | 10 | 6 |

covariance = 6 / 4 = 1.5. r = 6 / sqrt(60) = 0.7745966692414834. The package returns both digit for digit.

## What the code refuses

| Input | Result |
|---|---|
| x and y of different length | `DimensionMismatchError`, checked before any value is dropped |
| x or y constant, including one pair | `ZeroVarianceError` from `pearson_r`. Checked by value (min == max), so 0.1, 0.1, 0.1 is refused even though its float mean is not exactly 0.1 |
| no complete pairs | `EmptyDataError` |
| covariance with n ≤ ddof | `EmptyDataError` |
| ddof other than 0 or 1 | `ValueError` |
| bool, str, inf, int above 2**53 | `ContractError`, from [[The Data Contract]] |

A constant series still has a covariance: it is 0.0. Only r is undefined, because r divides by the spread.

## Paired missingness

A pair is kept only if both sides are present. x = 1, None, 3, 4, 5 with y = 2, 4, 5, nan, 5 keeps three pairs and `paired_audit` returns `{"pairs": 3, "dropped": [1, 3]}`. Dropping x also drops its y, so missingness in one column changes the sample of the other. If the gaps depend on the values, r describes a different group than the one measured ([[Missing Data Mechanisms]]).

## Floating point

1. **Cancellation.** On x = 1e9 + 1..4, y = 1e9 + 2, 4, 6, 8 the textbook form Σxy - ΣxΣy/n returns 0.0, because Σxy carries 18 digits and a double holds about 16. Centering first gives Sxy = 10 exactly, covariance 10/3 and r = 1.0. This is the bivariate version of Welford's argument, as worked out by [[Chan, Golub & LeVeque (1983) — Algorithms for Computing the Sample Variance|Chan, Golub & LeVeque (1983)]].
2. **Overflow.** On x = 1e200, 2e200, 3e200 the products are near 1e400 and become inf. inf / inf is nan, and clamping nan into [-1, 1] quietly returned 1.0 in my first version. The true r is 0.5.
3. **Underflow.** On x = 1e-200, 2e-200, 3e-200 the squares are near 1e-400 and become 0, so the series looks constant and a zero check refuses it. The true r is 1.0.

The fix for both: r has no units, so each series is divided by a power of two before summing, which brings its largest value below 1. Dividing by 2^k only changes the exponent, so it is exact and the 1e9 case still gives exactly 1.0. Covariance has units, so it cannot be rescaled. When its true value leaves the float range it raises `OverflowError` instead.

## Where r misleads

- y = x² on -3..3 gives r = 0.0, though y is fully decided by x.
- Nine points on a 3 by 3 grid give r = 0.0. Adding the single point (20, 20) gives r = 0.980.

Both come from `examples/association_demo.py`. A number without a plot is what [[Tukey (1962) — The Future of Data Analysis|Tukey (1962)]] calls blind summarization, and what Anscombe (1973) showed with four datasets that share r = 0.816.

## Reference check

`statistics.covariance`, `statistics.correlation`, `np.cov` (ddof = 1 on both sides) and `np.corrcoef` agree at rel_tol 1e-12 on three datasets, including Anscombe set I.

## Related Concepts

- [[Association — Covariance, Correlation and Where Numbers Lie]]
- [[Center and Spread]]
- [[The Data Contract]]
- [[Missing Data Mechanisms]]
- [[Numeric Precision and the 2^53 Boundary]]
- [[Chan, Golub & LeVeque (1983) — Algorithms for Computing the Sample Variance]]
- [[Tukey (1962) — The Future of Data Analysis]]

## References

- Ross, S. M. *Introduction to Probability and Statistics for Engineers and Scientists*, 6th ed., §2.4–2.6.
- Chan, T. F., Golub, G. H., & LeVeque, R. J. (1983). Algorithms for computing the sample variance: analysis and recommendations. *The American Statistician*, 37(3), 242–247.
- Freedman, D., & Diaconis, P. (1981). On the histogram as a density estimator: L2 theory. *Zeitschrift für Wahrscheinlichkeitstheorie und verwandte Gebiete*, 57(4), 453–476.
- Tukey, J. W. (1962). The future of data analysis. *The Annals of Mathematical Statistics*, 33(1), 1–67.
- Anscombe, F. J. (1973). Graphs in statistical analysis. *The American Statistician*, 27(1), 17–21.
- Code: Eskolx-labs/stateskol, `week-04/hanna/association`.
