---
title: "Discrete Count Models: Poisson vs Negative Binomial"
author: Yeabsira Tesfaye
status: draft
tags:
  - stateskol
  - week-6
  - poisson
  - negative-binomial
  - over-dispersion
---

# Discrete Count Models: Poisson vs Negative Binomial

## The idea in one sentence
A Poisson count has its variance equal to its mean. Real counts often vary more than that, and the Negative Binomial is the usual fix.

## 1. The Poisson model
Use it for counting events that happen at a steady average rate: calls per hour, typos per page.

- Parameter: mu > 0, the average number of events.
- Possible values: k = 0, 1, 2, ...
- Probability: P(X = k) = e^(-mu) * mu^k / k!
- Mean = mu. Variance = mu.

That last line is called **equi-dispersion**: mean and variance are the same number. It is the one thing a Poisson model cannot bend on.

## 2. Why real data breaks it
The Poisson model assumes every hour (or page, or person) has the same rate mu. In real life the rate changes: some hours are busy, some are quiet. When the rate itself varies, the counts spread out more than a Poisson allows. Variance becomes bigger than the mean. This is called **over-dispersion**.

A quick check: divide the sample variance by the sample mean. Near 1 is fine for Poisson. Much bigger than 1 means over-dispersion.

## 3. Where the Negative Binomial comes from
Greenwood and Yule (1920) gave a simple story:

1. Each hour has its own rate L, and L is random. Model it as Gamma with shape r and rate b.
2. Given L, the count is Poisson(L).
3. Mix over all the values of L.

Adding up (integrating) gives a Negative Binomial:

P(X = k) = C(k + r - 1, k) * p^r * (1 - p)^k, with p = b / (1 + b)

In the convention of the Stateskol brief, this counts **failures before the r-th success**, so k starts at 0.

Mean and variance (using mean = mu = r / b):

- Mean = r(1 - p) / p = mu
- Variance = r(1 - p) / p^2 = mu + mu^2 / r

So the variance is the Poisson variance (mu) plus an extra piece mu^2 / r. A small r means a lot of extra spread. When r gets very large the extra piece goes to 0 and the Negative Binomial looks like a Poisson.

To get a given mean mu with a chosen r, use p = r / (r + mu).

## 4. One solved problem
Same mean 5 for both models. Take r = 2 for the Negative Binomial.

Step 1: p = r / (r + mu) = 2 / 7.
Step 2: Variance = mu + mu^2 / r = 5 + 25/2 = 17.5. For Poisson it is 5.
Step 3: Probability of zero events.
- Poisson: e^(-5) = 0.00674
- Negative Binomial: p^r = (2/7)^2 = 4/49 = 0.08163
Step 4: Probability of 15 or more events (computed from the exact formulas).
- Poisson: 0.00023
- Negative Binomial: 0.034, about 150 times larger.

Meaning: the Negative Binomial puts more weight on both quiet hours (zero) and extreme hours (15 or more), and less in the middle (k = 3 to 8). See the diagram.

![[overdispersion_diagram.tldr]]

I also checked step 1 and 2 by simulation: drawing a Gamma rate and then a Poisson count 200,000 times gave mean 5.006 and variance 17.6, and the shares of 0, 1, 2 events matched the formula to about 0.001.

## 5. Poisson as the limit of the Binomial
If n is large and the chance p is small, with n * p = mu fixed, then Binomial(n, p) is close to Poisson(mu). Example for mu = 5: P(X = 5) is 0.18002 for Binomial(100, 0.05) and 0.17547 for Poisson(5). The code tests this: the total difference between the two distributions gets smaller as n grows (0.0126 at n = 100, 0.0012 at n = 1000).

## References
- Ross, *A First Course in Probability*, section 5.2 (Poisson random variable).
- Greenwood, M. and Yule, G. U. (1920). An inquiry into the nature of frequency distributions representative of multiple happenings. *Journal of the Royal Statistical Society*, 83(2), 255-279.
- Stateskol Week 6 brief (parameter conventions).

Note: the Negative Binomial is not in my copy of Ross apart from one exercise, so section 3 is from Greenwood and Yule and the brief, not from Ross.
