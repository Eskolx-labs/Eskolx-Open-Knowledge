---
title: "Continuous Distributions: Density Functions vs Mass Functions"
author: Yeabsira
status: draft
tags:
  - stateskol
  - week-7
  - continuous
  - pdf
  - normal
  - standardization
---

# Continuous Distributions: Density Functions vs Mass Functions

## The idea in one sentence
For a discrete variable the function *is* a probability. For a continuous variable the function is a **density**, and probability is the **area** under it.

## 1. Mass function (discrete)
The mass function p(k) = P(X = k) answers "how likely is exactly k?". Every value is between 0 and 1, and all of them add up to 1. This is what `pmf` does in the Binomial and Poisson classes.

## 2. Density function (continuous)
A continuous variable can take any value in an interval, for example a waiting time or a height. Ross (section 4.2) defines it like this: X is continuous if there is a function f(x) >= 0 such that for any set B

P(X in B) = integral of f(x) over B.

f is the **probability density function** (`pdf`). Two facts follow straight from this definition.

**Fact 1: P(X = a) = 0 for every single a.** Put a = b in P(a <= X <= b) = integral from a to b of f(x) dx. An area of zero width is zero. Ross states this in section 4.2. So "the chance of exactly 5.000000..." is 0, and only intervals have probability.

**Fact 2: f(x) can be bigger than 1.** f is not a probability, it is probability per unit length. If X is uniform on [0, 0.1], the total area must be 1 and the width is only 0.1, so the height is 1 / 0.1 = 10. No rule says the height has to stay below 1. Only the area has to equal 1.

|                      | discrete    | continuous               |
| -------------------- | ----------- | ------------------------ |
| function             | pmf p(k)    | pdf f(x)                 |
| is it a probability? | yes         | no, it is a density      |
| value range          | 0 to 1      | 0 to anything            |
| P(X = a)             | p(a)        | 0                        |
| probability of a set | add p(k)    | integrate f(x), the area |
| `cdf(x)`             | running sum | running area             |

![[density_vs_mass_diagram.tldr]]

`cdf`, `sf` and `ppf` mean the same thing in both cases, which is why the Stateskol interface can share them. Only `pmf` becomes `pdf`.

## 3. The Normal density
X ~ N(mu, sigma^2) has the density (Ross section 5.5)

f(x) = exp( -(x - mu)^2 / (2 sigma^2) ) / ( sigma * sqrt(2 pi) )

In the code, `loc` is mu and `scale` is sigma. The curve is a bell, symmetric about mu: f(mu - d) = f(mu + d). Its highest point is at x = mu and equals 1 / (sigma * sqrt(2 pi)), about 0.399 / sigma. Mean = mu, variance = sigma^2.

Notice the height is 0.399 / sigma. With sigma = 0.1 the peak is 3.99, again above 1.

## 4. The standard normal transformation
Ross (section 5.5): if X is N(mu, sigma^2), then

Z = (X - mu) / sigma

is N(0, 1), the standard normal. Why this matters: every normal probability can be turned into a standard normal one,

P(X < b) = P( Z < (b - mu) / sigma ).

So one function, Phi (the standard normal cdf), is enough for all normals. For the density the same idea reads f_{mu,sigma}(x) = f_{0,1}(z) / sigma. The division by sigma is there because stretching the axis by sigma must squash the height by sigma to keep the area equal to 1.

## 5. One solved problem
X ~ N(2, 3). So mu = 2, sigma = 3.

Step 1, the standard score of 5: z = (5 - 2) / 3 = 1.
Step 2, the density at 5: f(5) = f_{0,1}(1) / 3 = 0.24197... / 3 = 0.08066 (not a probability).
Step 3, a probability: P(X <= 5) = Phi(1) = 0.84134.
Step 4, between -1 and 5: z goes from (-1 - 2)/3 = -1 to 1, so P = Phi(1) - Phi(-1) = 0.84134 - 0.15866 = 0.68269. This is the familiar "about 68 percent within one sigma".
Step 5, density against probability. Take a thin interval of width w around 5:

| width w | P(5 - w/2 <= X <= 5 + w/2) | f(5) * w |
|---|---|---|
| 1 | 0.080656 | 0.080657 |
| 0.1 | 0.0080657 | 0.0080657 |
| 0.01 | 0.00080657 | 0.00080657 |
| 0.001 | 0.000080657 | 0.000080657 |

As the width shrinks, the probability goes to 0 (Fact 1) and probability divided by width goes to f(5). That is exactly what "density" means.

All values were computed with 60-digit arithmetic, and the package reproduces the density values (the code tests check f(5) = 0.08065690817304778 and the area under the curve).

## 6. What Core B code does with it
`Normal(loc, scale).pdf(x)` evaluates the formula above. Tests check hand-worked values, symmetry, the peak, that the total area is 1 (adding thin strips), and that the moments come out of the density. The `cdf` and `ppf` need the numerical algorithms of Cody (1969) and Wichura (1988). Those are covered in the notes of the Numerics lanes.
week 7 code pr link: [Core B the Normal class with its density by yeab-sira1 · Pull Request #37 · Eskolx-labs/stateskol](https://github.com/Eskolx-labs/stateskol/pull/37)
## References
- Ross, *A First Course in Probability*: section 4.2 (types of random variables, density, P(X = a) = 0), section 5.4 (uniform), section 5.5 (normal, standardization). Section numbers are from my copy.
- Stateskol Week 7 brief.
