# firearm-analysis

**Research Question**

Among U.S. states from 2014 through 2024, were age-adjusted firearm
mortality rates different in years following a recorded restrictive
background-check law change compared with years following no such
change?

**EDA**

``` r

library(dplyr)
```


    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r

data("gunleg", package = "finalproject")
data("cdcfiremort", package = "finalproject")

# head(gunleg)
# head(cdcfiremort)
```

``` r

mortality <- cdcfiremort |>
  filter(Location %in% state.name, YEAR %in% 2014:2024) |>
  transmute(
    state = Location,
    year = YEAR,
    death_rate = Death.Rate
  )

law_changes <- gunleg |>
  filter(
    State %in% state.name,
    Law.Class == "background checks",
    Effect == "Restrictive",
    Effective.Date.Year %in% 2013:2023
  ) |>
  transmute(
    state = State,
    year = Effective.Date.Year + 1
  ) |>
  distinct(state, year) |>
  mutate(prior_year_change = 1)

firearm_data <- mortality |>
  left_join(law_changes, by = c("state", "year")) |>
  mutate(prior_year_change = coalesce(prior_year_change, 0))
```

``` r

firearm_data |>
  group_by(prior_year_change) |>
  summarise(
    state_years = n(),
    mean_death_rate = mean(death_rate),
    median_death_rate = median(death_rate),
    .groups = "drop"
  ) |>
  knitr::kable(digits = 2)
```

| prior_year_change | state_years | mean_death_rate | median_death_rate |
|------------------:|------------:|----------------:|------------------:|
|                 0 |         524 |           14.15 |              13.7 |
|                 1 |          26 |           11.36 |              11.4 |

The mean firearm mortality rate was 11.36 deaths per 100,000 residents
in state-years following a qualifying restrictive background-check
change and 14.15 in other state-years. This is an unadjusted comparison.

**Fit the linear regression model**

``` r

firearm_model <- lm(
  death_rate ~ prior_year_change + factor(state) + factor(year),
  data = firearm_data
)

# summary(firearm_model)
```

``` r

ref <- "prior_year_change"
estimate <- unname(coef(firearm_model)[ref])
interval <- confint(firearm_model, parm = ref, level = 0.95)

firearm_result <- data.frame(
  state_years = nobs(firearm_model),
  adjusted_difference = estimate,
  lower_95 = interval[1, 1],
  upper_95 = interval[1, 2]
)

knitr::kable(
  firearm_result,
  digits = 2,
  caption = "Adjusted difference in firearm deaths per 100,000 residents"
)
```

| state_years | adjusted_difference | lower_95 | upper_95 |
|------------:|--------------------:|---------:|---------:|
|         550 |                0.44 |    -0.13 |        1 |

Adjusted difference in firearm deaths per 100,000 residents {.table
.caption-top}

``` r

plot(firearm_model, which = 1)
```

![](firearm-analysis_files/figure-html/unnamed-chunk-7-1.png)

**Conclusion**

After adjusting for state and year, state-years following a restrictive
background-check law change had an estimated 0.44 more firearm deaths
per 100,000 residents with the 95% CI (−0.13, 1.00). The confidence
interval includes zero, indicating that the association was not
statistically significant at the 5% level.

The residual plot suggests possible unequal variance. Also, other
time-varying factors may also confound the association. Therefore, these
results should be interpreted cautiously, and causal conclusions cannot
be drawn from this observational analysis.
