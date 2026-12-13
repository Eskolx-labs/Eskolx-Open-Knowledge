---
week: 4
lane: Core C (Association)
tags: [descriptive, covariance, correlation, numerics]
---

# Association: Covariance, Correlation, and Where Numbers Lie

**Code:** [week-04 PR](PASTE_CODE_PR_LINK)
**Reads:** Ross §2.4–2.6 · Freedman & Diaconis (1981) · Chan, Golub & LeVeque (1983) · Tukey (1962)
**Builds on:** [[The Data Contract]] · [[Missing Data Mechanisms]] · [[Center and Spread]]

## 1. Covariance and why we normalize it
```markdown
Sample covariance:

cov(x, y) = Σ (xᵢ − x̄)(yᵢ − ȳ) / (n − 1)

Pearson correlation:

r = cov(x, y) / (sₓ · s_y)

Covariance measures whether two variables move together. When both are above their means (or both below), the product is positive. When one is above and one below, it is negative. Its size depends on the units: x in metres and y in kilograms gives metre-kilograms, and switching x to centimetres multiplies cov by 100. So covariances from different datasets can't be compared. Dividing by sₓ and s_y cancels the units, which makes r unitless and always in [−1, 1].

stateskol raises `ZeroVarianceError` if either variable has zero variance, because r would divide by zero. Raising is better than returning 0 or NaN, since a made-up value could be mistaken for "no correlation".

Worked example (by hand): x = [1,2,3,4,5], y = [2,4,5,4,5]. x̄ = 3, ȳ = 4. Σdx·dy = 6, Σdx² = 10, Σdy² = 6. cov = 6/4 = 1.5. r = 6/√60 = 0.774597. The package gives the same numbers.
```

## 2. The paired missing-data rule
```markdown
stateskol uses complete-case pairing. If x or y is missing at a position, the whole pair is dropped. `paired_audit` reports how many pairs came in, how many were dropped, and which positions. For example, x = [1, 2, None, 4, 5] and y = [2, 4, 6, nan, 10] give n_in = 5, n_dropped = 2, n_kept = 3, dropped at positions [2, 3]. Series of different lengths raise `DimensionMismatchError`.

This inherits the rules in [[The Data Contract]]. Dropping pairs is only safe if the data is missing completely at random (see [[Missing Data Mechanisms]]). Otherwise the pairs that remain can give a biased r.
```

## 3. Why the naive formula fails
```markdown
The naive one-pass formula is (Σxy − Σx·Σy/n) / (n − 1). Take x = 1e9 + [1,2,3,4] and y = 1e9 + [2,4,6,8]. Σxy is about 4 × 10¹⁸, but a double keeps only about 16 significant digits. The subtraction wipes out the digits that matter and returns 0.0. The exact covariance is 3.3333333333333335.

Chan, Golub & LeVeque (1983) extend Welford's method to co-moments. They update the running means and a running co-moment one observation at a time, so only small deviations are ever subtracted, never huge sums. `bivariate_online_update` does this in one pass. The two-pass formula (subtract the means first) also works, but needs two looks at the data.
```


## 4. Where r misleads
```markdown
r measures only linear association.

1. Non-linear: y = x² on [−3, 3] gives r ≈ 0, yet y is fully determined by x. The two halves of the parabola cancel.
2. Leverage point: ten points give r ≈ 0.0000. Adding one point at (100, 100) raises r to 0.9985, because one extreme point dominates the means and sums of squares.
3. Anscombe's quartet: four datasets all give r = 0.816 (0.817 for IV). I is linear, II is a curve, III is a line with one outlier, IV is a vertical cluster with one leverage point.

## 1. Covariance and why we normalize it

Sample covariance:

cov(x, y) = Σ (xᵢ − x̄)(yᵢ − ȳ) / (n − 1)

Pearson correlation:

r = cov(x, y) / (sₓ · s_y)

Covariance measures whether two variables move together. When both are above their means (or both below), the product is positive. When one is above and one below, it is negative. Its size depends on the units: x in metres and y in kilograms gives metre-kilograms, and switching x to centimetres multiplies cov by 100. So covariances from different datasets can't be compared. Dividing by sₓ and s_y cancels the units, which makes r unitless and always in [−1, 1].

stateskol raises `ZeroVarianceError` if either variable has zero variance, because r would divide by zero. Raising is better than returning 0 or NaN, since a made-up value could be mistaken for "no correlation".

**Worked example (by hand):** x = [1,2,3,4,5], y = [2,4,5,4,5]. x̄ = 3, ȳ = 4. Σdx·dy = 6, Σdx² = 10, Σdy² = 6. cov = 6/4 = 1.5. r = 6/√60 = 0.774597. The package gives the same numbers.

## 2. The paired missing-data rule

stateskol uses **complete-case pairing**. If x or y is missing at a position, the whole pair is dropped. `paired_audit` reports how many pairs came in, how many were dropped, and which positions. For example, x = [1, 2, None, 4, 5] and y = [2, 4, 6, nan, 10] give n_in = 5, n_dropped = 2, n_kept = 3, dropped at positions [2, 3]. Series of different lengths raise `DimensionMismatchError`.

This inherits the rules in [[The Data Contract]]. Dropping pairs is only safe if the data is missing completely at random (see [[Missing Data Mechanisms]]). Otherwise the pairs that remain can give a biased r.

## 3. Why the naive formula fails

The naive one-pass formula is (Σxy − Σx·Σy/n) / (n − 1). Take x = 1e9 + [1,2,3,4] and y = 1e9 + [2,4,6,8]. Σxy is about 4 × 10¹⁸, but a double keeps only about 16 significant digits. The subtraction wipes out the digits that matter and returns 0.0. The exact covariance is 3.3333333333333335.

Chan, Golub & LeVeque (1983) extend Welford's method to co-moments. They update the running means and a running co-moment one observation at a time, so only small deviations are ever subtracted, never huge sums. `bivariate_online_update` does this in one pass. The two-pass formula (subtract the means first) also works, but needs two looks at the data.

## 4. Where r misleads

r measures only **linear** association.

1. **Non-linear:** y = x² on [−3, 3] gives r ≈ 0, yet y is fully determined by x. The two halves of the parabola cancel.
2. **Leverage point:** ten points give r ≈ 0.0000. Adding one point at (100, 100) raises r to 0.9985, because one extreme point dominates the means and sums of squares.
3. **Anscombe's quartet:** four datasets all give r = 0.816 (0.817 for IV). I is linear, II is a curve, III is a line with one outlier, IV is a vertical cluster with one leverage point.

## 1. Covariance and why we normalize it

Sample covariance:

cov(x, y) = Σ (xᵢ − x̄)(yᵢ − ȳ) / (n − 1)

Pearson correlation:

r = cov(x, y) / (sₓ · s_y)

Covariance measures whether two variables move together. When both are above their means (or both below), the product is positive. When one is above and one below, it is negative. Its size depends on the units: x in metres and y in kilograms gives metre-kilograms, and switching x to centimetres multiplies cov by 100. So covariances from different datasets can't be compared. Dividing by sₓ and s_y cancels the units, which makes r unitless and always in [−1, 1].

stateskol raises `ZeroVarianceError` if either variable has zero variance, because r would divide by zero. Raising is better than returning 0 or NaN, since a made-up value could be mistaken for "no correlation".

**Worked example (by hand):** x = [1,2,3,4,5], y = [2,4,5,4,5]. x̄ = 3, ȳ = 4. Σdx·dy = 6, Σdx² = 10, Σdy² = 6. cov = 6/4 = 1.5. r = 6/√60 = 0.774597. The package gives the same numbers.

## 2. The paired missing-data rule

stateskol uses **complete-case pairing**. If x or y is missing at a position, the whole pair is dropped. `paired_audit` reports how many pairs came in, how many were dropped, and which positions. For example, x = [1, 2, None, 4, 5] and y = [2, 4, 6, nan, 10] give n_in = 5, n_dropped = 2, n_kept = 3, dropped at positions [2, 3]. Series of different lengths raise `DimensionMismatchError`.

This inherits the rules in [[The Data Contract]]. Dropping pairs is only safe if the data is missing completely at random (see [[Missing Data Mechanisms]]). Otherwise the pairs that remain can give a biased r.

## 3. Why the naive formula fails

The naive one-pass formula is (Σxy − Σx·Σy/n) / (n − 1). Take x = 1e9 + [1,2,3,4] and y = 1e9 + [2,4,6,8]. Σxy is about 4 × 10¹⁸, but a double keeps only about 16 significant digits. The subtraction wipes out the digits that matter and returns 0.0. The exact covariance is 3.3333333333333335.

Chan, Golub & LeVeque (1983) extend Welford's method to co-moments. They update the running means and a running co-moment one observation at a time, so only small deviations are ever subtracted, never huge sums. `bivariate_online_update` does this in one pass. The two-pass formula (subtract the means first) also works, but needs two looks at the data.

## 4. Where r misleads

r measures only **linear** association.

1. Non-linear: y = x² on [−3, 3] gives r ≈ 0, yet y is fully determined by x. The two halves of the parabola cancel.
2. Leverage point: ten points give r ≈ 0.0000. Adding one point at (100, 100) raises r to 0.9985, because one extreme point dominates the means and sums of squares.
3. Anscombe's quartet: four datasets all give r = 0.816 (0.817 for IV). I is linear, II is a curve, III is a line with one outlier, IV is a vertical cluster with one leverage point.

![[simple_drawing.png]]

A correlation of 0 does not mean no pattern, and a correlation near 1 does not mean a real relationship. Plot the pairs first (Tukey, 1962).

## 5. Boundary behaviour

- Length mismatch → `DimensionMismatchError`
- Zero variance on x or y → `ZeroVarianceError`
- Empty or all-missing pairs → `EmptyDataError`
- Tied values are fine. An extreme outlier still keeps r inside [−1, 1].

## 6. Exercises (Ross §2.4–2.6)

## 6. Exercises (Ross §2.4–2.6)

**Answerable by these functions** (add exercise numbers: [ ])
- Building a frequency table or histogram for a small dataset, and reading off the counts, relative frequencies and cumulative frequencies (`frequency_table`, `histogram_bins`).
- Computing the sample covariance and Pearson r for a small set of paired data (`covariance`, `pearson_r`).
- Computing skewness and kurtosis to describe the shape of a distribution (`skewness`, `kurtosis`).
- Checking a hand calculation. The by-hand answer for x = [1,2,3,4,5], y = [2,4,5,4,5] (cov = 1.5, r = 0.774597) is reproduced by the package.

**Not answerable by these functions** (add exercise numbers: [ ])
- Any question asking whether one variable *causes* another. r describes association only, and a high r does not show cause.
- Predicting y from x, or finding a regression line. stateskol does not fit models.
- Rank-based association such as Spearman's correlation. The package only measures linear association.
- Questions about a population or a probability (for example, the chance that r exceeds some value). These need a distribution and a hypothesis test, not just descriptive statistics.
- Data with values missing not at random. Complete-case pairing can bias r, and the package reports the drop but cannot correct for it.

## 5. Boundary behaviour

- Length mismatch → `DimensionMismatchError`
- Zero variance on x or y → `ZeroVarianceError`
- Empty or all-missing pairs → `EmptyDataError`
- Tied values are fine. An extreme outlier still keeps r inside [−1, 1].

## 6. Exercises (Ross §2.4–2.6)

**Answerable by these functions:** WRITE_YOURS (e.g. frequency tables, covariance and r on a small paired dataset)
**Not answerable:** WRITE_YOURS (e.g. causation, rank correlation, regression lines)

A correlation of 0 does not mean no pattern, and a correlation near 1 does not mean a real relationship. Plot the pairs first (Tukey, 1962).
```

## 5. Boundary behaviour
```markdown

- Length mismatch → `DimensionMismatchError`
- Zero variance on x or y → `ZeroVarianceError`
- Empty or all-missing pairs → `EmptyDataError`
- Tied values are fine. An extreme outlier still keeps r inside [−1, 1].
```


## 6. Exercises (Ross §2.4–2.6)
```markdown

Answerable by these functions:WRITE_YOURS (e.g. frequency tables, covariance and r on a small paired dataset)
Not answerable: WRITE_YOURS (e.g. causation, rank correlation, regression lines)
```