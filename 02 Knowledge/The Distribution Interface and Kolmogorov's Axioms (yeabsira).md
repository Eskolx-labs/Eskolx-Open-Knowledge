---
type: concept
status: draft
area: probability
author: Yeabsira
created: 2026-12-06
updated: 2026-12-06
tags:
  - probability
  - distributions
  - kolmogorov
  - cdf
  - survival-function
  - quantile
  - stateskol
publish-status: draft
---

# The Distribution Interface and Kolmogorov's Axioms

![[binomial step cdf and quantile.tldr]]

Act I described data that had arrived. Act II describes the laws that could produce it. This note covers the methods that turn a probability mass function into cumulative answers: `cdf`, `sf` and `ppf`, with the Binomial as the worked case. First the ideas, one at a time. Then one problem, solved from start to end with every idea used in order.

## Part 1. The ideas

### Random variable and distribution
A random variable X is a number produced by chance. A **discrete** one takes values in a countable set; the Binomial(n, p) takes the values 0, 1, ..., n. Its **probability mass function** is pmf(k) = P(X = k). Ross, sections 4.1 and 4.2, introduce random variables and their types.

### Kolmogorov's three axioms
Ross, section 3.4, states them for a probability P on events:
1. 0 <= P(E) <= 1.
2. P(S) = 1: some outcome in the sample space happens.
3. For mutually exclusive events E1, E2, ..., P(E1 or E2 or ...) = P(E1) + P(E2) + ...
Kolmogorov (1933) builds probability from exactly these; I have not read the paper, so the statement is Ross's. Ross, Proposition 3.4.1, follows at once: P(not E) = 1 - P(E).

### What the axioms force on a discrete distribution
- Axiom 1: every pmf(k) is between 0 and 1.
- Axiom 2: the pmf values over the whole support add to 1.
- Axiom 3: the events {X = 0}, {X = 1}, ... cannot happen together, so P(X <= k) is the plain sum of pmf(0) through pmf(k).
So a distribution object can be checked against the axioms by testing these three consequences: non-negative pmf, total 1, and a cumulative function that is a running sum.

### The cumulative distribution function (cdf)
Ross, section 4.1: F(x) = P(X <= x), **defined for every real x**. For a discrete X it is a **step function**: flat between the integers, jumping by pmf(k) at each k (see the diagram). Because of axiom 3 it never goes down; because of axiom 2 it ends at 1, and it is 0 below the support. At a jump the value is the upper level (the dot at the left end of each step is filled). The package follows this: `cdf(2.9)` equals `cdf(2)`, and k below 0 or above n is not an error, it just gives 0.0 or 1.0.

### The survival function (sf)
sf(k) = P(X > k). By Proposition 3.4.1, sf(k) = 1 - cdf(k) **in real numbers**. In floats this subtraction is dangerous: cdf(k) rounds to exactly 1.0 as soon as the missing tail is below 1.1e-16, and then 1.0 - cdf(k) is 0.0 whatever the true tail was. It is catastrophic cancellation again (see [[Variance - One Definition, Many Algorithms (ADD-NAME)]]). The tail that matters is exactly the one people want for p-values and risk. So `sf` is its own method and is computed directly in the tail.

### The quantile function (ppf)
F cannot be inverted: it is flat on long stretches and jumps over values. So the quantile is defined as the **generalized inverse**: ppf(q) = the smallest integer k with F(k) >= q. Read the diagram sideways: draw a horizontal line at height q and slide it until it first touches the staircase; the k under that point is the answer. Where q falls inside a flat step, the answer is the left end of that step. ppf(0) = 0 (the smallest value in the support) and ppf(1) = n. A q outside [0, 1] raises `DomainError`.

### Finding the quantile fast: binary search
F is non-decreasing, so "F(k) >= q" is false for small k and true from some point on. Test the middle k; keep the half that contains the switch. After about log2(n + 1) tests there is one k left. For n = 1000 that is 10 calls to `cdf`.

### Computing the tail without factorials
The pmf values next to each other are linked by one multiplication:
pmf(k + 1) = pmf(k) * (n - k) / (k + 1) * p / (1 - p).
So a tail is a run of terms, each from the one before. Start at the term next to the mode (the largest one, floor((n + 1) * p)) and walk away from it: the terms shrink, nothing overflows, and the sum stops when a term is below 1e-18 of the total. The package always sums the side of the mode that is **away** from the mode, because that side is the small one and keeps all its digits. The other side is 1 minus it, and subtracting a small number from 1 loses nothing. This rule matters: choosing the side by the mean instead cost 14 digits for n = 2, p = 0.001, k = 0 (found by a test). The starting term comes from the log-space pmf (Core B and Numerics), see [[Numerical Evaluation of the Binomial PMF - Why Factorials Fail (ADD-NAME)]].

### The interface
Every distribution in the package answers the same questions with the same names: `pmf(k)`, `cdf(k)`, `sf(k)`, `ppf(q)`, `mean()`, `var()` and seeded `rvs(size, seed)`. One naming and one behaviour for out-of-range input, so the thirteen planned families can be swapped for each other. This note covers the middle three.

## Part 2. One problem, solved step by step

**Problem.** X ~ Binomial(n = 5, p = 0.4). Find the pmf, cdf, sf and the quantiles for q = 0.5 and q = 0.9, then the far tail for n = 200.

**Step 1. The pmf.** pmf(k) = C(5, k) * 0.4^k * 0.6^(5 - k), with C(5, k) = 1, 5, 10, 10, 5, 1.
pmf(0) = 0.6^5 = 0.07776; pmf(1) = 5 * 0.4 * 0.6^4 = 0.2592; pmf(2) = 10 * 0.16 * 0.216 = 0.3456; pmf(3) = 10 * 0.064 * 0.36 = 0.2304; pmf(4) = 5 * 0.0256 * 0.6 = 0.0768; pmf(5) = 0.4^5 = 0.01024.
They add to 0.07776 + 0.2592 + 0.3456 + 0.2304 + 0.0768 + 0.01024 = **1** (axiom 2).

**Step 2. The recurrence gives the same numbers.** p / (1 - p) = 2/3. pmf(1) = 0.07776 * (5/1) * (2/3) = 0.2592. pmf(2) = 0.2592 * (4/2) * (2/3) = 0.3456. pmf(3) = 0.3456 * (3/3) * (2/3) = 0.2304. pmf(4) = 0.2304 * (2/4) * (2/3) = 0.0768. pmf(5) = 0.0768 * (1/5) * (2/3) = 0.01024.

**Step 3. The cdf is the running sum (axiom 3).**
| k | pmf(k) | cdf(k) | sf(k) = 1 - cdf(k) |
|---|---|---|---|
| 0 | 0.07776 | 0.07776 | 0.92224 |
| 1 | 0.2592 | 0.33696 | 0.66304 |
| 2 | 0.3456 | 0.68256 | 0.31744 |
| 3 | 0.2304 | 0.91296 | 0.08704 |
| 4 | 0.0768 | 0.98976 | 0.01024 |
| 5 | 0.01024 | 1 | 0 |
The cdf only goes up and ends at 1. The sf is the part still above the line.

**Step 4. Which tail is summed.** The mode is floor(6 * 0.4) = 2. For k = 1 (below the mode) the package adds pmf(1) + pmf(0) = 0.33696 directly and takes sf = 1 - 0.33696. For k = 3 (at or above the mode) it adds pmf(4) + pmf(5) = 0.08704 directly and takes cdf = 1 - 0.08704.

**Step 5. The quantiles.** q = 0.5: F(1) = 0.33696 < 0.5 <= F(2) = 0.68256, so ppf(0.5) = **2**. q = 0.9: F(2) = 0.68256 < 0.9 <= F(3) = 0.91296, so ppf(0.9) = **3**. q = 0.68256 sits exactly on the level of the step k = 2, and the smallest k reaching it is 2. The binary search for q = 0.9 on k = 0..5: test k = 2 (F = 0.68 < 0.9, so go up to 3..5), test k = 4 (0.99 >= 0.9, so keep 3..4), test k = 3 (0.91 >= 0.9, keep 3): done in three tests.

**Step 6. Real k and the edges.** cdf(2.9) = cdf(2) = 0.68256. cdf(-1) = 0, cdf(7) = 1, sf(-1) = 1, sf(7) = 0. A NaN or a string for k raises `DomainError`; so does q = 1.5 or q = -0.1.

**Step 7. The trap.** X ~ Binomial(200, 0.5), k = 180. The true sf is the sum of C(200, j) / 2^200 for j = 181..200, which with exact integers is 1.2379214079036e-34. The package's `cdf(180)` is 1.0, so `1 - cdf(180)` is **0.0**. The package's `sf(180)` sums the 20 upper terms and returns 1.2379214079035e-34, correct to 13 digits. (The last digits are limited by the starting pmf, see below.)

**Step 8. The quantile can not be the saturated one.** For the same Binomial(200, 0.5) the float cdf is already 1.0 from about k = 157, but ppf(1.0) is **200**: only at k = n does the true F reach 1. The code returns n for q = 1.0 directly; the binary search alone would have stopped at 157 (found by comparing with scipy).

**Step 9. The package agrees.** `Binomial(5, 0.4).cdf(2)` gives 0.68256 and `.ppf(0.5)` gives 2; the doctests in the docstrings check these.

## Part 3. How accurate it is
The worst relative error against exact integer arithmetic, over six values of p (0.001 to 0.999) and many k:
| n | Core C summation alone (exact starting pmf) | with the log-gamma pmf |
|---|---|---|
| 5 | 2e-16 | 5e-15 |
| 50 | 5e-16 | 1e-13 |
| 200 | 8e-16 | 3e-13 |
| 1000 | 1e-15 | 2e-12 |
The summation adds less than about 1e-15. The growth with n comes entirely from the starting term: `lgamma(n + 1)` is about n * ln(n) in size, so its rounding error is too. That is a property of the log-gamma pmf. A tolerance of 1e-14 against scipy therefore holds for small n only; from n of about 50 up, the pmf itself has to change (for example a saddle-point or Stirling-correction form) to reach it. The allowance used in the tests is 2e-14 + 5 * 2^-52 * n * ln(n + 1).
Against scipy.stats.binom the cdf, sf and ppf agree within that allowance for n up to 10,000, and every ppf matched (201 values of q for each pair of n and p).

## Part 4. Known limits
- A q within about 1e-16 of a jump can fall either side, because the float cdf has rounding error at that size (and the float 0.4 is not exactly 2/5).
- Tail quantiles for q very close to 1 would need an inverse survival function; not in v0.1.
- A tail below about 1e-308 is a denormal or 0.0: the function returns 0.0 rather than failing.
- Non-integer k: cdf and sf use the floor (F is defined for real x). What `pmf` does with a non-integer k is the Contract and Core B lanes' decision.
- scipy returns -1 for ppf(0); the package returns 0, the smallest value in the support.
- The brief quotes P(X = 100) for n = 200, p = 0.5 as 0.05634847899757656. The exact value is 0.0563484790092564..., so the quoted digits are wrong from the tenth place.

## Part 5. Checks
344 tests: the hand table above, the boundary pack (n = 0, p = 0 and 1, k and q out of range, real k, NaN, bool), monotonic cdf and sf for 64 pairs of (n, p), cdf + sf = 1 within 2.3e-16, round trips ppf(cdf(k)) = k, the definition of ppf on random q, exact integer comparison, and scipy. Fifteen deliberately broken versions of the code were each caught, including the "1 - cdf" survival trap. Runnable examples: the docstrings and `examples/reference_binomial_cdf.py`.

## References and links
- Ross, *Introduction to Probability and Statistics for Engineers and Scientists*, 6th ed.: section 3.4 (the three axioms and Proposition 3.4.1), section 4.1 (random variables and the distribution function F(x) = P{X <= x}), section 5.1 (Bernoulli and binomial random variables, formula 5.1.2). The week 5 brief cites sections 4.1 to 4.3 for the binomial; in the copy I checked it is in 5.1. Status: ADD-STATUS.
- Kolmogorov, A. N. (1933). *Grundbegriffe der Wahrscheinlichkeitsrechnung*. The axioms above are Ross's statement of them.
- Bernoulli, J. (1713). *Ars Conjectandi*.
- Week 2 to 4 notes: [[The Data Contract]], [[Missing Data Mechanisms]], [[Variance - One Definition, Many Algorithms (ADD-NAME)]], [[Association - Covariance, Correlation, and Where Numbers Lie (ADD-NAME)]]
- Same week: [[Bernoulli and Binomial - From Trials to Distributions (ADD-NAME)]], [[Numerical Evaluation of the Binomial PMF - Why Factorials Fail (ADD-NAME)]]
- Code PR:(https://github.com/Eskolx-labs/stateskol/pull/32)
