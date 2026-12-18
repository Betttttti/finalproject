# waterborne-analysis

**Research Question**

Among recreational-water outbreaks reported to the CDC, did outbreaks
linked exclusively to treated water have different numbers of reported
illnesses than outbreaks linked exclusively to untreated water?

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

data("waterborne", package = "finalproject")
# head(waterborne)
# typeof(waterborne)
```

``` r

exposure_labels <- c(
  "Recreational water -- treated",
  "Recreational water -- untreated"
)

eligible <- Filter(function(list) {
  identical(list[["primary_mode"]], "Water") &&
    list[["water_exposure"]] %in% exposure_labels
}, waterborne)

outbreaks <- data.frame(
  report_id = vapply(eligible, function(x) x[[":id"]], character(1)),
  exposure = vapply(eligible, function(x) x[["water_exposure"]], character(1)),
  illnesses = vapply(eligible, function(x) as.numeric(x[["illnesses"]]), numeric(1)))

# outbreaks
# table(outbreaks$exposure)
# sum(duplicated(outbreaks$report_id))
```

``` r

outbreaks |>
  filter(!is.na(illnesses)) |>
  group_by(exposure) |>
  summarise(
    reports = n(),
    mean = mean(illnesses),
    median = median(illnesses)) |>
  knitr::kable(caption = "Reported illnesses per outbreak")
```

| exposure                       | reports |     mean | median |
|:-------------------------------|--------:|---------:|-------:|
| Recreational water – treated   |    1085 | 44.50323 |      8 |
| Recreational water – untreated |     361 | 40.90859 |     10 |

Reported illnesses per outbreak {.table .caption-top}

``` r

boxplot(
  illnesses ~ exposure,
  data = outbreaks,
  las = 1,
  mar = c(5, 17, 2, 1),
  xlab = "Reported illnesses per outbreak"
)
```

![](waterborne-analysis_files/figure-html/unnamed-chunk-5-1.png)

Reported illness counts were strongly right-skewed in both groups. Most
outbreaks had relatively few reported illnesses, while a small number
were much larger. The largest outbreaks appeared in the treated
recreational-water group, exceeding 5,000 illnesses. These extreme
values compress both boxes near the bottom of the plot, so the summary
table gives a clearer comparison of the means and medians. As shown in
the summary table, the treated-water group had a slightly higher mean
number of reported illnesses per outbreak (44.5 versus 40.9) and a lower
median (8 versus 10).

**Fit the linear regression model**

``` r

outbreaks$month <- vapply(eligible, function(x) as.integer(x[["month"]]), integer(1))
outbreaks$year <- vapply(eligible, function(x) as.integer(x[["year"]]), integer(1))
outbreaks$state <- vapply(eligible, function(x) x[["state"]], character(1))

season_by_month <- c(
  "Winter", "Winter", "Spring", "Spring", "Spring", "Summer",
  "Summer", "Summer", "Fall", "Fall", "Fall", "Winter"
)
outbreaks$season <- factor(season_by_month[outbreaks$month])
outbreaks$decade <- factor(10 * (outbreaks$year %/% 10))

region_by_state <- setNames(as.character(state.region), state.name)
region_by_state["District of Columbia"] <- "South"
outbreaks$region <- factor(region_by_state[outbreaks$state])
```

``` r

# Set untreated recreational water as the reference group.
outbreaks$exposure <- relevel(
  factor(outbreaks$exposure),
  ref = "Recreational water -- untreated"
)


water_lm <- lm(
  illnesses ~ exposure + season + decade + region,
  data = outbreaks,
  na.action = na.omit
)

summary(water_lm)
```


    Call:
    lm(formula = illnesses ~ exposure + season + decade + region,
        data = outbreaks, na.action = na.omit)

    Residuals:
       Min     1Q Median     3Q    Max
    -132.7  -49.5  -24.2    1.4 5609.9

    Coefficients:
                                          Estimate Std. Error t value Pr(>|t|)
    (Intercept)                             -6.117     77.464  -0.079   0.9371
    exposureRecreational water -- treated   26.627     16.993   1.567   0.1174
    seasonSpring                            28.139     24.977   1.127   0.2601
    seasonSummer                            47.538     22.472   2.115   0.0346 *
    seasonWinter                             1.969     27.241   0.072   0.9424
    decade1980                             -13.794     75.842  -0.182   0.8557
    decade1990                              34.665     75.223   0.461   0.6450
    decade2000                               5.483     74.014   0.074   0.9410
    decade2010                             -36.875     73.932  -0.499   0.6180
    decade2020                             -44.173     75.589  -0.584   0.5591
    regionNortheast                         20.543     21.554   0.953   0.3407
    regionSouth                              8.037     16.773   0.479   0.6319
    regionWest                              32.946     18.490   1.782   0.0750 .
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 251.9 on 1426 degrees of freedom
      (7 observations deleted due to missingness)
    Multiple R-squared:  0.01882,   Adjusted R-squared:  0.01056
    F-statistic: 2.279 on 12 and 1426 DF,  p-value: 0.007261

``` r

ref <- "exposureRecreational water -- treated"
estimate <- unname(coef(water_lm)[ref])
interval <- confint(water_lm, parm = ref, level = 0.95)

# Display the result.
result <- data.frame(
  comparison = "Treated vs. untreated",
  reports_used = nobs(water_lm),
  reports_omitted = nrow(outbreaks) - nobs(water_lm),
  adjusted_difference = estimate,
  lower_95 = interval[1, 1],
  upper_95 = interval[1, 2]
)

knitr::kable(
  result,
  digits = 2,
  caption = "Adjusted difference in mean reported illnesses per outbreak"
)
```

| comparison | reports_used | reports_omitted | adjusted_difference | lower_95 | upper_95 |
|:---|---:|---:|---:|---:|---:|
| Treated vs. untreated | 1439 | 7 | 26.63 | -6.71 | 59.96 |

Adjusted difference in mean reported illnesses per outbreak {.table
.caption-top}

``` r

plot(water_lm, which = 1)  # Residuals vs. fitted values
```

![](waterborne-analysis_files/figure-html/unnamed-chunk-8-1.png)

**Conclusion**

Among the 1,439 reported recreational-water outbreaks, treated-water
outbreaks had an estimated 26.63 more reported illnesses per outbreak on
average after adjustment for season, decade, and Census region. The 95%
confidence interval ranged from −6.71 to 59.96 illnesses per outbreak,
so the data are compatible with both a small decrease and a substantial
increase in mean outbreak size. The confidence interval includes zero,
indicating that the association was not statistically significant at the
5% level.

The residuals-versus-fitted plot shows that the model substantially
underestimated the size of a few large outbreaks and produced negative
fitted counts for some reports. The uneven spread of the residuals also
raises concern about the constant-variance assumption used for the
linear regression.
