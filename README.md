# An Introduction to Statistical Learning: R Labs

> Worked labs and notes in R for *An Introduction to Statistical Learning* (James, Witten, Hastie, Tibshirani).

## Contents

| Chapter | Topics |
|---|---|
| [CH2](CH2/AISL-Chapter-2.Rmd) | R basics: vectors, matrices, indexing, graphics, loading data (`Auto` dataset) |
| [CH3](CH3/AISL-Chapter-3.Rmd) | Linear regression: simple and multiple regression, interaction terms, non-linear transformations, qualitative predictors, writing functions |
| [CH4](CH4/AISL-Chapter-4.Rmd) | Classification on the `Smarket` and `Caravan` data: logistic regression, LDA, QDA, naive Bayes, KNN, Poisson regression |

## How to run

Open any `.Rmd` file in RStudio and knit it, or run the chunks interactively. Install the packages used in the labs first:

```r
install.packages(c("ISLR2", "MASS", "car", "class", "e1071"))
```

## Reference

James, G., Witten, D., Hastie, T., & Tibshirani, R. *An Introduction to Statistical Learning*. Springer. Free at [statlearning.com](https://www.statlearning.com/).
