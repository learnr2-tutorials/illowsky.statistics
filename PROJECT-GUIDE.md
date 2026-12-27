# Project guide: illowsky.statistics

`illowsky.statistics` is a learnr2 tutorial package with one tutorial
per chapter of OpenStax *Introductory Statistics* (2nd edition) by
Barbara Illowsky and Susan Dean, teaching sampling, descriptive
summaries, probability, discrete and continuous random variables, the
normal distribution and Central Limit Theorem, confidence intervals,
one- and two-sample hypothesis testing, chi-square tests, linear
regression, and one-way ANOVA in R.

## Read first: making-tutorials

The rules for every tutorial live in
**[learnr2-tutorials/making-tutorials](https://github.com/learnr2-tutorials/making-tutorials)**
(locally:
[`../making-tutorials/`](https://learnr2-tutorials.github.io/making-tutorials/)):
its
[guide](https://github.com/learnr2-tutorials/making-tutorials/blob/main/guide.md)
and [style
rules](https://github.com/learnr2-tutorials/making-tutorials/blob/main/style.md).
Read them first. They are the default wherever this file is silent.

## The source

**[*Introductory
Statistics*](https://openstax.org/details/books/introductory-statistics-2e)**
(2nd edition) by Barbara Illowsky and Susan Dean. Its CNXML source is
[openstax/osbooks-introductory-statistics-bundle](https://github.com/openstax/osbooks-introductory-statistics-bundle),
with 13 chapters published online at
`https://openstax.org/books/introductory-statistics-2e/pages/<N>-introduction`.

**License: [CC BY-NC-SA
4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)**, as stated in
the 2nd edition Preface on OpenStax. Acknowledge in the last paragraph
of each tutorial’s Summary with:
`Many sentences in this tutorial come from the chapter, used under the book's [CC BY-NC-SA 4.0 license](https://creativecommons.org/licenses/by-nc-sa/4.0/).`

Each chapter’s tutorial:

| \# | Directory | Chapter |
|----|----|----|
| 1 | `sampling-and-data` | [Sampling and Data](https://openstax.org/books/introductory-statistics-2e/pages/1-introduction) |
| 2 | `descriptive-statistics` | [Descriptive Statistics](https://openstax.org/books/introductory-statistics-2e/pages/2-introduction) |
| 3 | `probability-topics` | [Probability Topics](https://openstax.org/books/introductory-statistics-2e/pages/3-introduction) |
| 4 | `discrete-random-variables` | [Discrete Random Variables](https://openstax.org/books/introductory-statistics-2e/pages/4-introduction) |
| 5 | `continuous-variables` | [Continuous Random Variables](https://openstax.org/books/introductory-statistics-2e/pages/5-introduction) |
| 6 | `normal-distribution` | [The Normal Distribution](https://openstax.org/books/introductory-statistics-2e/pages/6-introduction) |
| 7 | `central-limit-theorem` | [The Central Limit Theorem](https://openstax.org/books/introductory-statistics-2e/pages/7-introduction) |
| 8 | `confidence-intervals` | [Confidence Intervals](https://openstax.org/books/introductory-statistics-2e/pages/8-introduction) |
| 9 | `one-sample-testing` | [Hypothesis Testing with One Sample](https://openstax.org/books/introductory-statistics-2e/pages/9-introduction) |
| 10 | `two-sample-testing` | [Hypothesis Testing with Two Samples](https://openstax.org/books/introductory-statistics-2e/pages/10-introduction) |
| 11 | `chi-square-distribution` | [The Chi-Square Distribution](https://openstax.org/books/introductory-statistics-2e/pages/11-introduction) |
| 12 | `linear-regression` | [Linear Regression and Correlation](https://openstax.org/books/introductory-statistics-2e/pages/12-introduction) |
| 13 | `f-distribution-and-anova` | [F Distribution and One-Way ANOVA](https://openstax.org/books/introductory-statistics-2e/pages/13-introduction) |

## What this package sets

- **Package name:** `illowsky.statistics` takes lead author Barbara
  Illowsky’s surname and `statistics` from *Introductory Statistics*.
- **R, not TI-83/84 calculators.** Where the book demonstrates TI-83+/84
  calculator keystrokes (`normalcdf`, `invNorm`, `TInterval`,
  `1-PropZTest`, `LinRegTTest`), our tutorials implement every example
  and simulation in R with **tidyverse**, **broom**, and base
  distribution functions
  ([`pnorm()`](https://rdrr.io/r/stats/Normal.html),
  [`qnorm()`](https://rdrr.io/r/stats/Normal.html),
  [`t.test()`](https://rdrr.io/r/stats/t.test.html),
  [`prop.test()`](https://rdrr.io/r/stats/prop.test.html),
  [`chisq.test()`](https://rdrr.io/r/stats/chisq.test.html),
  [`lm()`](https://rdrr.io/r/stats/lm.html),
  [`aov()`](https://rdrr.io/r/stats/aov.html)). Never copy calculator
  button instructions.
- **Help-page exercises:** each of the first two tutorials (Chapters 1
  and 2) has exactly one help-page exercise (`?<dataset_or_function>`);
  Chapters 3 to 13 have none.
- **Voice questions:** every tutorial has three
  (`allow_audio = TRUE, allow_text = FALSE, max_seconds = 45`), usually
  one after each topic’s finished plot and one on a recent knowledge
  drop. The Introduction tells students to open the tutorial in Chrome
  or Edge.

## Departures from the guide

None.
