
<!-- README.md is generated from README.Rmd. Edit ONLY this file if you need to make a change in README.md. But, after you edit it, you run `rmarkdown::render("README.Rmd")` in order to create the new README.md, which is the thing which is actually used. -->

# OpenStax Introductory Statistics (2e) Tutorials

<!-- badges: start -->

[![R build
status](https://github.com/learnr2-tutorials/illowsky.statistics/workflows/R-CMD-check/badge.svg)](https://github.com/learnr2-tutorials/illowsky.statistics/actions)
<!-- badges: end -->

Package website:
<https://learnr2-tutorials.github.io/illowsky.statistics/>

## About this package

**illowsky.statistics** is a collection of tutorials, one per chapter,
accompanying OpenStax [*Introductory
Statistics*](https://openstax.org/details/books/introductory-statistics-2e)
(2nd edition) by Barbara Illowsky and Susan Dean. Students work through
each chapter’s examples and concepts in R rather than on a graphing
calculator, using AI to build an analysis in their own Quarto document.
Built with **[learnr2](https://github.com/PPBDS/learnr2)**: each
tutorial is a Quarto document rendered to a static web page.

## Installation

Install the development version from [GitHub](https://github.com/) with:

``` r
remotes::install_github("learnr2-tutorials/illowsky.statistics", dependencies = TRUE)
```

## Suggested paths

- **Full introductory sequence:** Tutorials 1 through 13 in order across
  descriptive statistics, probability, random variables, sampling
  distributions, confidence intervals, hypothesis testing, chi-square
  tests, linear regression, and one-way ANOVA.
- **Probability and distributions module:** Tutorials 3 through 7 for
  discrete, continuous, normal, and Central Limit Theorem foundations.
- **Applied inference and regression:** Tutorials 8 through 13 for
  courses moving rapidly from interval estimation into one- and
  two-sample tests, contingency tables, regression, and ANOVA.

## Tutorials

    learnr2::run_tutorial(name = "sampling-and-data",
                         package = "illowsky.statistics")

- *Sampling and Data* (“sampling-and-data”). Chapter 1.
- *Descriptive Statistics* (“descriptive-statistics”). Chapter 2.
- *Probability Topics* (“probability-topics”). Chapter 3.
- *Discrete Random Variables* (“discrete-random-variables”). Chapter 4.
- *Continuous Random Variables* (“continuous-variables”). Chapter 5.
- *The Normal Distribution* (“normal-distribution”). Chapter 6.
- *The Central Limit Theorem* (“central-limit-theorem”). Chapter 7.
- *Confidence Intervals* (“confidence-intervals”). Chapter 8.
- *Hypothesis Testing with One Sample* (“one-sample-testing”). Chapter
  9.
- *Hypothesis Testing with Two Samples* (“two-sample-testing”). Chapter
  10.
- *The Chi-Square Distribution* (“chi-square-distribution”). Chapter 11.
- *Linear Regression and Correlation* (“linear-regression”). Chapter 12.
- *F Distribution and One-Way ANOVA* (“f-distribution-and-anova”).
  Chapter 13.
