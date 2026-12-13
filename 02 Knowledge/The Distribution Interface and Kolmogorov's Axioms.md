---
week 5: week 5
type: concept
cover:
status: draft
area: Core C (Distributions)
created: 2026-12-10
updated: 2026-12-10
author: Maria Biruk
tags:
  - distributions
  - probability
  - interface
  - numerics
publish-status: draft
---
Code: [week-05 PR](https://github.com/Maria-Biruk/stateskol/pull/new/week-05/maria/dist-interface)
Reads: Ross Ch. 3, §4.1–4.3 · Kolmogorov (1933) · Bernoulli (1713)

## Kolmogorov's three axioms as a code contract

Kolmogorov (1933) defined probability on three axioms:
1. **Non-negativity:** P(A) >= 0 for every event A.
2. **Normalization:** P(S) = 1 where S is the entire sample space.
3. **Countable additivity:** For disjoint events, P(union) = sum of individual probabilities.

In Stateskol, the abstract `Distribution` class encodes these as method contracts:
- `pmf(k) >= 0` for all k (Axiom 1).
- `sum(pmf(k) for k in support) == 1.0` within tolerance (Axiom 2).
- `cdf(k) = sum(pmf(j) for j <= k)` is non-decreasing from 0 to 1 (Axiom 3).

## The interface: pmf, cdf, sf, ppf

Every discrete distribution in Stateskol implements seven methods:

| Method | Returns | Definition |
|--------|---------|------------|
| `pmf(k)` | P(X = k) | Probability mass at k |
| `cdf(k)` | P(X <= k) | Cumulative distribution, non-decreasing |
| `sf(k)` | P(X > k) | Survival function, computed in the tail |
| `ppf(q)` | smallest k with cdf(k) >= q | Quantile (inverse CDF) |
| `mean()` | E[X] | Expected value |
| `var()` | Var(X) | Variance |
| `rvs(size, seed)` | random draws | Inverse transform sampling via ppf |

## Why sf is not 1 - cdf

In exact arithmetic, P(X > k) = 1 - P(X <= k). In floating-point, when cdf(k) is very close to 1.0, the subtraction 1 - cdf(k) loses all significant digits.

Example from Stateskol: `Binomial(200, 0.5).sf(180)`
- Direct tail sum: `1.2379e-34` (correct, 15 significant digits)
- Naive `1 - cdf(180)`: `0.0` (all precision lost)

The `sf` method sums pmf values from the upper tail directly, so the small probability is never computed as a difference of near-equal numbers.

## Bernoulli and Binomial: from trials to distributions

A **Bernoulli(p)** trial has two outcomes: success (1) with probability p, failure (0) with probability 1-p. Support: {0, 1}. Mean = p, Var = p(1-p).

A **Binomial(n, p)** distribution counts successes in n independent Bernoulli trials. Support: {0, 1, ..., n}. Mean = np, Var = np(1-p).

The PMF is: P(X=k) = C(n,k) * p^k * (1-p)^(n-k)

## Why factorials fail: the log-gamma method

For n=1000, the naive formula computes 1000!, which overflows IEEE 754 doubles (max ~10^308, while 171! > 10^308). Stateskol evaluates the PMF in log space:

```
ln P(X=k) = lgamma(n+1) - lgamma(k+1) - lgamma(n-k+1) + k*ln(p) + (n-k)*ln(1-p)
```

Then `P(X=k) = exp(ln P(X=k))`. The `math.lgamma` function computes ln(Gamma(x)) without ever forming the factorial. This handles n=10,000 and beyond without overflow.

Measured precision: the log-space error grows with n. For n <= 10, error is ~1e-15. For n=1000, error is ~5e-14. The tests use tolerance `max(1e-14, 1e-15 * n)`.

## Hand-worked audit: n=5, p=0.4

| k | C(5,k) | 0.4^k | 0.6^(5-k) | P(X=k) | F(k) |
|---|--------|-------|-----------|---------|-------|
| 0 | 1 | 1.00000 | 0.07776 | 0.07776 | 0.07776 |
| 1 | 5 | 0.40000 | 0.12960 | 0.25920 | 0.33696 |
| 2 | 10 | 0.16000 | 0.21600 | 0.34560 | 0.68256 |
| 3 | 10 | 0.06400 | 0.36000 | 0.23040 | 0.91296 |
| 4 | 5 | 0.02560 | 0.60000 | 0.07680 | 0.98976 |
| 5 | 1 | 0.01024 | 1.00000 | 0.01024 | 1.00000 |

Sum of PMF = 1.00000. Mean = 5 × 0.4 = 2.0. Var = 5 × 0.4 × 0.6 = 1.2.

All six PMF values and the running CDF match `Binomial(5, 0.4)` digit for digit in `test_hand_worked_n5_p04`.

## Class hierarchy

```
Distribution (ABC)
  └── DiscreteDistribution (ABC)
        ├── Bernoulli(p)
        └── Binomial(n, p)
```

`Distribution` defines the contract (cdf, sf, ppf, mean, var, std, rvs). `DiscreteDistribution` adds pmf and handles support checking, integer coercion, and binary-search ppf in one place. Subclasses only supply the math: `_pmf`, `_cdf`, `_sf`, `_support_bounds`, `mean`, `var`.

## References

- Ross, S. (2019). *A First Course in Probability*, Ch. 3, §4.1–4.3.
- Kolmogorov, A.N. (1933). *Grundbegriffe der Wahrscheinlichkeitsrechnung*. Ergebnisse der Mathematik.
- Bernoulli, J. (1713). *Ars Conjectandi*, Part IV.



