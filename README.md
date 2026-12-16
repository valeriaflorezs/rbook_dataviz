# Wine Quality: Exploratory Data Analysis in R

**English** · [Español](README.es.md)

Exploratory and statistical analysis of the **Wine Quality** dataset (red "Vinho Verde" wines from Portugal) to find which physicochemical properties relate most to the quality score given by expert tasters. The analysis is published as an interactive book built with Bookdown.

**Read the book:** <https://valeriaflorezs.github.io/rbook_dataviz/>

## Goals

- Identify the chemical variables with the largest effect on the `quality` score.
- Describe each variable and its relationship with quality through univariate and bivariate analysis.
- Test whether medians differ across quality levels with non-parametric methods.

## Contents

| Chapter | Content | Techniques |
|---|---|---|
| Data loading | Structure, variable types, missing data | Cleaning and reshaping |
| Univariate analysis | The 12 variables (e.g. `fixed.acidity`, `pH`, `alcohol`) | Histograms and box plots, outliers |
| Bivariate analysis | Each key variable vs. `quality` | Scatter and comparison plots |
| Median differences | Comparison across quality groups | Normality and homoscedasticity tests, Kruskal–Wallis, post hoc comparisons |
| Linear correlation | All numeric variables | Spearman correlation matrix |

## Tech stack

R · Bookdown · ggplot2 · dplyr · tidyverse · GGally · corrplot · rstatix · coin · car · nortest · Amelia · GitHub Pages

## Data source

UCI Machine Learning Repository. Cortez, P., Cerdeira, A., Almeida, F., Matos, T., & Reis, J. (2009). *Modeling wine preferences by data mining from physicochemical properties*. Decision Support Systems, 47(4), 547–553.

## Getting started

Read the published book, or open `rbook_Wine.Rproj` in RStudio and build it with `bookdown::render_book("index.Rmd")`.

## Authors

- **Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
- Katherin Barrera López
- Laura Rivera Figueredo
