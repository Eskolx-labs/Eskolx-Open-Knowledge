---
type: resource
cover: https://upload.wikimedia.org/wikipedia/commons/thumb/6/6e/Noun-e-learning-3683598.svg/500px-Noun-e-learning-3683598.svg.png
status: active
area: statistics
kind: paper
url: https://doi.org/10.1080/00031305.1983.10483115
created: 2026-12-01
updated: 2026-12-01
author: Hanna Desalegn
tags: []
publish-status: draft
---

![Chan, Golub & LeVeque (1983) cover](https://upload.wikimedia.org/wikipedia/commons/thumb/6/6e/Noun-e-learning-3683598.svg/500px-Noun-e-learning-3683598.svg.png)

# Chan, Golub & LeVeque (1983) — Algorithms for Computing the Sample Variance

## What it is

Tony F. Chan, Gene H. Golub and Randall J. LeVeque, "Algorithms for Computing the Sample Variance: Analysis and Recommendations," *The American Statistician*, 37(3), 1983, pp. 242–247. [doi:10.1080/00031305.1983.10483115](https://doi.org/10.1080/00031305.1983.10483115).

The paper compares the ways a variance can be computed: the textbook one-pass formula, the two-pass formula, Welford-style updating, and pairwise combining of partial results. It shows how the error of each grows with the size of the mean relative to the spread, and recommends which to use when.

## Why we recommend it

It is the code-bearing paper for week 4 numerics. The same updating idea extends from one variable to a pair, which gives the co-moment update behind `bivariate_online_update`:

C_k = C_(k-1) + ((k - 1) / k) · (x_k - x̄_(k-1)) · (y_k - ȳ_(k-1))

It also explains why the textbook covariance Σxy - ΣxΣy/n returns 0.0 on data shifted by 1e9.

## How to use it

- Read the introduction and the comparison of algorithms first. The error bounds can wait.
- Run the 1e9 shifted case from the week 4 brief through the naive formula, the two-pass formula and the update, and compare the digits you get with what the paper predicts.
- Bring one question to the review: when is one pass worth the extra rounding of an update, and when is a second pass over the data cheaper?

## Related Concepts

- [[Welford (1962) — Corrected Sums of Squares]]
- [[Numeric Precision and the 2^53 Boundary]]
- [[Pearson r - Refusals and Floating Point]]
- [[Association — Covariance, Correlation and Where Numbers Lie]]
