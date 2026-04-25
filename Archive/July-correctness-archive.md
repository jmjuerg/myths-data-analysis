---
title: "Under Construction"
author: "Jennifer McGee"
date: "2025-05-12"
output:
  word_document: 
   keep_md: true
  pdf_document: default
  html_document: default
---

## Introduction

This version of the analysis reverse-codes all verified **true myths** so that higher positive certainty scores uniformly reflect **greater endorsement of false beliefs**. This simplifies scoring and interpretation for our goal: understanding why people hold onto psychological misconceptions.

## Load Packages and Data


## Helper Functions


## Reverse-Code True Myths and Define Non-Filler Columns


## Define Psychology Exposure Groups

```
## 
## ### How Psychology Exposure Was Coded
## 
## Participants were assigned to one of five mutually exclusive groups:
## 
## - **Psych Major**: Psychology majors with 3+ psychology courses
## - **Neuro Major**: Neuroscience majors with 3+ psychology courses
## - **High Exposure**: Non-psych/neuro majors with 3+ psychology courses
## - **Some Exposure**: 1–2 psychology courses, any major
## - **No Exposure**: 0 psychology courses
```



Table: Psychology Exposure Groups: Counts and Percentages

|Psych_Exposure |   n| Percent|
|:--------------|---:|-------:|
|High Exposure  | 108|   11.92|
|Neuro Major    |   9|    0.99|
|No Exposure    |  86|    9.49|
|Psych Major    | 265|   29.25|
|Some Exposure  | 438|   48.34|
## Long Certainty

## Participant-Level Summaries

##Testing

```
## # A tibble: 10 × 3
##       id Accuracy_IDK_excluded Accuracy_IDK_included
##    <int>                 <dbl>                 <dbl>
##  1     1                 0.277                 0.188
##  2     2                 0.512                 0.304
##  3     3                 0.578                 0.377
##  4     4                 0.6                   0.435
##  5     5                 0.458                 0.391
##  6     6                 0.709                 0.565
##  7     7                 0.679                 0.522
##  8     8                 0.305                 0.261
##  9     9                 0.65                  0.565
## 10    10                 0.6                   0.478
```
## Participant Demographics

Table: Gender Distribution

|Category          | Count|Percentage.Var1   | Percentage.Freq|
|:-----------------|-----:|:-----------------|---------------:|
|Female            |   667|Female            |           73.62|
|Male              |   199|Male              |           21.96|
|Non-binary        |    29|Non-binary        |            3.20|
|Other             |     3|Other             |            0.33|
|Prefer not to say |     7|Prefer not to say |            0.77|
|NA                |     1|NA                |            0.11|



Table: Race Distribution

|Category                          | Count|Percentage.Var1                   | Percentage.Freq|
|:---------------------------------|-----:|:---------------------------------|---------------:|
|American Indian/Alaska Native     |     3|American Indian/Alaska Native     |            0.33|
|Asian/Asian American              |   103|Asian/Asian American              |           11.37|
|Black/African American            |    50|Black/African American            |            5.52|
|Multi-racial                      |    63|Multi-racial                      |            6.95|
|Native Hawaiian/Pacific Islander  |     3|Native Hawaiian/Pacific Islander  |            0.33|
|Prefer not to say                 |    10|Prefer not to say                 |            1.10|
|Some other race                   |    43|Some other race                   |            4.75|
|White/Caucasian/European American |   630|White/Caucasian/European American |           69.54|
|NA                                |     1|NA                                |            0.11|



Table: Hispanic Identity Distribution

|Category          | Count|Percentage.Var1   | Percentage.Freq|
|:-----------------|-----:|:-----------------|---------------:|
|No                |   747|No                |           82.45|
|Prefer not to say |     5|Prefer not to say |            0.55|
|Yes               |   153|Yes               |           16.89|
|NA                |     1|NA                |            0.11|



Table: College Name Distribution

|Category                       | Count|Percentage.Var1                | Percentage.Freq|
|:------------------------------|-----:|:------------------------------|---------------:|
|Bridgewater State University   |   120|Bridgewater State University   |           13.25|
|California Baptist University  |    91|California Baptist University  |           10.04|
|Carthage College               |    28|Carthage College               |            3.09|
|Creighton University           |    99|Creighton University           |           10.93|
|University of Michigan         |   154|University of Michigan         |           17.00|
|University of Minnesota Duluth |    17|University of Minnesota Duluth |            1.88|
|University of South Florida    |   175|University of South Florida    |           19.32|
|Western Kentucky University    |   222|Western Kentucky University    |           24.50|



Table: School Year Distribution

|Category                    | Count|Percentage.Var1             | Percentage.Freq|
|:---------------------------|-----:|:---------------------------|---------------:|
|Fifth-year or beyond        |    34|Fifth-year or beyond        |            3.75|
|First-year student/Freshman |   304|First-year student/Freshman |           33.55|
|Fourth-year student/Senior  |   169|Fourth-year student/Senior  |           18.65|
|Second-year/Sophomore       |   206|Second-year/Sophomore       |           22.74|
|Third-year student/Junior   |   189|Third-year student/Junior   |           20.86|
|NA                          |     4|NA                          |            0.44|

## Summary Statistics: Psych Courses, GPA, Age

Table: Summary Statistics for Key Variables

|Variable          |  Mean|   SD| Min|  Max| Missing|
|:-----------------|-----:|----:|---:|----:|-------:|
|Num.psych.courses |  2.69| 2.09|   0|  6.0|       5|
|GPA               |  3.48| 0.53|   0|  4.9|      78|
|Age               | 21.17| 5.19|  17| 58.0|       8|

## Filler Myth Analysis

Table: Filler Myths: Accuracy, Certainty, and IDK Rates

| Myth| EndorsementRate| Accuracy| Avg_Certainty| IDK_Count| IDK_Percentage|
|----:|---------------:|--------:|-------------:|---------:|--------------:|
|   63|           98.43|     1.57|          2.25|        22|           2.80|
|   65|            3.19|    96.81|         -2.62|        33|           4.20|
|   70|           43.04|    56.96|         -0.55|       304|          38.73|
|   73|           10.19|    89.81|         -2.24|        34|           4.20|
|   74|            4.27|    95.73|         -2.69|        12|           1.48|
|   75|           97.09|     2.91|          2.62|        18|           2.22|
|   76|            2.15|    97.85|         -2.84|        19|           2.35|
|   77|            5.84|    94.16|         -2.41|        90|          11.12|
|   78|           95.62|     4.38|          2.10|        78|           9.64|
|   79|           96.44|     3.56|          2.21|        22|           2.72|
|   80|           94.44|     5.56|          1.90|       180|          22.25|

# Myths Analysis

Table: Non-Filler Myths: Accuracy, Certainty, and IDK Rates

| Myth| EndorsementRate| Accuracy| Avg_Certainty| IDK_Count| IDK_Percentage|
|----:|---------------:|--------:|-------------:|---------:|--------------:|
|    1|           93.74|     6.26|          1.84|       106|          13.37|
|    2|           93.24|     6.76|          1.67|       157|          19.80|
|    3|           90.34|     9.66|          1.43|       141|          17.78|
|    4|           77.99|    22.01|          1.07|       175|          22.07|
|    5|           44.57|    55.43|         -0.46|       526|          66.33|
|    6|           44.35|    55.65|         -0.31|       323|          40.78|
|    7|           14.78|    85.22|         -1.76|        76|           9.58|
|    8|           28.68|    71.32|         -1.11|       128|          16.12|
|    9|           11.41|    88.59|         -1.79|       118|          14.88|
|   10|           43.96|    56.04|         -0.44|       313|          39.47|
|   11|           30.06|    69.94|         -1.02|       113|          14.21|
|   12|           71.29|    28.71|          0.71|       182|          22.89|
|   13|           88.25|    11.75|          1.66|        97|          12.20|
|   14|           55.76|    44.24|          0.05|       153|          19.25|
|   15|           90.87|     9.13|          1.97|        40|           5.03|
|   16|           31.91|    68.09|         -0.90|       116|          14.57|
|   17|           62.84|    37.16|          0.34|       134|          16.83|
|   18|           91.87|    91.87|          1.80|        94|          11.82|
|   19|           17.97|    82.03|         -1.62|       166|          20.88|
|   20|           33.23|    66.77|         -0.87|       172|          21.64|
|   21|           45.19|    45.19|         -0.27|       153|          19.20|
|   22|           77.82|    22.18|          0.85|       274|          34.38|
|   23|           24.62|    24.62|         -0.89|       269|          33.75|
|   24|           64.12|    64.12|          0.56|       443|          55.58|
|   25|           86.17|    13.83|          1.19|       197|          24.72|
|   26|           46.05|    46.05|         -0.27|       265|          33.25|
|   27|           52.25|    47.75|         -0.09|       152|          19.07|
|   28|           30.94|    69.06|         -1.03|       102|          12.80|
|   29|           41.92|    58.08|         -0.63|       215|          26.98|
|   30|           64.54|    35.46|          0.43|       140|          17.57|
|   31|           68.00|    32.00|          0.52|       178|          22.17|
|   32|           56.76|    56.76|          0.27|       278|          34.62|
|   33|           71.37|    28.63|          0.86|       115|          14.32|
|   34|            6.28|    93.72|         -2.21|        70|           8.72|
|   35|           52.95|    47.05|          0.09|       262|          32.59|
|   36|           63.12|    63.12|          0.33|       380|          47.32|
|   37|           37.10|    62.90|         -0.77|       300|          37.31|
|   38|           75.49|    75.49|          1.01|       187|          23.29|
|   39|           27.08|    27.08|         -0.92|       179|          22.29|
|   40|           44.78|    55.22|         -0.42|       305|          37.98|
|   41|           84.29|    15.71|          1.38|       204|          25.63|
|   42|           42.86|    57.14|         -0.46|       278|          34.92|
|   43|           43.50|    56.50|         -0.45|       327|          41.08|
|   44|           87.42|    12.58|          1.25|       176|          22.11|
|   45|           94.84|    94.84|          2.00|        79|           9.92|
|   46|           41.83|    58.17|         -0.38|       117|          14.70|
|   47|           57.67|    57.67|          0.26|       170|          21.36|
|   48|           76.03|    23.97|          0.98|        91|          11.43|
|   49|           12.57|    12.57|         -1.52|       271|          34.05|
|   50|           77.36|    22.64|          0.83|       244|          30.65|
|   51|           59.27|    40.73|          0.24|       300|          37.69|
|   52|           74.28|    25.72|          0.65|       345|          43.34|
|   53|           29.47|    70.53|         -0.98|       287|          36.06|
|   54|           94.76|    94.76|          1.63|       166|          20.85|
|   55|           86.94|    86.94|          1.38|       176|          22.11|
|   56|           86.12|    86.12|          1.40|       126|          15.83|
|   57|           59.49|    59.49|          0.31|       290|          36.43|
|   58|           87.43|    87.43|          1.63|       120|          15.08|
|   59|           22.52|    77.48|         -0.99|       272|          34.17|
|   60|           86.51|    86.51|          1.50|       188|          23.62|
|   61|           49.08|    50.92|         -0.25|        82|          10.45|
|   62|            8.47|    91.53|         -2.21|       136|          17.32|
|   64|           55.84|    44.16|          0.06|       401|          51.02|
|   66|           83.79|    16.21|          1.41|       131|          16.69|
|   67|           19.40|    80.60|         -0.99|       450|          57.32|
|   68|           57.44|    42.56|          0.24|       348|          44.33|
|   69|           71.56|    28.44|          0.88|       138|          17.58|
|   71|           94.82|     5.18|          1.81|       133|          16.44|
|   72|           58.95|    41.05|          0.29|       178|          22.00|

##Top 10 lists

Table: Top 10 Most Endorsed Myths

| Myth| EndorsementRate| Accuracy| Avg_Certainty| IDK_Count| IDK_Percentage|
|----:|---------------:|--------:|-------------:|---------:|--------------:|
|   45|           94.84|    94.84|          2.00|        79|           9.92|
|   71|           94.82|     5.18|          1.81|       133|          16.44|
|   54|           94.76|    94.76|          1.63|       166|          20.85|
|    1|           93.74|     6.26|          1.84|       106|          13.37|
|    2|           93.24|     6.76|          1.67|       157|          19.80|
|   18|           91.87|    91.87|          1.80|        94|          11.82|
|   15|           90.87|     9.13|          1.97|        40|           5.03|
|    3|           90.34|     9.66|          1.43|       141|          17.78|
|   13|           88.25|    11.75|          1.66|        97|          12.20|
|   58|           87.43|    87.43|          1.63|       120|          15.08|



Table: Top 10 Least Endorsed Myths

| Myth| EndorsementRate| Accuracy| Avg_Certainty| IDK_Count| IDK_Percentage|
|----:|---------------:|--------:|-------------:|---------:|--------------:|
|   34|            6.28|    93.72|         -2.21|        70|           8.72|
|   62|            8.47|    91.53|         -2.21|       136|          17.32|
|    9|           11.41|    88.59|         -1.79|       118|          14.88|
|   49|           12.57|    12.57|         -1.52|       271|          34.05|
|    7|           14.78|    85.22|         -1.76|        76|           9.58|
|   19|           17.97|    82.03|         -1.62|       166|          20.88|
|   67|           19.40|    80.60|         -0.99|       450|          57.32|
|   59|           22.52|    77.48|         -0.99|       272|          34.17|
|   23|           24.62|    24.62|         -0.89|       269|          33.75|
|   39|           27.08|    27.08|         -0.92|       179|          22.29|



Table: Top 10 Most Confidently Endorsed Myths

| Myth| EndorsementRate| Accuracy| Avg_Certainty| IDK_Count| IDK_Percentage|
|----:|---------------:|--------:|-------------:|---------:|--------------:|
|   45|           94.84|    94.84|          2.00|        79|           9.92|
|   15|           90.87|     9.13|          1.97|        40|           5.03|
|    1|           93.74|     6.26|          1.84|       106|          13.37|
|   71|           94.82|     5.18|          1.81|       133|          16.44|
|   18|           91.87|    91.87|          1.80|        94|          11.82|
|    2|           93.24|     6.76|          1.67|       157|          19.80|
|   13|           88.25|    11.75|          1.66|        97|          12.20|
|   54|           94.76|    94.76|          1.63|       166|          20.85|
|   58|           87.43|    87.43|          1.63|       120|          15.08|
|   60|           86.51|    86.51|          1.50|       188|          23.62|



Table: Top 10 Myths with Highest IDK Percentage

| Myth| EndorsementRate| Accuracy| Avg_Certainty| IDK_Count| IDK_Percentage|
|----:|---------------:|--------:|-------------:|---------:|--------------:|
|    5|           44.57|    55.43|         -0.46|       526|          66.33|
|   67|           19.40|    80.60|         -0.99|       450|          57.32|
|   24|           64.12|    64.12|          0.56|       443|          55.58|
|   64|           55.84|    44.16|          0.06|       401|          51.02|
|   36|           63.12|    63.12|          0.33|       380|          47.32|
|   68|           57.44|    42.56|          0.24|       348|          44.33|
|   52|           74.28|    25.72|          0.65|       345|          43.34|
|   43|           43.50|    56.50|         -0.45|       327|          41.08|
|    6|           44.35|    55.65|         -0.31|       323|          40.78|
|   10|           43.96|    56.04|         -0.44|       313|          39.47|



Table: Top 10 Myths with Lowest IDK Percentage

| Myth| EndorsementRate| Accuracy| Avg_Certainty| IDK_Count| IDK_Percentage|
|----:|---------------:|--------:|-------------:|---------:|--------------:|
|   15|           90.87|     9.13|          1.97|        40|           5.03|
|   34|            6.28|    93.72|         -2.21|        70|           8.72|
|    7|           14.78|    85.22|         -1.76|        76|           9.58|
|   45|           94.84|    94.84|          2.00|        79|           9.92|
|   61|           49.08|    50.92|         -0.25|        82|          10.45|
|   48|           76.03|    23.97|          0.98|        91|          11.43|
|   18|           91.87|    91.87|          1.80|        94|          11.82|
|   13|           88.25|    11.75|          1.66|        97|          12.20|
|   28|           30.94|    69.06|         -1.03|       102|          12.80|
|    1|           93.74|     6.26|          1.84|       106|          13.37|


## Regression Model: Predicting Endorsement Score

```
## 
## Call:
## lm(formula = mean_endorsement ~ Num.psych.courses + GPA + Gender + 
##     Race + Age, data = df)
## 
## Residuals:
##      Min       1Q   Median       3Q      Max 
## -2.50701 -0.35600 -0.00787  0.31773  2.34267 
## 
## Coefficients:
##                                        Estimate Std. Error t value Pr(>|t|)    
## (Intercept)                            1.774150   0.439843   4.034 6.02e-05 ***
## Num.psych.courses                     -0.064068   0.010268  -6.239 7.09e-10 ***
## GPA                                   -0.215532   0.038892  -5.542 4.06e-08 ***
## GenderMale                            -0.211668   0.051163  -4.137 3.89e-05 ***
## GenderNon-binary                      -0.454879   0.116312  -3.911 9.97e-05 ***
## GenderOther                           -0.718767   0.408459  -1.760   0.0788 .  
## GenderPrefer not to say               -0.464724   0.221331  -2.100   0.0361 *  
## RaceAsian/Asian American              -0.835505   0.412430  -2.026   0.0431 *  
## RaceBlack/African American            -0.647810   0.418195  -1.549   0.1218    
## RaceMulti-racial                      -0.754784   0.415423  -1.817   0.0696 .  
## RaceNative Hawaiian/Pacific Islander  -0.539279   0.576236  -0.936   0.3496    
## RacePrefer not to say                 -0.722685   0.452333  -1.598   0.1105    
## RaceSome other race                   -0.662514   0.418658  -1.582   0.1139    
## RaceWhite/Caucasian/European American -0.729217   0.408668  -1.784   0.0747 .  
## Age                                    0.008444   0.004056   2.082   0.0377 *  
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
## Residual standard error: 0.5762 on 806 degrees of freedom
##   (85 observations deleted due to missingness)
## Multiple R-squared:  0.1121,	Adjusted R-squared:  0.09663 
## F-statistic: 7.265 on 14 and 806 DF,  p-value: 2.221e-14
```
## Average Misconception Score by Type of Response (Endorsement vs. Rejection)

```
## Average endorsement score (only +1 to +3): 1.78
```

```
## Average rejection score (only -1 to -3): -1.95
```
## Recalculate Accuracy (Reverse-Coded)

## Breakdown by Psychology Course Bins: Endorsement, Certainty, Accuracy, and IDK

Table: Summary by Psychology Course Group

|Course_Group |   n| Avg_Endorsement| Avg_Certainty| Avg_Accuracy| Avg_IDK|
|:------------|---:|---------------:|-------------:|------------:|-------:|
|0            |  81|            0.56|          0.56|         0.34|   29.44|
|1–2          | 438|            0.27|          0.27|         0.40|   26.75|
|3–5          | 194|            0.25|          0.25|         0.41|   23.69|
|6+           | 188|            0.05|          0.05|         0.45|   23.13|
|NA           |   5|            0.41|          0.41|         0.37|   22.74|


# Boxplots by Course Group

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_boxplot()`).
```

![](July-correctness-archive_files/figure-docx/boxplots by course group-1.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_boxplot()`).
```

![](July-correctness-archive_files/figure-docx/boxplots by course group-2.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_boxplot()`).
```

![](July-correctness-archive_files/figure-docx/boxplots by course group-3.png)<!-- -->

```
## Warning: Removed 1 row containing non-finite outside the scale range
## (`stat_boxplot()`).
```

![](July-correctness-archive_files/figure-docx/boxplots by course group-4.png)<!-- -->

# ANOVA + post hoc for each variable

```
##               Df Sum Sq Mean Sq F value  Pr(>F)    
## Course_Group   3   15.2   5.066   13.92 7.1e-09 ***
## Residuals    894  325.4   0.364                    
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 8 observations deleted due to missingness
## $emmeans
##  Course_Group emmean     SE  df lower.CL upper.CL
##  0            0.5571 0.0674 894   0.4248    0.690
##  1–2          0.2664 0.0289 894   0.2097    0.323
##  3–5          0.2528 0.0433 894   0.1678    0.338
##  6+           0.0494 0.0440 894  -0.0369    0.136
## 
## Confidence level used: 0.95 
## 
## $contrasts
##  contrast   estimate     SE  df t.ratio p.value
##  0 - 1–2      0.2907 0.0734 894   3.962  0.0005
##  0 - 3–5      0.3044 0.0802 894   3.797  0.0009
##  0 - (6+)     0.5077 0.0805 894   6.305  <.0001
##  1–2 - 3–5    0.0137 0.0521 894   0.262  0.9937
##  1–2 - (6+)   0.2170 0.0526 894   4.123  0.0002
##  3–5 - (6+)   0.2034 0.0617 894   3.294  0.0057
## 
## P value adjustment: tukey method for comparing a family of 4 estimates
```

```
##               Df Sum Sq Mean Sq F value  Pr(>F)    
## Course_Group   3   15.2   5.066   13.92 7.1e-09 ***
## Residuals    894  325.4   0.364                    
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 8 observations deleted due to missingness
## $emmeans
##  Course_Group emmean     SE  df lower.CL upper.CL
##  0            0.5571 0.0674 894   0.4248    0.690
##  1–2          0.2664 0.0289 894   0.2097    0.323
##  3–5          0.2528 0.0433 894   0.1678    0.338
##  6+           0.0494 0.0440 894  -0.0369    0.136
## 
## Confidence level used: 0.95 
## 
## $contrasts
##  contrast   estimate     SE  df t.ratio p.value
##  0 - 1–2      0.2907 0.0734 894   3.962  0.0005
##  0 - 3–5      0.3044 0.0802 894   3.797  0.0009
##  0 - (6+)     0.5077 0.0805 894   6.305  <.0001
##  1–2 - 3–5    0.0137 0.0521 894   0.262  0.9937
##  1–2 - (6+)   0.2170 0.0526 894   4.123  0.0002
##  3–5 - (6+)   0.2034 0.0617 894   3.294  0.0057
## 
## P value adjustment: tukey method for comparing a family of 4 estimates
```

```
##               Df Sum Sq Mean Sq F value  Pr(>F)    
## Course_Group   3  0.737  0.2457   11.32 2.7e-07 ***
## Residuals    894 19.399  0.0217                    
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 8 observations deleted due to missingness
## $emmeans
##  Course_Group emmean      SE  df lower.CL upper.CL
##  0             0.339 0.01650 894    0.307    0.371
##  1–2           0.404 0.00705 894    0.390    0.418
##  3–5           0.413 0.01060 894    0.392    0.434
##  6+            0.451 0.01070 894    0.430    0.472
## 
## Confidence level used: 0.95 
## 
## $contrasts
##  contrast   estimate     SE  df t.ratio p.value
##  0 - 1–2    -0.06458 0.0179 894  -3.604  0.0019
##  0 - 3–5    -0.07399 0.0196 894  -3.780  0.0010
##  0 - (6+)   -0.11188 0.0197 894  -5.690  <.0001
##  1–2 - 3–5  -0.00941 0.0127 894  -0.740  0.8808
##  1–2 - (6+) -0.04730 0.0129 894  -3.680  0.0014
##  3–5 - (6+) -0.03789 0.0151 894  -2.513  0.0585
## 
## P value adjustment: tukey method for comparing a family of 4 estimates
```

```
##               Df Sum Sq Mean Sq F value   Pr(>F)    
## Course_Group   3   3621  1207.1   6.106 0.000411 ***
## Residuals    896 177118   197.7                     
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 6 observations deleted due to missingness
## $emmeans
##  Course_Group emmean    SE  df lower.CL upper.CL
##  0              29.4 1.560 896     26.4     32.5
##  1–2            26.7 0.673 896     25.4     28.1
##  3–5            23.7 1.010 896     21.7     25.7
##  6+             23.1 1.030 896     21.1     25.1
## 
## Confidence level used: 0.95 
## 
## $contrasts
##  contrast   estimate   SE  df t.ratio p.value
##  0 - 1–2       2.697 1.70 896   1.585  0.3874
##  0 - 3–5       5.756 1.86 896   3.095  0.0109
##  0 - (6+)      6.307 1.87 896   3.375  0.0043
##  1–2 - 3–5     3.059 1.21 896   2.522  0.0572
##  1–2 - (6+)    3.610 1.23 896   2.944  0.0175
##  3–5 - (6+)    0.551 1.44 896   0.383  0.9809
## 
## P value adjustment: tukey method for comparing a family of 4 estimates
```

## Regression Model: Predicting Endorsement Score

```
## 
## Call:
## lm(formula = mean_endorsement ~ Num.psych.courses + GPA + Gender + 
##     Race + Age, data = df)
## 
## Residuals:
##      Min       1Q   Median       3Q      Max 
## -2.50701 -0.35600 -0.00787  0.31773  2.34267 
## 
## Coefficients:
##                                        Estimate Std. Error t value Pr(>|t|)    
## (Intercept)                            1.774150   0.439843   4.034 6.02e-05 ***
## Num.psych.courses                     -0.064068   0.010268  -6.239 7.09e-10 ***
## GPA                                   -0.215532   0.038892  -5.542 4.06e-08 ***
## GenderMale                            -0.211668   0.051163  -4.137 3.89e-05 ***
## GenderNon-binary                      -0.454879   0.116312  -3.911 9.97e-05 ***
## GenderOther                           -0.718767   0.408459  -1.760   0.0788 .  
## GenderPrefer not to say               -0.464724   0.221331  -2.100   0.0361 *  
## RaceAsian/Asian American              -0.835505   0.412430  -2.026   0.0431 *  
## RaceBlack/African American            -0.647810   0.418195  -1.549   0.1218    
## RaceMulti-racial                      -0.754784   0.415423  -1.817   0.0696 .  
## RaceNative Hawaiian/Pacific Islander  -0.539279   0.576236  -0.936   0.3496    
## RacePrefer not to say                 -0.722685   0.452333  -1.598   0.1105    
## RaceSome other race                   -0.662514   0.418658  -1.582   0.1139    
## RaceWhite/Caucasian/European American -0.729217   0.408668  -1.784   0.0747 .  
## Age                                    0.008444   0.004056   2.082   0.0377 *  
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
## Residual standard error: 0.5762 on 806 degrees of freedom
##   (85 observations deleted due to missingness)
## Multiple R-squared:  0.1121,	Adjusted R-squared:  0.09663 
## F-statistic: 7.265 on 14 and 806 DF,  p-value: 2.221e-14
```

##Source Distribution by Myth

![](July-correctness-archive_files/figure-docx/source1-1.png)<!-- -->
##Most and Least Endorsed Myths by Source

```
## # A tibble: 10 × 6
##     Myth Source                         mean_endorsement     n total prop_source
##    <int> <chr>                                     <dbl> <int> <int>       <dbl>
##  1    15 In a class in high school or …             2.00   552   750       0.736
##  2    54 In a class in high school or …             1.81   471   621       0.758
##  3    58 In a class in high school or …             1.96   398   665       0.598
##  4    60 In a class in high school or …             1.97   343   596       0.576
##  5     1 In a class in high school or …             1.93   379   678       0.559
##  6    41 In a class in high school or …             1.80   347   586       0.592
##  7    55 In a class in high school or …             1.63   399   611       0.653
##  8    71 In a class in high school or …             2.11   330   666       0.495
##  9    45 In a class in high school or …             2.27   290   708       0.410
## 10     3 In a class in high school or …             1.61   361   644       0.561
```

```
## # A tibble: 10 × 6
##     Myth Source                         mean_endorsement     n total prop_source
##    <int> <chr>                                     <dbl> <int> <int>       <dbl>
##  1    34 In a class in high school or …           -2.33    603   722       0.835
##  2    28 In a class in high school or …           -1.81    437   684       0.639
##  3     7 In a class in high school or …           -2.07    364   706       0.516
##  4    62 In a class in high school or …           -2.48    266   640       0.416
##  5     8 In a class in high school or …           -1.44    449   661       0.679
##  6    11 In a class in high school or …           -1.56    390   677       0.576
##  7     9 In a class in high school or …           -1.88    257   665       0.386
##  8    20 In a class in high school or …           -0.990   420   620       0.677
##  9    59 In a class in high school or …           -0.94    300   515       0.583
## 10    16 In a class in high school or …           -1.21    298   674       0.442
```

```
## # A tibble: 10 × 6
##     Myth Source    mean_endorsement     n total prop_source
##    <int> <chr>                <dbl> <int> <int>       <dbl>
##  1    45 Elsewhere            1.87    359   708       0.507
##  2    56 Elsewhere            1.48    354   657       0.539
##  3    18 Elsewhere            2.03    270   694       0.389
##  4    71 Elsewhere            1.72    291   666       0.437
##  5    13 Elsewhere            1.63    311   693       0.449
##  6     1 Elsewhere            1.86    240   678       0.354
##  7     2 Elsewhere            1.59    244   628       0.389
##  8    22 Elsewhere            1.06    266   513       0.519
##  9    50 Elsewhere            0.976   297   543       0.547
## 10    48 Elsewhere            0.958   378   696       0.543
```

```
## # A tibble: 10 × 6
##     Myth Source    mean_endorsement     n total prop_source
##    <int> <chr>                <dbl> <int> <int>       <dbl>
##  1    19 Elsewhere           -1.65    439   622       0.706
##  2    62 Elsewhere           -2.09    307   640       0.480
##  3     9 Elsewhere           -1.77    325   665       0.489
##  4    53 Elsewhere           -1.30    261   499       0.523
##  5    39 Elsewhere           -1.19    347   614       0.565
##  6     7 Elsewhere           -1.59    278   706       0.394
##  7    49 Elsewhere           -1.62    183   515       0.355
##  8    23 Elsewhere           -1.11    228   517       0.441
##  9    67 Elsewhere           -1       136   333       0.408
## 10    16 Elsewhere           -0.779   340   674       0.504
```


##Does accuracy vary by source (large dataset, undigestable as-is)

```
## # A tibble: 8 × 4
##    Myth source                                          N AccuracyRate
##   <int> <chr>                                       <int>        <dbl>
## 1    15 Elsewhere                                     167       0.0778
## 2    15 I have never heard or read about this topic    31       0.0645
## 3    15 In a class in high school or college          552       0.0978
## 4    15 <NA>                                            6       0     
## 5    45 Elsewhere                                     359       0.0557
## 6    45 I have never heard or read about this topic    59       0.119 
## 7    45 In a class in high school or college          290       0.0345
## 8    45 <NA>                                            9       0
```

##Overall accuracy by source (with barplot and regression)

```
## # A tibble: 3 × 3
##   source                                          N MeanAccuracy
##   <chr>                                       <int>        <dbl>
## 1 Elsewhere                                   15316        0.404
## 2 I have never heard or read about this topic  5560        0.502
## 3 In a class in high school or college        19450        0.406
```

![](July-correctness-archive_files/figure-docx/overall accuracy by source-1.png)<!-- -->

```
## 
## Call:
## glm(formula = accuracy ~ source, family = "binomial", data = long_df)
## 
## Coefficients:
##                                                    Estimate Std. Error z value
## (Intercept)                                       -0.389819   0.016469 -23.671
## sourceI have never heard or read about this topic  0.399172   0.031475  12.682
## sourceIn a class in high school or college         0.009144   0.022009   0.415
##                                                   Pr(>|z|)    
## (Intercept)                                         <2e-16 ***
## sourceI have never heard or read about this topic   <2e-16 ***
## sourceIn a class in high school or college           0.678    
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
## (Dispersion parameter for binomial family taken to be 1)
## 
##     Null deviance: 54825  on 40325  degrees of freedom
## Residual deviance: 54641  on 40323  degrees of freedom
##   (575 observations deleted due to missingness)
## AIC: 54647
## 
## Number of Fisher Scoring iterations: 4
```
# Psych Majors: Count and Average Psych Courses

```
## [1] 308
```

```
## # A tibble: 1 × 1
##   Avg_Psych_Courses
##               <dbl>
## 1              4.64
```

```
## # A tibble: 10 × 3
##    Major                        N Avg_Psych_Courses
##    <chr>                    <int>             <dbl>
##  1 Psychology                 308              4.64
##  2 Neuroscience                12              3.83
##  3 Music                        3              3.33
##  4 History                      7              3   
##  5 Social Work                 21              2.86
##  6 Theatre                      6              2.2 
##  7 Sociology                    9              2.11
##  8 Communication               13              2.08
##  9 Economics                   10              2   
## 10 Mathematics & Statistics    11              1.91
```
#Adding new analyses JUly 10

Table: Table X
Overall Proportions of Where Participants Learned Psychological Myths

|Source                                      |     n| Percent|
|:-------------------------------------------|-----:|-------:|
|Elsewhere                                   | 20738|   33.05|
|I have never heard or read about this topic | 16522|   26.33|
|In a class in high school or college        | 25488|   40.62|

![](July-correctness-archive_files/figure-docx/chunky friend-1.png)<!-- -->

Table: Table Y
Top 10 Myths Most Often Reported for Each Source Type

|Myth           |Source                                      | Count| Percent| Rank|
|:--------------|:-------------------------------------------|-----:|-------:|----:|
|Myth 19 source |Elsewhere                                   |   518|    2.50|    1|
|Myth 65 source |Elsewhere                                   |   454|    2.19|    2|
|Myth 79 source |Elsewhere                                   |   433|    2.09|    3|
|Myth 31 source |Elsewhere                                   |   405|    1.95|    4|
|Myth 21 source |Elsewhere                                   |   400|    1.93|    5|
|Myth 46 source |Elsewhere                                   |   400|    1.93|    6|
|Myth 39 source |Elsewhere                                   |   396|    1.91|    7|
|Myth 48 source |Elsewhere                                   |   394|    1.90|    8|
|Myth 56 source |Elsewhere                                   |   392|    1.89|    9|
|Myth 12 source |Elsewhere                                   |   390|    1.88|   10|
|Myth 5 source  |I have never heard or read about this topic |   521|    3.15|    1|
|Myth 49 source |I have never heard or read about this topic |   472|    2.86|    2|
|Myth 67 source |I have never heard or read about this topic |   450|    2.72|    3|
|Myth 68 source |I have never heard or read about this topic |   438|    2.65|    4|
|Myth 64 source |I have never heard or read about this topic |   424|    2.57|    5|
|Myth 52 source |I have never heard or read about this topic |   418|    2.53|    6|
|Myth 37 source |I have never heard or read about this topic |   409|    2.48|    7|
|Myth 36 source |I have never heard or read about this topic |   398|    2.41|    8|
|Myth 24 source |I have never heard or read about this topic |   394|    2.38|    9|
|Myth 42 source |I have never heard or read about this topic |   392|    2.37|   10|
|Myth 73 source |In a class in high school or college        |   625|    2.45|    1|
|Myth 34 source |In a class in high school or college        |   615|    2.41|    2|
|Myth 76 source |In a class in high school or college        |   603|    2.37|    3|
|Myth 61 source |In a class in high school or college        |   570|    2.24|    4|
|Myth 15 source |In a class in high school or college        |   559|    2.19|    5|
|Myth 77 source |In a class in high school or college        |   537|    2.11|    6|
|Myth 74 source |In a class in high school or college        |   515|    2.02|    7|
|Myth 30 source |In a class in high school or college        |   492|    1.93|    8|
|Myth 54 source |In a class in high school or college        |   489|    1.92|    9|
|Myth 8 source  |In a class in high school or college        |   464|    1.82|   10|
|Myth 67 source |NA                                          |   136|    1.40|    1|
|Myth 68 source |NA                                          |   136|    1.40|    2|
|Myth 62 source |NA                                          |   135|    1.39|    3|
|Myth 61 source |NA                                          |   134|    1.38|    4|
|Myth 64 source |NA                                          |   134|    1.38|    5|
|Myth 66 source |NA                                          |   134|    1.38|    6|
|Myth 70 source |NA                                          |   134|    1.38|    7|
|Myth 63 source |NA                                          |   132|    1.36|    8|
|Myth 65 source |NA                                          |   132|    1.36|    9|
|Myth 69 source |NA                                          |   132|    1.36|   10|



Table: Table Z
Bottom 10 Myths Least Often Reported for Each Source Type

|Myth           |Source                                      | Count| Percent| Rank|
|:--------------|:-------------------------------------------|-----:|-------:|----:|
|Myth 70 source |Elsewhere                                   |   106|    0.51|    1|
|Myth 57 source |Elsewhere                                   |   109|    0.53|    2|
|Myth 34 source |Elsewhere                                   |   116|    0.56|    3|
|Myth 54 source |Elsewhere                                   |   122|    0.59|    4|
|Myth 59 source |Elsewhere                                   |   123|    0.59|    5|
|Myth 61 source |Elsewhere                                   |   122|    0.59|    6|
|Myth 73 source |Elsewhere                                   |   129|    0.62|    7|
|Myth 77 source |Elsewhere                                   |   133|    0.64|    8|
|Myth 43 source |Elsewhere                                   |   142|    0.68|    9|
|Myth 5 source  |Elsewhere                                   |   142|    0.68|   10|
|Myth 74 source |I have never heard or read about this topic |    26|    0.16|    1|
|Myth 75 source |I have never heard or read about this topic |    26|    0.16|    2|
|Myth 73 source |I have never heard or read about this topic |    43|    0.26|    3|
|Myth 76 source |I have never heard or read about this topic |    45|    0.27|    4|
|Myth 79 source |I have never heard or read about this topic |    50|    0.30|    5|
|Myth 15 source |I have never heard or read about this topic |    51|    0.31|    6|
|Myth 34 source |I have never heard or read about this topic |    60|    0.36|    7|
|Myth 63 source |I have never heard or read about this topic |    69|    0.42|    8|
|Myth 61 source |I have never heard or read about this topic |    80|    0.48|    9|
|Myth 30 source |I have never heard or read about this topic |    91|    0.55|   10|
|Myth 68 source |In a class in high school or college        |    62|    0.24|    1|
|Myth 49 source |In a class in high school or college        |    99|    0.39|    2|
|Myth 37 source |In a class in high school or college        |   105|    0.41|    3|
|Myth 51 source |In a class in high school or college        |   104|    0.41|    4|
|Myth 19 source |In a class in high school or college        |   119|    0.47|    5|
|Myth 5 source  |In a class in high school or college        |   119|    0.47|    6|
|Myth 67 source |In a class in high school or college        |   123|    0.48|    7|
|Myth 42 source |In a class in high school or college        |   128|    0.50|    8|
|Myth 64 source |In a class in high school or college        |   137|    0.54|    9|
|Myth 24 source |In a class in high school or college        |   141|    0.55|   10|
|Myth 71 source |NA                                          |   109|    1.12|    1|
|Myth 73 source |NA                                          |   109|    1.12|    2|
|Myth 74 source |NA                                          |   109|    1.12|    3|
|Myth 76 source |NA                                          |   109|    1.12|    4|
|Myth 77 source |NA                                          |   109|    1.12|    5|
|Myth 79 source |NA                                          |   109|    1.12|    6|
|Myth 80 source |NA                                          |   109|    1.12|    7|
|Myth 72 source |NA                                          |   110|    1.13|    8|
|Myth 75 source |NA                                          |   110|    1.13|    9|
|Myth 78 source |NA                                          |   110|    1.13|   10|
# Group Means and ANOVAs by Demographics

Table: Table X
Group Means for Endorsement by Demographic Variables

|Gender            |Race                              |School.year                 |Psych_Exposure | Endorsement_Mean|
|:-----------------|:---------------------------------|:---------------------------|:--------------|----------------:|
|Female            |American Indian/Alaska Native     |First-year student/Freshman |Some Exposure  |            -0.43|
|Female            |American Indian/Alaska Native     |Second-year/Sophomore       |Some Exposure  |             2.50|
|Female            |American Indian/Alaska Native     |Third-year student/Junior   |Some Exposure  |            -0.26|
|Female            |Asian/Asian American              |Fifth-year or beyond        |High Exposure  |             0.77|
|Female            |Asian/Asian American              |First-year student/Freshman |High Exposure  |             0.64|
|Female            |Asian/Asian American              |First-year student/Freshman |No Exposure    |             0.30|
|Female            |Asian/Asian American              |First-year student/Freshman |Psych Major    |            -0.18|
|Female            |Asian/Asian American              |First-year student/Freshman |Some Exposure  |             0.13|
|Female            |Asian/Asian American              |Fourth-year student/Senior  |High Exposure  |            -0.03|
|Female            |Asian/Asian American              |Fourth-year student/Senior  |Psych Major    |             0.11|
|Female            |Asian/Asian American              |Fourth-year student/Senior  |Some Exposure  |             0.35|
|Female            |Asian/Asian American              |Second-year/Sophomore       |High Exposure  |             0.05|
|Female            |Asian/Asian American              |Second-year/Sophomore       |No Exposure    |            -0.45|
|Female            |Asian/Asian American              |Second-year/Sophomore       |Psych Major    |             0.08|
|Female            |Asian/Asian American              |Second-year/Sophomore       |Some Exposure  |             0.15|
|Female            |Asian/Asian American              |Third-year student/Junior   |High Exposure  |             0.66|
|Female            |Asian/Asian American              |Third-year student/Junior   |Neuro Major    |             0.03|
|Female            |Asian/Asian American              |Third-year student/Junior   |Psych Major    |             0.01|
|Female            |Asian/Asian American              |Third-year student/Junior   |Some Exposure  |            -0.35|
|Female            |Black/African American            |Fifth-year or beyond        |Psych Major    |            -0.04|
|Female            |Black/African American            |Fifth-year or beyond        |Some Exposure  |             1.29|
|Female            |Black/African American            |First-year student/Freshman |No Exposure    |             0.67|
|Female            |Black/African American            |First-year student/Freshman |Some Exposure  |             0.27|
|Female            |Black/African American            |Fourth-year student/Senior  |High Exposure  |             0.16|
|Female            |Black/African American            |Fourth-year student/Senior  |Psych Major    |             0.09|
|Female            |Black/African American            |Second-year/Sophomore       |High Exposure  |            -0.13|
|Female            |Black/African American            |Second-year/Sophomore       |No Exposure    |             0.82|
|Female            |Black/African American            |Second-year/Sophomore       |Psych Major    |             0.79|
|Female            |Black/African American            |Third-year student/Junior   |High Exposure  |             0.52|
|Female            |Black/African American            |Third-year student/Junior   |Psych Major    |             0.51|
|Female            |Black/African American            |Third-year student/Junior   |Some Exposure  |             0.60|
|Female            |Multi-racial                      |Fifth-year or beyond        |High Exposure  |            -0.26|
|Female            |Multi-racial                      |Fifth-year or beyond        |Psych Major    |             0.31|
|Female            |Multi-racial                      |First-year student/Freshman |No Exposure    |             0.70|
|Female            |Multi-racial                      |First-year student/Freshman |Psych Major    |             0.38|
|Female            |Multi-racial                      |First-year student/Freshman |Some Exposure  |             0.42|
|Female            |Multi-racial                      |Fourth-year student/Senior  |High Exposure  |             0.74|
|Female            |Multi-racial                      |Fourth-year student/Senior  |Psych Major    |             0.37|
|Female            |Multi-racial                      |Fourth-year student/Senior  |Some Exposure  |             0.41|
|Female            |Multi-racial                      |Second-year/Sophomore       |High Exposure  |            -0.02|
|Female            |Multi-racial                      |Second-year/Sophomore       |No Exposure    |             1.22|
|Female            |Multi-racial                      |Second-year/Sophomore       |Psych Major    |             0.05|
|Female            |Multi-racial                      |Second-year/Sophomore       |Some Exposure  |            -0.12|
|Female            |Multi-racial                      |Third-year student/Junior   |No Exposure    |             0.65|
|Female            |Multi-racial                      |Third-year student/Junior   |Psych Major    |            -0.06|
|Female            |Multi-racial                      |Third-year student/Junior   |Some Exposure  |             0.14|
|Female            |Native Hawaiian/Pacific Islander  |First-year student/Freshman |No Exposure    |             0.36|
|Female            |Native Hawaiian/Pacific Islander  |Third-year student/Junior   |High Exposure  |             0.56|
|Female            |Prefer not to say                 |First-year student/Freshman |No Exposure    |             0.50|
|Female            |Prefer not to say                 |First-year student/Freshman |Some Exposure  |             1.14|
|Female            |Prefer not to say                 |Fourth-year student/Senior  |Psych Major    |             0.41|
|Female            |Prefer not to say                 |Second-year/Sophomore       |Psych Major    |             0.13|
|Female            |Prefer not to say                 |Third-year student/Junior   |High Exposure  |            -0.75|
|Female            |Prefer not to say                 |Third-year student/Junior   |Psych Major    |             0.32|
|Female            |Some other race                   |Fifth-year or beyond        |Psych Major    |             0.00|
|Female            |Some other race                   |First-year student/Freshman |No Exposure    |             0.43|
|Female            |Some other race                   |First-year student/Freshman |Psych Major    |            -0.10|
|Female            |Some other race                   |First-year student/Freshman |Some Exposure  |             0.49|
|Female            |Some other race                   |Fourth-year student/Senior  |High Exposure  |             0.37|
|Female            |Some other race                   |Fourth-year student/Senior  |Psych Major    |             0.37|
|Female            |Some other race                   |Fourth-year student/Senior  |Some Exposure  |             1.23|
|Female            |Some other race                   |Second-year/Sophomore       |Neuro Major    |             1.25|
|Female            |Some other race                   |Second-year/Sophomore       |No Exposure    |             0.62|
|Female            |Some other race                   |Second-year/Sophomore       |Psych Major    |             0.47|
|Female            |Some other race                   |Second-year/Sophomore       |Some Exposure  |             0.23|
|Female            |Some other race                   |Third-year student/Junior   |High Exposure  |             0.28|
|Female            |Some other race                   |Third-year student/Junior   |Psych Major    |            -0.26|
|Female            |Some other race                   |Third-year student/Junior   |Some Exposure  |            -0.24|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |High Exposure  |             0.50|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |Neuro Major    |            -0.02|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |Psych Major    |             0.23|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |Some Exposure  |            -0.16|
|Female            |White/Caucasian/European American |First-year student/Freshman |High Exposure  |             0.12|
|Female            |White/Caucasian/European American |First-year student/Freshman |No Exposure    |             0.77|
|Female            |White/Caucasian/European American |First-year student/Freshman |Psych Major    |             0.55|
|Female            |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |             0.42|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |             0.22|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |No Exposure    |            -0.04|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |Psych Major    |             0.10|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |             0.32|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |High Exposure  |             0.48|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |Neuro Major    |            -0.68|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |No Exposure    |             0.42|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |             0.07|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |Some Exposure  |             0.37|
|Female            |White/Caucasian/European American |Third-year student/Junior   |High Exposure  |             0.10|
|Female            |White/Caucasian/European American |Third-year student/Junior   |Neuro Major    |            -0.57|
|Female            |White/Caucasian/European American |Third-year student/Junior   |No Exposure    |             1.06|
|Female            |White/Caucasian/European American |Third-year student/Junior   |Psych Major    |             0.17|
|Female            |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |             0.45|
|Male              |Asian/Asian American              |First-year student/Freshman |No Exposure    |             1.12|
|Male              |Asian/Asian American              |First-year student/Freshman |Some Exposure  |             0.01|
|Male              |Asian/Asian American              |Second-year/Sophomore       |High Exposure  |            -0.39|
|Male              |Asian/Asian American              |Second-year/Sophomore       |No Exposure    |             1.02|
|Male              |Asian/Asian American              |Second-year/Sophomore       |Some Exposure  |             0.33|
|Male              |Asian/Asian American              |Third-year student/Junior   |High Exposure  |            -0.37|
|Male              |Asian/Asian American              |Third-year student/Junior   |Some Exposure  |            -0.15|
|Male              |Black/African American            |Fifth-year or beyond        |Psych Major    |             0.85|
|Male              |Black/African American            |First-year student/Freshman |No Exposure    |             0.06|
|Male              |Black/African American            |First-year student/Freshman |Some Exposure  |             0.25|
|Male              |Black/African American            |Fourth-year student/Senior  |High Exposure  |             0.62|
|Male              |Black/African American            |Fourth-year student/Senior  |Psych Major    |             0.00|
|Male              |Black/African American            |Fourth-year student/Senior  |Some Exposure  |             0.54|
|Male              |Black/African American            |Second-year/Sophomore       |No Exposure    |             0.68|
|Male              |Black/African American            |Second-year/Sophomore       |Some Exposure  |             1.33|
|Male              |Multi-racial                      |First-year student/Freshman |High Exposure  |            -1.00|
|Male              |Multi-racial                      |First-year student/Freshman |Psych Major    |             0.65|
|Male              |Multi-racial                      |First-year student/Freshman |Some Exposure  |            -0.17|
|Male              |Multi-racial                      |Fourth-year student/Senior  |Psych Major    |            -0.41|
|Male              |Multi-racial                      |Fourth-year student/Senior  |Some Exposure  |             0.52|
|Male              |Multi-racial                      |Second-year/Sophomore       |No Exposure    |            -0.52|
|Male              |Multi-racial                      |Second-year/Sophomore       |Psych Major    |             0.38|
|Male              |Multi-racial                      |Second-year/Sophomore       |Some Exposure  |            -0.14|
|Male              |Multi-racial                      |Third-year student/Junior   |High Exposure  |             0.78|
|Male              |Multi-racial                      |Third-year student/Junior   |Psych Major    |             1.08|
|Male              |Some other race                   |First-year student/Freshman |No Exposure    |             0.00|
|Male              |Some other race                   |First-year student/Freshman |Some Exposure  |             0.26|
|Male              |Some other race                   |Fourth-year student/Senior  |Psych Major    |             0.13|
|Male              |Some other race                   |Fourth-year student/Senior  |Some Exposure  |             0.24|
|Male              |Some other race                   |Third-year student/Junior   |High Exposure  |             1.00|
|Male              |Some other race                   |Third-year student/Junior   |No Exposure    |             0.22|
|Male              |Some other race                   |Third-year student/Junior   |Psych Major    |             0.09|
|Male              |White/Caucasian/European American |Fifth-year or beyond        |Psych Major    |            -0.58|
|Male              |White/Caucasian/European American |Fifth-year or beyond        |Some Exposure  |            -0.12|
|Male              |White/Caucasian/European American |First-year student/Freshman |High Exposure  |            -0.09|
|Male              |White/Caucasian/European American |First-year student/Freshman |No Exposure    |             0.44|
|Male              |White/Caucasian/European American |First-year student/Freshman |Psych Major    |            -0.48|
|Male              |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |             0.17|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |            -0.13|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |Neuro Major    |             0.08|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |Psych Major    |            -0.13|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |             0.45|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |High Exposure  |             0.25|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |Neuro Major    |            -0.57|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |No Exposure    |             0.58|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |             0.63|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |Some Exposure  |             0.24|
|Male              |White/Caucasian/European American |Third-year student/Junior   |High Exposure  |            -0.13|
|Male              |White/Caucasian/European American |Third-year student/Junior   |Psych Major    |             0.06|
|Male              |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |            -0.01|
|Male              |White/Caucasian/European American |NA                          |No Exposure    |             0.08|
|Non-binary        |Native Hawaiian/Pacific Islander  |First-year student/Freshman |No Exposure    |            -0.23|
|Non-binary        |Prefer not to say                 |Second-year/Sophomore       |Some Exposure  |            -0.40|
|Non-binary        |White/Caucasian/European American |Fifth-year or beyond        |Psych Major    |             0.57|
|Non-binary        |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |            -0.47|
|Non-binary        |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |             0.27|
|Non-binary        |White/Caucasian/European American |Fourth-year student/Senior  |Psych Major    |             0.03|
|Non-binary        |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |            -0.28|
|Non-binary        |White/Caucasian/European American |Second-year/Sophomore       |No Exposure    |            -0.58|
|Non-binary        |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |            -0.47|
|Non-binary        |White/Caucasian/European American |Second-year/Sophomore       |Some Exposure  |            -0.08|
|Non-binary        |White/Caucasian/European American |Third-year student/Junior   |High Exposure  |            -0.57|
|Non-binary        |White/Caucasian/European American |Third-year student/Junior   |Psych Major    |            -0.38|
|Non-binary        |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |            -0.27|
|Other             |Asian/Asian American              |First-year student/Freshman |Psych Major    |             0.36|
|Other             |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |            -0.39|
|Other             |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |            -0.62|
|Prefer not to say |Asian/Asian American              |Fourth-year student/Senior  |Some Exposure  |            -0.06|
|Prefer not to say |Multi-racial                      |Fourth-year student/Senior  |Psych Major    |            -0.37|
|Prefer not to say |Prefer not to say                 |Third-year student/Junior   |Some Exposure  |             0.27|
|Prefer not to say |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |            -0.07|
|Prefer not to say |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |             0.15|
|Prefer not to say |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |            -0.41|
|Prefer not to say |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |            -0.11|
|NA                |NA                                |NA                          |No Exposure    |             0.06|

```
## 
## ### ANOVA: Endorsement by Gender 
##              Df Sum Sq Mean Sq F value   Pr(>F)    
## Gender        4    9.3   2.329   6.295 5.37e-05 ***
## Residuals   897  331.9   0.370                     
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 4 observations deleted due to missingness
## 
## ### ANOVA: Endorsement by Race 
##              Df Sum Sq Mean Sq F value Pr(>F)
## Race          7    3.1  0.4465   1.181  0.311
## Residuals   894  338.0  0.3781               
## 4 observations deleted due to missingness
## 
## ### ANOVA: Endorsement by School.year 
##              Df Sum Sq Mean Sq F value  Pr(>F)   
## School.year   4    5.2  1.2986   3.461 0.00812 **
## Residuals   895  335.8  0.3752                   
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 6 observations deleted due to missingness
## 
## ### ANOVA: Endorsement by Psych_Exposure 
##                 Df Sum Sq Mean Sq F value   Pr(>F)    
## Psych_Exposure   4   12.0  2.9911   8.158 1.83e-06 ***
## Residuals      898  329.2  0.3666                     
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 3 observations deleted due to missingness
```

```
## 
## Call:
## lm(formula = mean_endorsement ~ GPA + Num.psych.courses + Gender + 
##     Race + School.year, data = df)
## 
## Residuals:
##      Min       1Q   Median       3Q      Max 
## -2.55587 -0.35798 -0.01902  0.32019  2.42037 
## 
## Coefficients:
##                                        Estimate Std. Error t value Pr(>|t|)    
## (Intercept)                             1.45011    0.37651   3.851 0.000127 ***
## GPA                                    -0.22747    0.03921  -5.801 9.45e-09 ***
## Num.psych.courses                      -0.05778    0.01172  -4.930 1.00e-06 ***
## GenderMale                             -0.20314    0.05139  -3.953 8.39e-05 ***
## GenderNon-binary                       -0.44564    0.11735  -3.798 0.000157 ***
## GenderOther                            -0.74670    0.41031  -1.820 0.069150 .  
## GenderPrefer not to say                -0.47721    0.22380  -2.132 0.033283 *  
## RaceAsian/Asian American               -0.39513    0.33993  -1.162 0.245419    
## RaceBlack/African American             -0.20386    0.34705  -0.587 0.557099    
## RaceMulti-racial                       -0.30167    0.34357  -0.878 0.380191    
## RaceNative Hawaiian/Pacific Islander   -0.08462    0.52790  -0.160 0.872693    
## RacePrefer not to say                  -0.24756    0.38738  -0.639 0.522953    
## RaceSome other race                    -0.22121    0.34766  -0.636 0.524783    
## RaceWhite/Caucasian/European American  -0.27725    0.33532  -0.827 0.408586    
## School.yearFirst-year student/Freshman  0.09887    0.11217   0.881 0.378346    
## School.yearFourth-year student/Senior   0.11922    0.11163   1.068 0.285871    
## School.yearSecond-year/Sophomore        0.06278    0.11172   0.562 0.574290    
## School.yearThird-year student/Junior    0.03501    0.11026   0.318 0.750934    
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
## Residual standard error: 0.5779 on 806 degrees of freedom
##   (82 observations deleted due to missingness)
## Multiple R-squared:  0.1077,	Adjusted R-squared:  0.08889 
## F-statistic: 5.723 on 17 and 806 DF,  p-value: 1.968e-12
```
# Section 5 psych exposure

Table: Table X
Endorsement, Certainty, and IDK by Psychology Exposure Group

|Psych_Exposure | Endorsement_Mean| Certainty_Mean| IDK_Mean|   n|
|:--------------|----------------:|--------------:|--------:|---:|
|High Exposure  |             0.17|           0.17|    24.23| 108|
|Neuro Major    |            -0.11|          -0.11|    18.57|   9|
|No Exposure    |             0.55|           0.55|    29.05|  86|
|Psych Major    |             0.15|           0.15|    23.25| 265|
|Some Exposure  |             0.27|           0.27|    26.75| 438|

```
## 
## ### ANOVA: Endorsement by Psychology Exposure
```

```
##                 Df Sum Sq Mean Sq F value   Pr(>F)    
## Psych_Exposure   4   12.0  2.9911   8.158 1.83e-06 ***
## Residuals      898  329.2  0.3666                     
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 3 observations deleted due to missingness
```

```
## 
## ### ANOVA: Certainty by Psychology Exposure
```

```
##                 Df Sum Sq Mean Sq F value   Pr(>F)    
## Psych_Exposure   4   12.0  2.9911   8.158 1.83e-06 ***
## Residuals      898  329.2  0.3666                     
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 3 observations deleted due to missingness
```

```
## 
## ### ANOVA: IDK by Psychology Exposure
```

```
##                 Df Sum Sq Mean Sq F value   Pr(>F)    
## Psych_Exposure   4   3710   927.5   4.698 0.000934 ***
## Residuals      900 177680   197.4                     
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 1 observation deleted due to missingness
```

```
## 
## ### Tukey HSD Post-hoc: Endorsement
```

```
##   Tukey multiple comparisons of means
##     95% family-wise confidence level
## 
## Fit: aov(formula = mean_endorsement ~ Psych_Exposure, data = df)
## 
## $Psych_Exposure
##                                    diff         lwr         upr     p adj
## Neuro Major-High Exposure   -0.28553502 -0.85974799  0.28867796 0.6540242
## No Exposure-High Exposure    0.37605502  0.13607752  0.61603251 0.0001978
## Psych Major-High Exposure   -0.01881523 -0.20775910  0.17012864 0.9987961
## Some Exposure-High Exposure  0.09396144 -0.08393102  0.27185390 0.5994572
## No Exposure-Neuro Major      0.66159003  0.08143186  1.24174820 0.0161382
## Psych Major-Neuro Major      0.26671978 -0.29425623  0.82769580 0.6915567
## Some Exposure-Neuro Major    0.37949646 -0.17785445  0.93684736 0.3392950
## Psych Major-No Exposure     -0.39487025 -0.60117766 -0.18856284 0.0000021
## Some Exposure-No Exposure   -0.28209358 -0.47832988 -0.08585727 0.0008706
## Some Exposure-Psych Major    0.11277667 -0.01613909  0.24169244 0.1186134
```

```
## 
## ### Tukey HSD Post-hoc: Certainty
```

```
##   Tukey multiple comparisons of means
##     95% family-wise confidence level
## 
## Fit: aov(formula = Avg_Certainty ~ Psych_Exposure, data = df)
## 
## $Psych_Exposure
##                                    diff         lwr         upr     p adj
## Neuro Major-High Exposure   -0.28553502 -0.85974799  0.28867796 0.6540242
## No Exposure-High Exposure    0.37605502  0.13607752  0.61603251 0.0001978
## Psych Major-High Exposure   -0.01881523 -0.20775910  0.17012864 0.9987961
## Some Exposure-High Exposure  0.09396144 -0.08393102  0.27185390 0.5994572
## No Exposure-Neuro Major      0.66159003  0.08143186  1.24174820 0.0161382
## Psych Major-Neuro Major      0.26671978 -0.29425623  0.82769580 0.6915567
## Some Exposure-Neuro Major    0.37949646 -0.17785445  0.93684736 0.3392950
## Psych Major-No Exposure     -0.39487025 -0.60117766 -0.18856284 0.0000021
## Some Exposure-No Exposure   -0.28209358 -0.47832988 -0.08585727 0.0008706
## Some Exposure-Psych Major    0.11277667 -0.01613909  0.24169244 0.1186134
```

```
## 
## ### Tukey HSD Post-hoc: IDK
```

```
##   Tukey multiple comparisons of means
##     95% family-wise confidence level
## 
## Fit: aov(formula = IDK_Percentage ~ Psych_Exposure, data = df)
## 
## $Psych_Exposure
##                                   diff         lwr       upr     p adj
## Neuro Major-High Exposure   -5.6512736 -18.9756867  7.673140 0.7745599
## No Exposure-High Exposure    4.8264491  -0.7239991 10.376897 0.1226087
## Psych Major-High Exposure   -0.9769457  -5.3613227  3.407431 0.9736796
## Some Exposure-High Exposure  2.5196193  -1.6073757  6.646614 0.4539360
## No Exposure-Neuro Major     10.4777226  -2.9771507 23.932596 0.2088216
## Psych Major-Neuro Major      4.6743279  -8.3429262 17.691582 0.8636499
## Some Exposure-Neuro Major    8.1708929  -4.7619424 21.103728 0.4178586
## Psych Major-No Exposure     -5.8033947 -10.5695665 -1.037223 0.0080757
## Some Exposure-No Exposure   -2.3068297  -6.8373616  2.223702 0.6331536
## Some Exposure-Psych Major    3.4965650   0.5064135  6.486717 0.0125160
```
# Group Means: Certainty and IDK by Demographics

Table: Table Y
Group Means for Certainty and IDK by Demographic Variables

|Gender            |Race                              |School.year                 |Psych_Exposure | Certainty_Mean| IDK_Mean|
|:-----------------|:---------------------------------|:---------------------------|:--------------|--------------:|--------:|
|Female            |American Indian/Alaska Native     |First-year student/Freshman |Some Exposure  |          -0.43|    22.22|
|Female            |American Indian/Alaska Native     |Second-year/Sophomore       |Some Exposure  |           2.50|     0.00|
|Female            |American Indian/Alaska Native     |Third-year student/Junior   |Some Exposure  |          -0.26|    27.54|
|Female            |Asian/Asian American              |Fifth-year or beyond        |High Exposure  |           0.77|    17.39|
|Female            |Asian/Asian American              |First-year student/Freshman |High Exposure  |           0.64|    15.94|
|Female            |Asian/Asian American              |First-year student/Freshman |No Exposure    |           0.30|    33.87|
|Female            |Asian/Asian American              |First-year student/Freshman |Psych Major    |          -0.18|    27.54|
|Female            |Asian/Asian American              |First-year student/Freshman |Some Exposure  |           0.13|    22.83|
|Female            |Asian/Asian American              |Fourth-year student/Senior  |High Exposure  |          -0.03|    37.65|
|Female            |Asian/Asian American              |Fourth-year student/Senior  |Psych Major    |           0.11|    29.71|
|Female            |Asian/Asian American              |Fourth-year student/Senior  |Some Exposure  |           0.35|    37.84|
|Female            |Asian/Asian American              |Second-year/Sophomore       |High Exposure  |           0.05|    29.73|
|Female            |Asian/Asian American              |Second-year/Sophomore       |No Exposure    |          -0.45|    19.49|
|Female            |Asian/Asian American              |Second-year/Sophomore       |Psych Major    |           0.08|    23.19|
|Female            |Asian/Asian American              |Second-year/Sophomore       |Some Exposure  |           0.15|    29.47|
|Female            |Asian/Asian American              |Third-year student/Junior   |High Exposure  |           0.66|    27.54|
|Female            |Asian/Asian American              |Third-year student/Junior   |Neuro Major    |           0.03|    18.12|
|Female            |Asian/Asian American              |Third-year student/Junior   |Psych Major    |           0.01|    25.78|
|Female            |Asian/Asian American              |Third-year student/Junior   |Some Exposure  |          -0.35|    16.67|
|Female            |Black/African American            |Fifth-year or beyond        |Psych Major    |          -0.04|    33.33|
|Female            |Black/African American            |Fifth-year or beyond        |Some Exposure  |           1.29|    30.00|
|Female            |Black/African American            |First-year student/Freshman |No Exposure    |           0.67|    28.99|
|Female            |Black/African American            |First-year student/Freshman |Some Exposure  |           0.27|    30.14|
|Female            |Black/African American            |Fourth-year student/Senior  |High Exposure  |           0.16|    32.61|
|Female            |Black/African American            |Fourth-year student/Senior  |Psych Major    |           0.09|    36.25|
|Female            |Black/African American            |Second-year/Sophomore       |High Exposure  |          -0.13|    16.86|
|Female            |Black/African American            |Second-year/Sophomore       |No Exposure    |           0.82|     8.99|
|Female            |Black/African American            |Second-year/Sophomore       |Psych Major    |           0.79|    35.05|
|Female            |Black/African American            |Third-year student/Junior   |High Exposure  |           0.52|     8.70|
|Female            |Black/African American            |Third-year student/Junior   |Psych Major    |           0.51|    21.05|
|Female            |Black/African American            |Third-year student/Junior   |Some Exposure  |           0.60|    26.20|
|Female            |Multi-racial                      |Fifth-year or beyond        |High Exposure  |          -0.26|    33.33|
|Female            |Multi-racial                      |Fifth-year or beyond        |Psych Major    |           0.31|    11.59|
|Female            |Multi-racial                      |First-year student/Freshman |No Exposure    |           0.70|    33.79|
|Female            |Multi-racial                      |First-year student/Freshman |Psych Major    |           0.38|    21.38|
|Female            |Multi-racial                      |First-year student/Freshman |Some Exposure  |           0.42|    27.05|
|Female            |Multi-racial                      |Fourth-year student/Senior  |High Exposure  |           0.74|    26.81|
|Female            |Multi-racial                      |Fourth-year student/Senior  |Psych Major    |           0.37|    23.48|
|Female            |Multi-racial                      |Fourth-year student/Senior  |Some Exposure  |           0.41|    24.43|
|Female            |Multi-racial                      |Second-year/Sophomore       |High Exposure  |          -0.02|    21.74|
|Female            |Multi-racial                      |Second-year/Sophomore       |No Exposure    |           1.22|    20.29|
|Female            |Multi-racial                      |Second-year/Sophomore       |Psych Major    |           0.05|    30.43|
|Female            |Multi-racial                      |Second-year/Sophomore       |Some Exposure  |          -0.12|    14.75|
|Female            |Multi-racial                      |Third-year student/Junior   |No Exposure    |           0.65|    30.43|
|Female            |Multi-racial                      |Third-year student/Junior   |Psych Major    |          -0.06|    20.46|
|Female            |Multi-racial                      |Third-year student/Junior   |Some Exposure  |           0.14|    51.59|
|Female            |Native Hawaiian/Pacific Islander  |First-year student/Freshman |No Exposure    |           0.36|    31.88|
|Female            |Native Hawaiian/Pacific Islander  |Third-year student/Junior   |High Exposure  |           0.56|    34.78|
|Female            |Prefer not to say                 |First-year student/Freshman |No Exposure    |           0.50|     0.00|
|Female            |Prefer not to say                 |First-year student/Freshman |Some Exposure  |           1.14|    26.09|
|Female            |Prefer not to say                 |Fourth-year student/Senior  |Psych Major    |           0.41|    19.57|
|Female            |Prefer not to say                 |Second-year/Sophomore       |Psych Major    |           0.13|    13.04|
|Female            |Prefer not to say                 |Third-year student/Junior   |High Exposure  |          -0.75|    24.64|
|Female            |Prefer not to say                 |Third-year student/Junior   |Psych Major    |           0.32|    26.81|
|Female            |Some other race                   |Fifth-year or beyond        |Psych Major    |           0.00|    23.19|
|Female            |Some other race                   |First-year student/Freshman |No Exposure    |           0.43|    28.80|
|Female            |Some other race                   |First-year student/Freshman |Psych Major    |          -0.10|    13.04|
|Female            |Some other race                   |First-year student/Freshman |Some Exposure  |           0.49|    37.25|
|Female            |Some other race                   |Fourth-year student/Senior  |High Exposure  |           0.37|    35.87|
|Female            |Some other race                   |Fourth-year student/Senior  |Psych Major    |           0.37|    19.63|
|Female            |Some other race                   |Fourth-year student/Senior  |Some Exposure  |           1.23|    27.54|
|Female            |Some other race                   |Second-year/Sophomore       |Neuro Major    |           1.25|    20.00|
|Female            |Some other race                   |Second-year/Sophomore       |No Exposure    |           0.62|    15.94|
|Female            |Some other race                   |Second-year/Sophomore       |Psych Major    |           0.47|    13.04|
|Female            |Some other race                   |Second-year/Sophomore       |Some Exposure  |           0.23|    31.01|
|Female            |Some other race                   |Third-year student/Junior   |High Exposure  |           0.28|    39.86|
|Female            |Some other race                   |Third-year student/Junior   |Psych Major    |          -0.26|    13.05|
|Female            |Some other race                   |Third-year student/Junior   |Some Exposure  |          -0.24|    14.49|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |High Exposure  |           0.50|    25.39|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |Neuro Major    |          -0.02|    23.19|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |Psych Major    |           0.23|    26.63|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |Some Exposure  |          -0.16|    20.85|
|Female            |White/Caucasian/European American |First-year student/Freshman |High Exposure  |           0.12|    21.91|
|Female            |White/Caucasian/European American |First-year student/Freshman |No Exposure    |           0.77|    30.86|
|Female            |White/Caucasian/European American |First-year student/Freshman |Psych Major    |           0.55|    22.38|
|Female            |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |           0.42|    27.24|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |           0.22|    17.83|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |No Exposure    |          -0.04|    37.32|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |Psych Major    |           0.10|    20.42|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |           0.32|    26.87|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |High Exposure  |           0.48|    20.68|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |Neuro Major    |          -0.68|    17.39|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |No Exposure    |           0.42|    18.60|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |           0.07|    25.94|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |Some Exposure  |           0.37|    22.30|
|Female            |White/Caucasian/European American |Third-year student/Junior   |High Exposure  |           0.10|    20.38|
|Female            |White/Caucasian/European American |Third-year student/Junior   |Neuro Major    |          -0.57|    24.31|
|Female            |White/Caucasian/European American |Third-year student/Junior   |No Exposure    |           1.06|    35.13|
|Female            |White/Caucasian/European American |Third-year student/Junior   |Psych Major    |           0.17|    22.45|
|Female            |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |           0.45|    26.14|
|Male              |Asian/Asian American              |First-year student/Freshman |No Exposure    |           1.12|    21.13|
|Male              |Asian/Asian American              |First-year student/Freshman |Some Exposure  |           0.01|    32.00|
|Male              |Asian/Asian American              |Second-year/Sophomore       |High Exposure  |          -0.39|    11.59|
|Male              |Asian/Asian American              |Second-year/Sophomore       |No Exposure    |           1.02|    70.29|
|Male              |Asian/Asian American              |Second-year/Sophomore       |Some Exposure  |           0.33|    35.82|
|Male              |Asian/Asian American              |Third-year student/Junior   |High Exposure  |          -0.37|    26.09|
|Male              |Asian/Asian American              |Third-year student/Junior   |Some Exposure  |          -0.15|    39.12|
|Male              |Black/African American            |Fifth-year or beyond        |Psych Major    |           0.85|    18.37|
|Male              |Black/African American            |First-year student/Freshman |No Exposure    |           0.06|     7.25|
|Male              |Black/African American            |First-year student/Freshman |Some Exposure  |           0.25|    37.26|
|Male              |Black/African American            |Fourth-year student/Senior  |High Exposure  |           0.62|    20.29|
|Male              |Black/African American            |Fourth-year student/Senior  |Psych Major    |           0.00|    28.99|
|Male              |Black/African American            |Fourth-year student/Senior  |Some Exposure  |           0.54|    43.48|
|Male              |Black/African American            |Second-year/Sophomore       |No Exposure    |           0.68|    23.19|
|Male              |Black/African American            |Second-year/Sophomore       |Some Exposure  |           1.33|    37.68|
|Male              |Multi-racial                      |First-year student/Freshman |High Exposure  |          -1.00|    40.00|
|Male              |Multi-racial                      |First-year student/Freshman |Psych Major    |           0.65|    28.99|
|Male              |Multi-racial                      |First-year student/Freshman |Some Exposure  |          -0.17|    40.58|
|Male              |Multi-racial                      |Fourth-year student/Senior  |Psych Major    |          -0.41|    20.22|
|Male              |Multi-racial                      |Fourth-year student/Senior  |Some Exposure  |           0.52|    24.64|
|Male              |Multi-racial                      |Second-year/Sophomore       |No Exposure    |          -0.52|    28.81|
|Male              |Multi-racial                      |Second-year/Sophomore       |Psych Major    |           0.38|    31.88|
|Male              |Multi-racial                      |Second-year/Sophomore       |Some Exposure  |          -0.14|    36.96|
|Male              |Multi-racial                      |Third-year student/Junior   |High Exposure  |           0.78|    21.74|
|Male              |Multi-racial                      |Third-year student/Junior   |Psych Major    |           1.08|    23.19|
|Male              |Some other race                   |First-year student/Freshman |No Exposure    |           0.00|    23.19|
|Male              |Some other race                   |First-year student/Freshman |Some Exposure  |           0.26|    29.50|
|Male              |Some other race                   |Fourth-year student/Senior  |Psych Major    |           0.13|    11.59|
|Male              |Some other race                   |Fourth-year student/Senior  |Some Exposure  |           0.24|    20.29|
|Male              |Some other race                   |Third-year student/Junior   |High Exposure  |           1.00|    94.20|
|Male              |Some other race                   |Third-year student/Junior   |No Exposure    |           0.22|    10.00|
|Male              |Some other race                   |Third-year student/Junior   |Psych Major    |           0.09|    31.88|
|Male              |White/Caucasian/European American |Fifth-year or beyond        |Psych Major    |          -0.58|    28.26|
|Male              |White/Caucasian/European American |Fifth-year or beyond        |Some Exposure  |          -0.12|    26.33|
|Male              |White/Caucasian/European American |First-year student/Freshman |High Exposure  |          -0.09|    31.88|
|Male              |White/Caucasian/European American |First-year student/Freshman |No Exposure    |           0.44|    38.95|
|Male              |White/Caucasian/European American |First-year student/Freshman |Psych Major    |          -0.48|     6.28|
|Male              |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |           0.17|    26.15|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |          -0.13|    27.17|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |Neuro Major    |           0.08|     5.80|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |Psych Major    |          -0.13|    18.63|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |           0.45|    27.77|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |High Exposure  |           0.25|    18.84|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |Neuro Major    |          -0.57|    15.94|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |No Exposure    |           0.58|    22.50|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |           0.63|    27.54|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |Some Exposure  |           0.24|    26.99|
|Male              |White/Caucasian/European American |Third-year student/Junior   |High Exposure  |          -0.13|    17.39|
|Male              |White/Caucasian/European American |Third-year student/Junior   |Psych Major    |           0.06|    28.99|
|Male              |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |          -0.01|    24.71|
|Male              |White/Caucasian/European American |NA                          |No Exposure    |           0.08|    47.83|
|Non-binary        |Native Hawaiian/Pacific Islander  |First-year student/Freshman |No Exposure    |          -0.23|    11.59|
|Non-binary        |Prefer not to say                 |Second-year/Sophomore       |Some Exposure  |          -0.40|    23.19|
|Non-binary        |White/Caucasian/European American |Fifth-year or beyond        |Psych Major    |           0.57|    16.67|
|Non-binary        |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |          -0.47|    18.84|
|Non-binary        |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |           0.27|    52.17|
|Non-binary        |White/Caucasian/European American |Fourth-year student/Senior  |Psych Major    |           0.03|    23.19|
|Non-binary        |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |          -0.28|    20.77|
|Non-binary        |White/Caucasian/European American |Second-year/Sophomore       |No Exposure    |          -0.58|    17.39|
|Non-binary        |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |          -0.47|    31.88|
|Non-binary        |White/Caucasian/European American |Second-year/Sophomore       |Some Exposure  |          -0.08|    18.84|
|Non-binary        |White/Caucasian/European American |Third-year student/Junior   |High Exposure  |          -0.57|    36.23|
|Non-binary        |White/Caucasian/European American |Third-year student/Junior   |Psych Major    |          -0.38|    17.87|
|Non-binary        |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |          -0.27|    24.20|
|Other             |Asian/Asian American              |First-year student/Freshman |Psych Major    |           0.36|    47.83|
|Other             |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |          -0.39|    21.74|
|Other             |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |          -0.62|    13.04|
|Prefer not to say |Asian/Asian American              |Fourth-year student/Senior  |Some Exposure  |          -0.06|    23.19|
|Prefer not to say |Multi-racial                      |Fourth-year student/Senior  |Psych Major    |          -0.37|    40.58|
|Prefer not to say |Prefer not to say                 |Third-year student/Junior   |Some Exposure  |           0.27|    40.58|
|Prefer not to say |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |          -0.07|    13.04|
|Prefer not to say |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |           0.15|    14.49|
|Prefer not to say |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |          -0.41|    21.74|
|Prefer not to say |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |          -0.11|    23.19|
|NA                |NA                                |NA                          |No Exposure    |           0.06|    26.09|

```
## 
## ### ANOVA: Certainty by Gender 
##              Df Sum Sq Mean Sq F value   Pr(>F)    
## Gender        4    9.3   2.329   6.295 5.37e-05 ***
## Residuals   897  331.9   0.370                     
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 4 observations deleted due to missingness
## 
## ### ANOVA: Certainty by Race 
##              Df Sum Sq Mean Sq F value Pr(>F)
## Race          7    3.1  0.4465   1.181  0.311
## Residuals   894  338.0  0.3781               
## 4 observations deleted due to missingness
## 
## ### ANOVA: Certainty by School.year 
##              Df Sum Sq Mean Sq F value  Pr(>F)   
## School.year   4    5.2  1.2986   3.461 0.00812 **
## Residuals   895  335.8  0.3752                   
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 6 observations deleted due to missingness
## 
## ### ANOVA: Certainty by Psych_Exposure 
##                 Df Sum Sq Mean Sq F value   Pr(>F)    
## Psych_Exposure   4   12.0  2.9911   8.158 1.83e-06 ***
## Residuals      898  329.2  0.3666                     
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 3 observations deleted due to missingness
```

```
## 
## ### ANOVA: IDK by Gender 
##              Df Sum Sq Mean Sq F value Pr(>F)  
## Gender        4   2148   537.0   2.693 0.0299 *
## Residuals   899 179242   199.4                 
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 2 observations deleted due to missingness
## 
## ### ANOVA: IDK by Race 
##              Df Sum Sq Mean Sq F value Pr(>F)  
## Race          7   3118   445.4   2.239 0.0293 *
## Residuals   896 178272   199.0                 
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 2 observations deleted due to missingness
## 
## ### ANOVA: IDK by School.year 
##              Df Sum Sq Mean Sq F value Pr(>F)
## School.year   4   1294   323.6   1.662  0.157
## Residuals   896 174415   194.7               
## 5 observations deleted due to missingness
## 
## ### ANOVA: IDK by Psych_Exposure 
##                 Df Sum Sq Mean Sq F value   Pr(>F)    
## Psych_Exposure   4   3710   927.5   4.698 0.000934 ***
## Residuals      900 177680   197.4                     
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 1 observation deleted due to missingness
```
# Psychology Exposure Differences

Table: Table X
Endorsement, Certainty, and IDK by Psychology Exposure Group

|Psych_Exposure | Endorsement_Mean| Certainty_Mean| IDK_Mean|   n|
|:--------------|----------------:|--------------:|--------:|---:|
|High Exposure  |             0.17|           0.17|    24.23| 108|
|Neuro Major    |            -0.11|          -0.11|    18.57|   9|
|No Exposure    |             0.55|           0.55|    29.05|  86|
|Psych Major    |             0.15|           0.15|    23.25| 265|
|Some Exposure  |             0.27|           0.27|    26.75| 438|

```
## 
## ### ANOVA: Endorsement by Psychology Exposure
```

```
##                 Df Sum Sq Mean Sq F value   Pr(>F)    
## Psych_Exposure   4   12.0  2.9911   8.158 1.83e-06 ***
## Residuals      898  329.2  0.3666                     
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 3 observations deleted due to missingness
```

```
## 
## ### ANOVA: Certainty by Psychology Exposure
```

```
##                 Df Sum Sq Mean Sq F value   Pr(>F)    
## Psych_Exposure   4   12.0  2.9911   8.158 1.83e-06 ***
## Residuals      898  329.2  0.3666                     
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 3 observations deleted due to missingness
```

```
## 
## ### ANOVA: IDK by Psychology Exposure
```

```
##                 Df Sum Sq Mean Sq F value   Pr(>F)    
## Psych_Exposure   4   3710   927.5   4.698 0.000934 ***
## Residuals      900 177680   197.4                     
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 1 observation deleted due to missingness
```

```
## 
## ### Tukey HSD Post-hoc: Endorsement
```

```
##   Tukey multiple comparisons of means
##     95% family-wise confidence level
## 
## Fit: aov(formula = mean_endorsement ~ Psych_Exposure, data = df)
## 
## $Psych_Exposure
##                                    diff         lwr         upr     p adj
## Neuro Major-High Exposure   -0.28553502 -0.85974799  0.28867796 0.6540242
## No Exposure-High Exposure    0.37605502  0.13607752  0.61603251 0.0001978
## Psych Major-High Exposure   -0.01881523 -0.20775910  0.17012864 0.9987961
## Some Exposure-High Exposure  0.09396144 -0.08393102  0.27185390 0.5994572
## No Exposure-Neuro Major      0.66159003  0.08143186  1.24174820 0.0161382
## Psych Major-Neuro Major      0.26671978 -0.29425623  0.82769580 0.6915567
## Some Exposure-Neuro Major    0.37949646 -0.17785445  0.93684736 0.3392950
## Psych Major-No Exposure     -0.39487025 -0.60117766 -0.18856284 0.0000021
## Some Exposure-No Exposure   -0.28209358 -0.47832988 -0.08585727 0.0008706
## Some Exposure-Psych Major    0.11277667 -0.01613909  0.24169244 0.1186134
```

```
## 
## ### Tukey HSD Post-hoc: Certainty
```

```
##   Tukey multiple comparisons of means
##     95% family-wise confidence level
## 
## Fit: aov(formula = Avg_Certainty ~ Psych_Exposure, data = df)
## 
## $Psych_Exposure
##                                    diff         lwr         upr     p adj
## Neuro Major-High Exposure   -0.28553502 -0.85974799  0.28867796 0.6540242
## No Exposure-High Exposure    0.37605502  0.13607752  0.61603251 0.0001978
## Psych Major-High Exposure   -0.01881523 -0.20775910  0.17012864 0.9987961
## Some Exposure-High Exposure  0.09396144 -0.08393102  0.27185390 0.5994572
## No Exposure-Neuro Major      0.66159003  0.08143186  1.24174820 0.0161382
## Psych Major-Neuro Major      0.26671978 -0.29425623  0.82769580 0.6915567
## Some Exposure-Neuro Major    0.37949646 -0.17785445  0.93684736 0.3392950
## Psych Major-No Exposure     -0.39487025 -0.60117766 -0.18856284 0.0000021
## Some Exposure-No Exposure   -0.28209358 -0.47832988 -0.08585727 0.0008706
## Some Exposure-Psych Major    0.11277667 -0.01613909  0.24169244 0.1186134
```

```
## 
## ### Tukey HSD Post-hoc: IDK
```

```
##   Tukey multiple comparisons of means
##     95% family-wise confidence level
## 
## Fit: aov(formula = IDK_Percentage ~ Psych_Exposure, data = df)
## 
## $Psych_Exposure
##                                   diff         lwr       upr     p adj
## Neuro Major-High Exposure   -5.6512736 -18.9756867  7.673140 0.7745599
## No Exposure-High Exposure    4.8264491  -0.7239991 10.376897 0.1226087
## Psych Major-High Exposure   -0.9769457  -5.3613227  3.407431 0.9736796
## Some Exposure-High Exposure  2.5196193  -1.6073757  6.646614 0.4539360
## No Exposure-Neuro Major     10.4777226  -2.9771507 23.932596 0.2088216
## Psych Major-Neuro Major      4.6743279  -8.3429262 17.691582 0.8636499
## Some Exposure-Neuro Major    8.1708929  -4.7619424 21.103728 0.4178586
## Psych Major-No Exposure     -5.8033947 -10.5695665 -1.037223 0.0080757
## Some Exposure-No Exposure   -2.3068297  -6.8373616  2.223702 0.6331536
## Some Exposure-Psych Major    3.4965650   0.5064135  6.486717 0.0125160
```
# Section 6: supplementary

```
## 
## ### Tukey HSD Post-hoc: Endorsement by Gender
```

```
##   Tukey multiple comparisons of means
##     95% family-wise confidence level
## 
## Fit: aov(formula = mean_endorsement ~ Gender, data = df)
## 
## $Gender
##                                     diff        lwr         upr     p adj
## Male-Female                  -0.12335181 -0.2584307  0.01172712 0.0923929
## Non-binary-Female            -0.47487164 -0.7902384 -0.15950491 0.0004048
## Other-Female                 -0.50657587 -1.4686023  0.45545060 0.6023390
## Prefer not to say-Female     -0.37589020 -1.0075616  0.25578115 0.4807102
## Non-binary-Male              -0.35151984 -0.6822984 -0.02074125 0.0307994
## Other-Male                   -0.38322407 -1.3504124  0.58396425 0.8153422
## Prefer not to say-Male       -0.25253840 -0.8920437  0.38696688 0.8171929
## Other-Non-binary             -0.03170423 -1.0400014  0.97659289 0.9999877
## Prefer not to say-Non-binary  0.09898144 -0.6011449  0.79910775 0.9952772
## Prefer not to say-Other       0.13068567 -1.0165787  1.27795008 0.9979605
```

```
## 
## ### Tukey HSD Post-hoc: Certainty by Gender
```

```
##   Tukey multiple comparisons of means
##     95% family-wise confidence level
## 
## Fit: aov(formula = Avg_Certainty ~ Gender, data = df)
## 
## $Gender
##                                     diff        lwr         upr     p adj
## Male-Female                  -0.12335181 -0.2584307  0.01172712 0.0923929
## Non-binary-Female            -0.47487164 -0.7902384 -0.15950491 0.0004048
## Other-Female                 -0.50657587 -1.4686023  0.45545060 0.6023390
## Prefer not to say-Female     -0.37589020 -1.0075616  0.25578115 0.4807102
## Non-binary-Male              -0.35151984 -0.6822984 -0.02074125 0.0307994
## Other-Male                   -0.38322407 -1.3504124  0.58396425 0.8153422
## Prefer not to say-Male       -0.25253840 -0.8920437  0.38696688 0.8171929
## Other-Non-binary             -0.03170423 -1.0400014  0.97659289 0.9999877
## Prefer not to say-Non-binary  0.09898144 -0.6011449  0.79910775 0.9952772
## Prefer not to say-Other       0.13068567 -1.0165787  1.27795008 0.9979605
```

```
## 
## ### Tukey HSD Post-hoc: IDK by Gender
```

```
##   Tukey multiple comparisons of means
##     95% family-wise confidence level
## 
## Fit: aov(formula = IDK_Percentage ~ Gender, data = df)
## 
## $Gender
##                                    diff         lwr       upr     p adj
## Male-Female                   3.3669451   0.2434313  6.490459 0.0272409
## Non-binary-Female            -3.0270054 -10.3480589  4.294048 0.7905605
## Other-Female                  2.6301661 -19.7027142 24.963046 0.9976770
## Prefer not to say-Female      0.3527333 -14.3111464 15.016613 0.9999958
## Non-binary-Male              -6.3939504 -14.0677812  1.279880 0.1531395
## Other-Male                   -0.7367790 -23.1877789 21.714221 0.9999854
## Prefer not to say-Male       -3.0142117 -17.8573658 11.828942 0.9813144
## Other-Non-binary              5.6571714 -17.7498549 29.064198 0.9646381
## Prefer not to say-Non-binary  3.3797387 -12.8732829 19.632760 0.9795949
## Prefer not to say-Other      -2.2774327 -28.9105029 24.355637 0.9993394
```

```
## 
## ### Tukey HSD Post-hoc: Endorsement by Race
```

```
##   Tukey multiple comparisons of means
##     95% family-wise confidence level
## 
## Fit: aov(formula = mean_endorsement ~ Race, data = df)
## 
## $Race
##                                                                            diff
## Asian/Asian American-American Indian/Alaska Native                 -0.452054510
## Black/African American-American Indian/Alaska Native               -0.191955775
## Multi-racial-American Indian/Alaska Native                         -0.402454805
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     -0.374559695
## Prefer not to say-American Indian/Alaska Native                    -0.369339671
## Some other race-American Indian/Alaska Native                      -0.271344389
## White/Caucasian/European American-American Indian/Alaska Native    -0.359757519
## Black/African American-Asian/Asian American                         0.260098735
## Multi-racial-Asian/Asian American                                   0.049599706
## Native Hawaiian/Pacific Islander-Asian/Asian American               0.077494815
## Prefer not to say-Asian/Asian American                              0.082714839
## Some other race-Asian/Asian American                                0.180710122
## White/Caucasian/European American-Asian/Asian American              0.092296991
## Multi-racial-Black/African American                                -0.210499029
## Native Hawaiian/Pacific Islander-Black/African American            -0.182603920
## Prefer not to say-Black/African American                           -0.177383896
## Some other race-Black/African American                             -0.079388614
## White/Caucasian/European American-Black/African American           -0.167801744
## Native Hawaiian/Pacific Islander-Multi-racial                       0.027895110
## Prefer not to say-Multi-racial                                      0.033115134
## Some other race-Multi-racial                                        0.131110416
## White/Caucasian/European American-Multi-racial                      0.042697285
## Prefer not to say-Native Hawaiian/Pacific Islander                  0.005220024
## Some other race-Native Hawaiian/Pacific Islander                    0.103215306
## White/Caucasian/European American-Native Hawaiian/Pacific Islander  0.014802176
## Some other race-Prefer not to say                                   0.097995282
## White/Caucasian/European American-Prefer not to say                 0.009582152
## White/Caucasian/European American-Some other race                  -0.088413131
##                                                                            lwr
## Asian/Asian American-American Indian/Alaska Native                 -1.54625699
## Black/African American-American Indian/Alaska Native               -1.30245001
## Multi-racial-American Indian/Alaska Native                         -1.50644463
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     -1.89994084
## Prefer not to say-American Indian/Alaska Native                    -1.59914127
## Some other race-American Indian/Alaska Native                      -1.38694325
## White/Caucasian/European American-American Indian/Alaska Native    -1.44094219
## Black/African American-Asian/Asian American                        -0.06190885
## Multi-racial-Asian/Asian American                                  -0.24920619
## Native Hawaiian/Pacific Islander-Asian/Asian American              -1.01670767
## Prefer not to say-Asian/Asian American                             -0.53607705
## Some other race-Asian/Asian American                               -0.15848343
## White/Caucasian/European American-Asian/Asian American             -0.10632762
## Multi-racial-Black/African American                                -0.56433986
## Native Hawaiian/Pacific Islander-Black/African American            -1.29309816
## Prefer not to say-Black/African American                           -0.82454831
## Some other race-Black/African American                             -0.46793802
## White/Caucasian/European American-Black/African American           -0.44233791
## Native Hawaiian/Pacific Islander-Multi-racial                      -1.07609471
## Prefer not to say-Multi-racial                                     -0.60282343
## Some other race-Multi-racial                                       -0.23843893
## White/Caucasian/European American-Multi-racial                     -0.20421603
## Prefer not to say-Native Hawaiian/Pacific Islander                 -1.22458157
## Some other race-Native Hawaiian/Pacific Islander                   -1.01238356
## White/Caucasian/European American-Native Hawaiian/Pacific Islander -1.06638250
## Some other race-Prefer not to say                                  -0.55788974
## White/Caucasian/European American-Prefer not to say                -0.58588793
## White/Caucasian/European American-Some other race                  -0.38291863
##                                                                          upr
## Asian/Asian American-American Indian/Alaska Native                 0.6421480
## Black/African American-American Indian/Alaska Native               0.9185385
## Multi-racial-American Indian/Alaska Native                         0.7015350
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     1.1508215
## Prefer not to say-American Indian/Alaska Native                    0.8604619
## Some other race-American Indian/Alaska Native                      0.8442545
## White/Caucasian/European American-American Indian/Alaska Native    0.7214272
## Black/African American-Asian/Asian American                        0.5821063
## Multi-racial-Asian/Asian American                                  0.3484056
## Native Hawaiian/Pacific Islander-Asian/Asian American              1.1716973
## Prefer not to say-Asian/Asian American                             0.7015067
## Some other race-Asian/Asian American                               0.5199037
## White/Caucasian/European American-Asian/Asian American             0.2909216
## Multi-racial-Black/African American                                0.1433418
## Native Hawaiian/Pacific Islander-Black/African American            0.9278903
## Prefer not to say-Black/African American                           0.4697805
## Some other race-Black/African American                             0.3091608
## White/Caucasian/European American-Black/African American           0.1067344
## Native Hawaiian/Pacific Islander-Multi-racial                      1.1318849
## Prefer not to say-Multi-racial                                     0.6690537
## Some other race-Multi-racial                                       0.5006598
## White/Caucasian/European American-Multi-racial                     0.2896106
## Prefer not to say-Native Hawaiian/Pacific Islander                 1.2350216
## Some other race-Native Hawaiian/Pacific Islander                   1.2188142
## White/Caucasian/European American-Native Hawaiian/Pacific Islander 1.0959868
## Some other race-Prefer not to say                                  0.7538803
## White/Caucasian/European American-Prefer not to say                0.6050522
## White/Caucasian/European American-Some other race                  0.2060924
##                                                                        p adj
## Asian/Asian American-American Indian/Alaska Native                 0.9147952
## Black/African American-American Indian/Alaska Native               0.9995316
## Multi-racial-American Indian/Alaska Native                         0.9552332
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     0.9955258
## Prefer not to say-American Indian/Alaska Native                    0.9849026
## Some other race-American Indian/Alaska Native                      0.9957828
## White/Caucasian/European American-American Indian/Alaska Native    0.9728448
## Black/African American-Asian/Asian American                        0.2169375
## Multi-racial-Asian/Asian American                                  0.9996418
## Native Hawaiian/Pacific Islander-Asian/Asian American              0.9999989
## Prefer not to say-Asian/Asian American                             0.9999161
## Some other race-Asian/Asian American                               0.7390686
## White/Caucasian/European American-Asian/Asian American             0.8519409
## Multi-racial-Black/African American                                0.6152219
## Native Hawaiian/Pacific Islander-Black/African American            0.9996635
## Prefer not to say-Black/African American                           0.9912267
## Some other race-Black/African American                             0.9986043
## White/Caucasian/European American-Black/African American           0.5810585
## Native Hawaiian/Pacific Islander-Multi-racial                      1.0000000
## Prefer not to say-Multi-racial                                     0.9999999
## Some other race-Multi-racial                                       0.9613213
## White/Caucasian/European American-Multi-racial                     0.9995304
## Prefer not to say-Native Hawaiian/Pacific Islander                 1.0000000
## Some other race-Native Hawaiian/Pacific Islander                   0.9999932
## White/Caucasian/European American-Native Hawaiian/Pacific Islander 1.0000000
## Some other race-Prefer not to say                                  0.9998224
## White/Caucasian/European American-Prefer not to say                1.0000000
## White/Caucasian/European American-Some other race                  0.9849366
```

```
## 
## ### Tukey HSD Post-hoc: Certainty by Race
```

```
##   Tukey multiple comparisons of means
##     95% family-wise confidence level
## 
## Fit: aov(formula = Avg_Certainty ~ Race, data = df)
## 
## $Race
##                                                                            diff
## Asian/Asian American-American Indian/Alaska Native                 -0.452054510
## Black/African American-American Indian/Alaska Native               -0.191955775
## Multi-racial-American Indian/Alaska Native                         -0.402454805
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     -0.374559695
## Prefer not to say-American Indian/Alaska Native                    -0.369339671
## Some other race-American Indian/Alaska Native                      -0.271344389
## White/Caucasian/European American-American Indian/Alaska Native    -0.359757519
## Black/African American-Asian/Asian American                         0.260098735
## Multi-racial-Asian/Asian American                                   0.049599706
## Native Hawaiian/Pacific Islander-Asian/Asian American               0.077494815
## Prefer not to say-Asian/Asian American                              0.082714839
## Some other race-Asian/Asian American                                0.180710122
## White/Caucasian/European American-Asian/Asian American              0.092296991
## Multi-racial-Black/African American                                -0.210499029
## Native Hawaiian/Pacific Islander-Black/African American            -0.182603920
## Prefer not to say-Black/African American                           -0.177383896
## Some other race-Black/African American                             -0.079388614
## White/Caucasian/European American-Black/African American           -0.167801744
## Native Hawaiian/Pacific Islander-Multi-racial                       0.027895110
## Prefer not to say-Multi-racial                                      0.033115134
## Some other race-Multi-racial                                        0.131110416
## White/Caucasian/European American-Multi-racial                      0.042697285
## Prefer not to say-Native Hawaiian/Pacific Islander                  0.005220024
## Some other race-Native Hawaiian/Pacific Islander                    0.103215306
## White/Caucasian/European American-Native Hawaiian/Pacific Islander  0.014802176
## Some other race-Prefer not to say                                   0.097995282
## White/Caucasian/European American-Prefer not to say                 0.009582152
## White/Caucasian/European American-Some other race                  -0.088413131
##                                                                            lwr
## Asian/Asian American-American Indian/Alaska Native                 -1.54625699
## Black/African American-American Indian/Alaska Native               -1.30245001
## Multi-racial-American Indian/Alaska Native                         -1.50644463
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     -1.89994084
## Prefer not to say-American Indian/Alaska Native                    -1.59914127
## Some other race-American Indian/Alaska Native                      -1.38694325
## White/Caucasian/European American-American Indian/Alaska Native    -1.44094219
## Black/African American-Asian/Asian American                        -0.06190885
## Multi-racial-Asian/Asian American                                  -0.24920619
## Native Hawaiian/Pacific Islander-Asian/Asian American              -1.01670767
## Prefer not to say-Asian/Asian American                             -0.53607705
## Some other race-Asian/Asian American                               -0.15848343
## White/Caucasian/European American-Asian/Asian American             -0.10632762
## Multi-racial-Black/African American                                -0.56433986
## Native Hawaiian/Pacific Islander-Black/African American            -1.29309816
## Prefer not to say-Black/African American                           -0.82454831
## Some other race-Black/African American                             -0.46793802
## White/Caucasian/European American-Black/African American           -0.44233791
## Native Hawaiian/Pacific Islander-Multi-racial                      -1.07609471
## Prefer not to say-Multi-racial                                     -0.60282343
## Some other race-Multi-racial                                       -0.23843893
## White/Caucasian/European American-Multi-racial                     -0.20421603
## Prefer not to say-Native Hawaiian/Pacific Islander                 -1.22458157
## Some other race-Native Hawaiian/Pacific Islander                   -1.01238356
## White/Caucasian/European American-Native Hawaiian/Pacific Islander -1.06638250
## Some other race-Prefer not to say                                  -0.55788974
## White/Caucasian/European American-Prefer not to say                -0.58588793
## White/Caucasian/European American-Some other race                  -0.38291863
##                                                                          upr
## Asian/Asian American-American Indian/Alaska Native                 0.6421480
## Black/African American-American Indian/Alaska Native               0.9185385
## Multi-racial-American Indian/Alaska Native                         0.7015350
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     1.1508215
## Prefer not to say-American Indian/Alaska Native                    0.8604619
## Some other race-American Indian/Alaska Native                      0.8442545
## White/Caucasian/European American-American Indian/Alaska Native    0.7214272
## Black/African American-Asian/Asian American                        0.5821063
## Multi-racial-Asian/Asian American                                  0.3484056
## Native Hawaiian/Pacific Islander-Asian/Asian American              1.1716973
## Prefer not to say-Asian/Asian American                             0.7015067
## Some other race-Asian/Asian American                               0.5199037
## White/Caucasian/European American-Asian/Asian American             0.2909216
## Multi-racial-Black/African American                                0.1433418
## Native Hawaiian/Pacific Islander-Black/African American            0.9278903
## Prefer not to say-Black/African American                           0.4697805
## Some other race-Black/African American                             0.3091608
## White/Caucasian/European American-Black/African American           0.1067344
## Native Hawaiian/Pacific Islander-Multi-racial                      1.1318849
## Prefer not to say-Multi-racial                                     0.6690537
## Some other race-Multi-racial                                       0.5006598
## White/Caucasian/European American-Multi-racial                     0.2896106
## Prefer not to say-Native Hawaiian/Pacific Islander                 1.2350216
## Some other race-Native Hawaiian/Pacific Islander                   1.2188142
## White/Caucasian/European American-Native Hawaiian/Pacific Islander 1.0959868
## Some other race-Prefer not to say                                  0.7538803
## White/Caucasian/European American-Prefer not to say                0.6050522
## White/Caucasian/European American-Some other race                  0.2060924
##                                                                        p adj
## Asian/Asian American-American Indian/Alaska Native                 0.9147952
## Black/African American-American Indian/Alaska Native               0.9995316
## Multi-racial-American Indian/Alaska Native                         0.9552332
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     0.9955258
## Prefer not to say-American Indian/Alaska Native                    0.9849026
## Some other race-American Indian/Alaska Native                      0.9957828
## White/Caucasian/European American-American Indian/Alaska Native    0.9728448
## Black/African American-Asian/Asian American                        0.2169375
## Multi-racial-Asian/Asian American                                  0.9996418
## Native Hawaiian/Pacific Islander-Asian/Asian American              0.9999989
## Prefer not to say-Asian/Asian American                             0.9999161
## Some other race-Asian/Asian American                               0.7390686
## White/Caucasian/European American-Asian/Asian American             0.8519409
## Multi-racial-Black/African American                                0.6152219
## Native Hawaiian/Pacific Islander-Black/African American            0.9996635
## Prefer not to say-Black/African American                           0.9912267
## Some other race-Black/African American                             0.9986043
## White/Caucasian/European American-Black/African American           0.5810585
## Native Hawaiian/Pacific Islander-Multi-racial                      1.0000000
## Prefer not to say-Multi-racial                                     0.9999999
## Some other race-Multi-racial                                       0.9613213
## White/Caucasian/European American-Multi-racial                     0.9995304
## Prefer not to say-Native Hawaiian/Pacific Islander                 1.0000000
## Some other race-Native Hawaiian/Pacific Islander                   0.9999932
## White/Caucasian/European American-Native Hawaiian/Pacific Islander 1.0000000
## Some other race-Prefer not to say                                  0.9998224
## White/Caucasian/European American-Prefer not to say                1.0000000
## White/Caucasian/European American-Some other race                  0.9849366
```

```
## 
## ### Tukey HSD Post-hoc: IDK by Race
```

```
##   Tukey multiple comparisons of means
##     95% family-wise confidence level
## 
## Fit: aov(formula = IDK_Percentage ~ Race, data = df)
## 
## $Race
##                                                                          diff
## Asian/Asian American-American Indian/Alaska Native                 12.4631457
## Black/African American-American Indian/Alaska Native               11.5935485
## Multi-racial-American Indian/Alaska Native                         11.3500876
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native      9.5008052
## Prefer not to say-American Indian/Alaska Native                     5.4428341
## Some other race-American Indian/Alaska Native                      10.6432519
## White/Caucasian/European American-American Indian/Alaska Native     7.9354638
## Black/African American-Asian/Asian American                        -0.8695972
## Multi-racial-Asian/Asian American                                  -1.1130581
## Native Hawaiian/Pacific Islander-Asian/Asian American              -2.9623406
## Prefer not to say-Asian/Asian American                             -7.0203116
## Some other race-Asian/Asian American                               -1.8198939
## White/Caucasian/European American-Asian/Asian American             -4.5276819
## Multi-racial-Black/African American                                -0.2434609
## Native Hawaiian/Pacific Islander-Black/African American            -2.0927434
## Prefer not to say-Black/African American                           -6.1507144
## Some other race-Black/African American                             -0.9502967
## White/Caucasian/European American-Black/African American           -3.6580847
## Native Hawaiian/Pacific Islander-Multi-racial                      -1.8492824
## Prefer not to say-Multi-racial                                     -5.9072534
## Some other race-Multi-racial                                       -0.7068357
## White/Caucasian/European American-Multi-racial                     -3.4146238
## Prefer not to say-Native Hawaiian/Pacific Islander                 -4.0579710
## Some other race-Native Hawaiian/Pacific Islander                    1.1424467
## White/Caucasian/European American-Native Hawaiian/Pacific Islander -1.5653414
## Some other race-Prefer not to say                                   5.2004177
## White/Caucasian/European American-Prefer not to say                 2.4926297
## White/Caucasian/European American-Some other race                  -2.7077881
##                                                                           lwr
## Asian/Asian American-American Indian/Alaska Native                 -12.636142
## Black/African American-American Indian/Alaska Native               -13.879447
## Multi-racial-American Indian/Alaska Native                         -13.973707
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     -25.489045
## Prefer not to say-American Indian/Alaska Native                    -22.766885
## Some other race-American Indian/Alaska Native                      -14.946836
## White/Caucasian/European American-American Indian/Alaska Native    -16.865028
## Black/African American-Asian/Asian American                         -8.255946
## Multi-racial-Asian/Asian American                                   -7.967197
## Native Hawaiian/Pacific Islander-Asian/Asian American              -28.061629
## Prefer not to say-Asian/Asian American                             -21.214427
## Some other race-Asian/Asian American                                -9.600462
## White/Caucasian/European American-Asian/Asian American              -9.082797
## Multi-racial-Black/African American                                 -8.360014
## Native Hawaiian/Pacific Islander-Black/African American            -27.565739
## Prefer not to say-Black/African American                           -20.995651
## Some other race-Black/African American                              -9.863010
## White/Caucasian/European American-Black/African American            -9.954774
## Native Hawaiian/Pacific Islander-Multi-racial                      -27.173077
## Prefer not to say-Multi-racial                                     -20.494686
## Some other race-Multi-racial                                        -9.183718
## White/Caucasian/European American-Multi-racial                      -9.077606
## Prefer not to say-Native Hawaiian/Pacific Islander                 -32.267690
## Some other race-Native Hawaiian/Pacific Islander                   -24.447641
## White/Caucasian/European American-Native Hawaiian/Pacific Islander -26.365834
## Some other race-Prefer not to say                                   -9.844556
## White/Caucasian/European American-Prefer not to say                -11.166179
## White/Caucasian/European American-Some other race                   -9.462593
##                                                                            upr
## Asian/Asian American-American Indian/Alaska Native                 37.56243393
## Black/African American-American Indian/Alaska Native               37.06654395
## Multi-racial-American Indian/Alaska Native                         36.67388194
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     44.49065533
## Prefer not to say-American Indian/Alaska Native                    33.65255321
## Some other race-American Indian/Alaska Native                      36.23333949
## White/Caucasian/European American-American Indian/Alaska Native    32.73595608
## Black/African American-Asian/Asian American                         6.51675161
## Multi-racial-Asian/Asian American                                   5.74108026
## Native Hawaiian/Pacific Islander-Asian/Asian American              22.13694763
## Prefer not to say-Asian/Asian American                              7.17380349
## Some other race-Asian/Asian American                                5.96067408
## White/Caucasian/European American-Asian/Asian American              0.02743278
## Multi-racial-Black/African American                                 7.87309260
## Native Hawaiian/Pacific Islander-Black/African American            23.38025207
## Prefer not to say-Black/African American                            8.69422183
## Some other race-Black/African American                              7.96241705
## White/Caucasian/European American-Black/African American            2.63860474
## Native Hawaiian/Pacific Islander-Multi-racial                      23.47451192
## Prefer not to say-Multi-racial                                      8.68017933
## Some other race-Multi-racial                                        7.77004636
## White/Caucasian/European American-Multi-racial                      2.24835797
## Prefer not to say-Native Hawaiian/Pacific Islander                 24.15174806
## Some other race-Native Hawaiian/Pacific Islander                   26.73253433
## White/Caucasian/European American-Native Hawaiian/Pacific Islander 23.23515093
## Some other race-Prefer not to say                                  20.24539095
## White/Caucasian/European American-Prefer not to say                16.15143825
## White/Caucasian/European American-Some other race                   4.04701667
##                                                                        p adj
## Asian/Asian American-American Indian/Alaska Native                 0.8029333
## Black/African American-American Indian/Alaska Native               0.8651608
## Multi-racial-American Indian/Alaska Native                         0.8743124
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     0.9917110
## Prefer not to say-American Indian/Alaska Native                    0.9990371
## Some other race-American Indian/Alaska Native                      0.9119454
## White/Caucasian/European American-American Indian/Alaska Native    0.9782339
## Black/African American-Asian/Asian American                        0.9999646
## Multi-racial-Asian/Asian American                                  0.9996904
## Native Hawaiian/Pacific Islander-Asian/Asian American              0.9999639
## Prefer not to say-Asian/Asian American                             0.8061560
## Some other race-Asian/Asian American                               0.9966979
## White/Caucasian/European American-Asian/Asian American             0.0527186
## Multi-racial-Black/African American                                1.0000000
## Native Hawaiian/Pacific Islander-Black/African American            0.9999970
## Prefer not to say-Black/African American                           0.9135782
## Some other race-Black/African American                             0.9999820
## White/Caucasian/European American-Black/African American           0.6440772
## Native Hawaiian/Pacific Islander-Multi-racial                      0.9999987
## Prefer not to say-Multi-racial                                     0.9228516
## Some other race-Multi-racial                                       0.9999967
## White/Caucasian/European American-Multi-racial                     0.5983640
## Prefer not to say-Native Hawaiian/Pacific Islander                 0.9998624
## Some other race-Native Hawaiian/Pacific Islander                   1.0000000
## White/Caucasian/European American-Native Hawaiian/Pacific Islander 0.9999995
## Some other race-Prefer not to say                                  0.9664550
## White/Caucasian/European American-Prefer not to say                0.9993307
## White/Caucasian/European American-Some other race                  0.9266801
```

```
## 
## ### Tukey HSD Post-hoc: Endorsement by School.year
```

```
##   Tukey multiple comparisons of means
##     95% family-wise confidence level
## 
## Fit: aov(formula = mean_endorsement ~ School.year, data = df)
## 
## $School.year
##                                                               diff         lwr
## First-year student/Freshman-Fifth-year or beyond        0.20339769 -0.09941827
## Fourth-year student/Senior-Fifth-year or beyond         0.04730874 -0.26738622
## Second-year/Sophomore-Fifth-year or beyond              0.11005799 -0.19997445
## Third-year student/Junior-Fifth-year or beyond          0.02138229 -0.29051144
## Fourth-year student/Senior-First-year student/Freshman -0.15608894 -0.31683151
## Second-year/Sophomore-First-year student/Freshman      -0.09333969 -0.24475096
## Third-year student/Junior-First-year student/Freshman  -0.18201539 -0.33720224
## Second-year/Sophomore-Fourth-year student/Senior        0.06274925 -0.11120702
## Third-year student/Junior-Fourth-year student/Senior   -0.02592645 -0.20317873
## Third-year student/Junior-Second-year/Sophomore        -0.08867570 -0.25751162
##                                                                 upr     p adj
## First-year student/Freshman-Fifth-year or beyond        0.506213641 0.3534419
## Fourth-year student/Senior-Fifth-year or beyond         0.362003700 0.9940161
## Second-year/Sophomore-Fifth-year or beyond              0.420090432 0.8685181
## Third-year student/Junior-Fifth-year or beyond          0.333276024 0.9997246
## Fourth-year student/Senior-First-year student/Freshman  0.004653627 0.0618189
## Second-year/Sophomore-First-year student/Freshman       0.058071571 0.4437462
## Third-year student/Junior-First-year student/Freshman  -0.026828546 0.0121309
## Second-year/Sophomore-Fourth-year student/Senior        0.236705523 0.8616784
## Third-year student/Junior-Fourth-year student/Senior    0.151325832 0.9946149
## Third-year student/Junior-Second-year/Sophomore         0.080160222 0.6047420
```

```
## 
## ### Tukey HSD Post-hoc: Certainty by School.year
```

```
##   Tukey multiple comparisons of means
##     95% family-wise confidence level
## 
## Fit: aov(formula = Avg_Certainty ~ School.year, data = df)
## 
## $School.year
##                                                               diff         lwr
## First-year student/Freshman-Fifth-year or beyond        0.20339769 -0.09941827
## Fourth-year student/Senior-Fifth-year or beyond         0.04730874 -0.26738622
## Second-year/Sophomore-Fifth-year or beyond              0.11005799 -0.19997445
## Third-year student/Junior-Fifth-year or beyond          0.02138229 -0.29051144
## Fourth-year student/Senior-First-year student/Freshman -0.15608894 -0.31683151
## Second-year/Sophomore-First-year student/Freshman      -0.09333969 -0.24475096
## Third-year student/Junior-First-year student/Freshman  -0.18201539 -0.33720224
## Second-year/Sophomore-Fourth-year student/Senior        0.06274925 -0.11120702
## Third-year student/Junior-Fourth-year student/Senior   -0.02592645 -0.20317873
## Third-year student/Junior-Second-year/Sophomore        -0.08867570 -0.25751162
##                                                                 upr     p adj
## First-year student/Freshman-Fifth-year or beyond        0.506213641 0.3534419
## Fourth-year student/Senior-Fifth-year or beyond         0.362003700 0.9940161
## Second-year/Sophomore-Fifth-year or beyond              0.420090432 0.8685181
## Third-year student/Junior-Fifth-year or beyond          0.333276024 0.9997246
## Fourth-year student/Senior-First-year student/Freshman  0.004653627 0.0618189
## Second-year/Sophomore-First-year student/Freshman       0.058071571 0.4437462
## Third-year student/Junior-First-year student/Freshman  -0.026828546 0.0121309
## Second-year/Sophomore-Fourth-year student/Senior        0.236705523 0.8616784
## Third-year student/Junior-Fourth-year student/Senior    0.151325832 0.9946149
## Third-year student/Junior-Second-year/Sophomore         0.080160222 0.6047420
```

```
## 
## ### Tukey HSD Post-hoc: IDK by School.year
```

```
##   Tukey multiple comparisons of means
##     95% family-wise confidence level
## 
## Fit: aov(formula = IDK_Percentage ~ School.year, data = df)
## 
## $School.year
##                                                               diff       lwr
## First-year student/Freshman-Fifth-year or beyond        2.70165337 -4.195747
## Fourth-year student/Senior-Fifth-year or beyond         0.03841851 -7.129556
## Second-year/Sophomore-Fifth-year or beyond              0.20203861 -6.857296
## Third-year student/Junior-Fifth-year or beyond          0.28690900 -6.817261
## Fourth-year student/Senior-First-year student/Freshman -2.66323486 -6.324554
## Second-year/Sophomore-First-year student/Freshman      -2.49961476 -5.943393
## Third-year student/Junior-First-year student/Freshman  -2.41474436 -5.949518
## Second-year/Sophomore-Fourth-year student/Senior        0.16362009 -3.794326
## Third-year student/Junior-Fourth-year student/Senior    0.24849049 -3.788879
## Third-year student/Junior-Second-year/Sophomore         0.08487040 -3.756315
##                                                              upr     p adj
## First-year student/Freshman-Fifth-year or beyond       9.5990535 0.8216209
## Fourth-year student/Senior-Fifth-year or beyond        7.2063930 1.0000000
## Second-year/Sophomore-Fifth-year or beyond             7.2613737 0.9999915
## Third-year student/Junior-Fifth-year or beyond         7.3910785 0.9999665
## Fourth-year student/Senior-First-year student/Freshman 0.9980842 0.2725245
## Second-year/Sophomore-First-year student/Freshman      0.9441638 0.2746328
## Third-year student/Junior-First-year student/Freshman  1.1200291 0.3358827
## Second-year/Sophomore-Fourth-year student/Senior       4.1215666 0.9999632
## Third-year student/Junior-Fourth-year student/Senior   4.2858600 0.9998205
## Third-year student/Junior-Second-year/Sophomore        3.9260559 0.9999970
```

```
## Warning: `aes_string()` was deprecated in ggplot2 3.0.0.
## ℹ Please use tidy evaluation idioms with `aes()`.
## ℹ See also `vignette("ggplot2-in-packages")` for more information.
## This warning is displayed once every 8 hours.
## Call `lifecycle::last_lifecycle_warnings()` to see where this warning was
## generated.
```

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-correctness-archive_files/figure-docx/supplementary Tukey and plots-1.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-correctness-archive_files/figure-docx/supplementary Tukey and plots-2.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-correctness-archive_files/figure-docx/supplementary Tukey and plots-3.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-correctness-archive_files/figure-docx/supplementary Tukey and plots-4.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-correctness-archive_files/figure-docx/supplementary Tukey and plots-5.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-correctness-archive_files/figure-docx/supplementary Tukey and plots-6.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-correctness-archive_files/figure-docx/supplementary Tukey and plots-7.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-correctness-archive_files/figure-docx/supplementary Tukey and plots-8.png)<!-- -->

```
## Warning: Removed 1 row containing non-finite outside the scale range
## (`stat_summary()`).
```

```
## Warning: Removed 1 row containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-correctness-archive_files/figure-docx/supplementary Tukey and plots-9.png)<!-- -->

```
## Warning: Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
## Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
```

![](July-correctness-archive_files/figure-docx/supplementary Tukey and plots-10.png)<!-- -->

```
## Warning: Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
## Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
```

![](July-correctness-archive_files/figure-docx/supplementary Tukey and plots-11.png)<!-- -->

```
## Warning: Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
## Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
```

![](July-correctness-archive_files/figure-docx/supplementary Tukey and plots-12.png)<!-- -->

# Second Supplementary 

Table: Table S1: Top 10 Myths With Lowest IDK Rates

|Myth              |  IDK_Rate|
|:-----------------|---------:|
|Myth 15 certainty | 0.0502513|
|Myth 34 certainty | 0.0871731|
|Myth 7 certainty  | 0.0958386|
|Myth 45 certainty | 0.0992462|
|Myth 61 certainty | 0.1044586|
|Myth 48 certainty | 0.1143216|
|Myth 18 certainty | 0.1182390|
|Myth 13 certainty | 0.1220126|
|Myth 28 certainty | 0.1279799|
|Myth 1 certainty  | 0.1336696|

```
## 
## ### Logistic Regression Results: Accuracy by Source
```

```
## 
## Call:
## glm(formula = accuracy ~ factor(Source), family = binomial, data = long_df)
## 
## Coefficients:
##                                                           Estimate Std. Error
## (Intercept)                                               -0.63394    0.01573
## factor(Source)I have never heard or read about this topic -0.87676    0.02616
## factor(Source)In a class in high school or college         0.14532    0.02126
##                                                           z value Pr(>|z|)    
## (Intercept)                                               -40.297  < 2e-16 ***
## factor(Source)I have never heard or read about this topic -33.510  < 2e-16 ***
## factor(Source)In a class in high school or college          6.837 8.11e-12 ***
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
## (Dispersion parameter for binomial family taken to be 1)
## 
##     Null deviance: 67114  on 54052  degrees of freedom
## Residual deviance: 65213  on 54050  degrees of freedom
## AIC: 65219
## 
## Number of Fisher Scoring iterations: 4
```

![](July-correctness-archive_files/figure-docx/second supplementary-1.png)<!-- -->

Table: Table S2: Per-Myth Certainty Means and SDs

|Myth    |       Mean|       SD|
|:-------|----------:|--------:|
|Myth 1  |  1.5926860| 1.279914|
|Myth 2  |  1.3417402| 1.212513|
|Myth 3  |  1.1765448| 1.289665|
|Myth 4  |  0.8322825| 1.661619|
|Myth 5  | -0.1563682| 1.119507|
|Myth 6  | -0.1856061| 1.306270|
|Myth 7  | -1.5901639| 1.579462|
|Myth 8  | -0.9332494| 1.741657|
|Myth 9  | -1.5208071| 1.467625|
|Myth 10 | -0.2686003| 1.356702|
|Myth 11 | -0.8716981| 1.753339|
|Myth 12 |  0.5496855| 1.520965|
|Myth 13 |  1.4553459| 1.419176|
|Myth 14 |  0.0389937| 1.630855|
|Myth 15 |  1.8680905| 1.458503|
|Myth 16 | -0.7726131| 1.737432|
|Myth 17 |  0.2851759| 1.594118|
|Myth 18 |  1.5899371| 1.264871|
|Myth 19 | -1.2842767| 1.605937|
|Myth 20 | -0.6817610| 1.850347|
|Myth 21 | -0.2170640| 1.663021|
|Myth 22 |  0.5570891| 1.312221|
|Myth 23 | -0.5897114| 1.403887|
|Myth 24 |  0.2484316| 1.086007|
|Myth 25 |  0.8933501| 1.248081|
|Myth 26 | -0.1819322| 1.560593|
|Myth 27 | -0.0765370| 1.662599|
|Myth 28 | -0.8971142| 1.951537|
|Myth 29 | -0.4629862| 1.811520|
|Myth 30 |  0.3538269| 1.791318|
|Myth 31 |  0.4084682| 1.432619|
|Myth 32 |  0.1793275| 1.392076|
|Myth 33 |  0.7347447| 1.805540|
|Myth 34 | -2.0186800| 1.314944|
|Myth 35 |  0.0621891| 1.469868|
|Myth 36 |  0.1731009| 1.268720|
|Myth 37 | -0.4850746| 1.537745|
|Myth 38 |  0.7745953| 1.489030|
|Myth 39 | -0.7173101| 1.671542|
|Myth 40 | -0.2615193| 1.463215|
|Myth 41 |  1.0263819| 1.507401|
|Myth 42 | -0.3015075| 1.453531|
|Myth 43 | -0.2675879| 1.530406|
|Myth 44 |  0.9711055| 1.249068|
|Myth 45 |  1.8015075| 1.252237|
|Myth 46 | -0.3266332| 1.644153|
|Myth 47 |  0.2035176| 1.531649|
|Myth 48 |  0.8668342| 1.566105|
|Myth 49 | -1.0037688| 1.362106|
|Myth 50 |  0.5741206| 1.237073|
|Myth 51 |  0.1482412| 1.460812|
|Myth 52 |  0.3693467| 1.146727|
|Myth 53 | -0.6268844| 1.512291|
|Myth 54 |  1.2914573| 1.202922|
|Myth 55 |  1.0778894| 1.337966|
|Myth 56 |  1.1821608| 1.353582|
|Myth 57 |  0.1947236| 1.579275|
|Myth 58 |  1.3806533| 1.590721|
|Myth 59 | -0.6532663| 1.298428|
|Myth 60 |  1.1419598| 1.456695|
|Myth 61 | -0.2229299| 2.064640|
|Myth 62 | -1.8305732| 1.459691|
|Myth 64 |  0.0318066| 1.171968|
|Myth 66 |  1.1707006| 1.519904|
|Myth 67 | -0.4216561| 1.068706|
|Myth 68 |  0.1312102| 1.300258|
|Myth 69 |  0.7248408| 1.770134|
|Myth 71 |  1.5154512| 1.259644|
|Myth 72 |  0.2274413| 1.621388|
|NA      |         NA|       NA|
|NA      |         NA|       NA|
# July 14 additional work
## Average Responses by Year in School and Psych Major Status


Table: Table Y. Average Misconception Response Across All Myths by Year in School and Psychology Major Status

|School.year                 |Is.Psych.Major | OverallMean| OverallSD|   N|
|:---------------------------|:--------------|-----------:|---------:|---:|
|Fifth-year or beyond        |FALSE          |        0.09|      0.44|  18|
|Fifth-year or beyond        |TRUE           |        0.19|      0.73|  16|
|First-year student/Freshman |FALSE          |        0.25|      0.51| 239|
|First-year student/Freshman |TRUE           |        0.24|      0.45|  63|
|Fourth-year student/Senior  |FALSE          |        0.18|      0.41|  90|
|Fourth-year student/Senior  |TRUE           |        0.07|      0.42|  79|
|Second-year/Sophomore       |FALSE          |        0.23|      0.50| 138|
|Second-year/Sophomore       |TRUE           |        0.08|      0.36|  68|
|Third-year student/Junior   |FALSE          |        0.14|      0.48| 107|
|Third-year student/Junior   |TRUE           |        0.09|      0.45|  82|

```
## Table X omitted from Word output (too wide). See HTML version.
```

```
## Table X omitted from Word output (too wide). See HTML version.
```



Table: Table X. Percent of Participants by Psychology Exposure Group

|Psych_Exposure |   n| Percent|
|:--------------|---:|-------:|
|High Exposure  | 108|    11.9|
|Neuro Major    |   9|     1.0|
|No Exposure    |  86|     9.5|
|Psych Major    | 265|    29.2|
|Some Exposure  | 438|    48.3|
# Do certain myths show stronger differences by year or major?

Table: Table A. ANOVA Summary with Significance Flags (p < 0.05)

| Myth| F_School.year| F_Is.Psych.Major| F_School.year.Is.Psych.Major| p_School.year| p_Is.Psych.Major| p_School.year.Is.Psych.Major|Year_sig |Major_sig |Interaction_sig |
|----:|-------------:|----------------:|----------------------------:|-------------:|----------------:|----------------------------:|:--------|:---------|:---------------|
|    7|     8.8897043|        5.3199294|                    1.5148241|     0.0000005|        0.0213441|                    0.1959150|TRUE     |TRUE      |FALSE           |
|   20|     5.8027652|       27.5785995|                    0.3065471|     0.0001324|        0.0000002|                    0.8736678|TRUE     |TRUE      |FALSE           |
|   38|     5.1527415|        7.5048551|                    0.5763443|     0.0004216|        0.0062920|                    0.6798714|TRUE     |TRUE      |FALSE           |
|   71|     4.8151532|        2.5187496|                    0.6657926|     0.0007667|        0.1128974|                    0.6158696|TRUE     |FALSE     |FALSE           |
|   53|     4.7421006|        2.1386918|                    2.3681680|     0.0008736|        0.1440256|                    0.0512514|TRUE     |FALSE     |FALSE           |
|   69|     4.3637156|        0.0009713|                    2.6214650|     0.0017031|        0.9751455|                    0.0337927|TRUE     |FALSE     |TRUE            |
|   49|     4.0194620|        0.6575939|                    0.8231137|     0.0031072|        0.4176571|                    0.5105589|TRUE     |FALSE     |FALSE           |
|   14|     3.9230771|        0.3256645|                    1.1141528|     0.0036754|        0.5683872|                    0.3485611|TRUE     |FALSE     |FALSE           |
|   59|     3.8591679|        1.7540340|                    0.4785582|     0.0041070|        0.1857568|                    0.7515109|TRUE     |FALSE     |FALSE           |
|   11|     3.8040148|        9.4260010|                    0.4254871|     0.0045199|        0.0022133|                    0.7903050|TRUE     |TRUE      |FALSE           |
|   61|     3.5972697|        4.5747860|                    1.9751902|     0.0064670|        0.0327589|                    0.0964283|TRUE     |TRUE      |FALSE           |
|   43|     3.5118246|        0.8475354|                    0.6787038|     0.0074873|        0.3575340|                    0.6068408|TRUE     |FALSE     |FALSE           |
|    2|     3.4491191|        0.0342990|                    0.6728173|     0.0083408|        0.8531204|                    0.6109519|TRUE     |FALSE     |FALSE           |
|    1|     3.2508355|        0.1438279|                    0.2855660|     0.0117106|        0.7046080|                    0.8874088|TRUE     |FALSE     |FALSE           |
|   10|     2.8845024|        2.1961029|                    1.2108274|     0.0217770|        0.1387640|                    0.3047023|TRUE     |FALSE     |FALSE           |
|    8|     2.7696526|        1.1518852|                    1.4062625|     0.0263979|        0.2834863|                    0.2300537|TRUE     |FALSE     |FALSE           |
|   67|     2.6495981|        0.3707948|                    1.3691416|     0.0322516|        0.5427505|                    0.2428860|TRUE     |FALSE     |FALSE           |
|   40|     2.6325611|        2.7014002|                    0.5267045|     0.0331584|        0.1006580|                    0.7161462|TRUE     |FALSE     |FALSE           |
|   18|     2.5757797|        0.2751098|                    0.4064963|     0.0364373|        0.6000731|                    0.8040445|TRUE     |FALSE     |FALSE           |
|   34|     2.5436753|        4.0606017|                    2.2694557|     0.0384138|        0.0442331|                    0.0601697|TRUE     |TRUE      |FALSE           |
|   41|     2.4730505|       18.0335821|                    1.3229557|     0.0431612|        0.0000243|                    0.2596845|TRUE     |TRUE      |FALSE           |
|   16|     2.4468675|        1.4097040|                    2.1864338|     0.0450575|        0.2354656|                    0.0688176|TRUE     |FALSE     |FALSE           |
|   45|     2.4318845|        7.8777458|                    0.4833389|     0.0461784|        0.0051290|                    0.7480002|TRUE     |TRUE      |FALSE           |
|    9|     2.3179545|        1.3796112|                    0.7684340|     0.0556249|        0.2405258|                    0.5459115|FALSE    |FALSE     |FALSE           |
|   42|     2.2166830|        2.1231955|                    1.5960211|     0.0655415|        0.1454845|                    0.1734114|FALSE    |FALSE     |FALSE           |
|   35|     2.2146744|        0.3124687|                    2.1957693|     0.0657453|        0.5763276|                    0.0677811|FALSE    |FALSE     |FALSE           |
|   28|     2.1216112|       24.1149586|                    0.0281679|     0.0763682|        0.0000011|                    0.9984679|FALSE    |TRUE      |FALSE           |
|   62|     1.9461763|        8.8547129|                    0.6047888|     0.1009470|        0.0030146|                    0.6592868|FALSE    |TRUE      |FALSE           |
|   66|     1.9370806|        0.0236636|                    2.0551193|     0.1024040|        0.8777841|                    0.0849431|FALSE    |FALSE     |FALSE           |
|   12|     1.8851390|        0.0283341|                    0.2375031|     0.1110929|        0.8663692|                    0.9171846|FALSE    |FALSE     |FALSE           |
|   15|     1.8637289|        0.5264763|                    1.0243491|     0.1148761|        0.4683089|                    0.3937079|FALSE    |FALSE     |FALSE           |
|   22|     1.8106243|        0.4620431|                    0.9513761|     0.1247856|        0.4968713|                    0.4335877|FALSE    |FALSE     |FALSE           |
|   37|     1.6520339|        8.4845016|                    0.6028422|     0.1592702|        0.0036828|                    0.6606871|FALSE    |TRUE      |FALSE           |
|   36|     1.6328285|        0.3343263|                    0.6718713|     0.1639928|        0.5632874|                    0.6116111|FALSE    |FALSE     |FALSE           |
|   51|     1.5485404|        0.0384210|                    0.7409859|     0.1862676|        0.8446510|                    0.5641840|FALSE    |FALSE     |FALSE           |
|   30|     1.5182261|        4.3635132|                    1.1211935|     0.1949163|        0.0370385|                    0.3452007|FALSE    |TRUE      |FALSE           |
|    4|     1.5138803|        0.3137518|                    1.0642913|     0.1961912|        0.5755478|                    0.3730977|FALSE    |FALSE     |FALSE           |
|   54|     1.4909954|        7.0581618|                    1.6994027|     0.2029925|        0.0080512|                    0.1481580|FALSE    |TRUE      |FALSE           |
|   17|     1.4618691|        0.9436107|                    1.4799689|     0.2119576|        0.3316510|                    0.2063460|FALSE    |FALSE     |FALSE           |
|   21|     1.4118115|        2.0970016|                    3.3380393|     0.2281849|        0.1479881|                    0.0100878|FALSE    |FALSE     |TRUE            |
|   23|     1.4053059|        0.2783156|                    1.9598380|     0.2303723|        0.5979566|                    0.0987775|FALSE    |FALSE     |FALSE           |
|   46|     1.3212317|        0.1757444|                    0.6619964|     0.2603311|        0.6751712|                    0.6185394|FALSE    |FALSE     |FALSE           |
|   39|     1.2837469|        0.0135725|                    0.5746387|     0.2747261|        0.9072852|                    0.6811113|FALSE    |FALSE     |FALSE           |
|   68|     1.2594920|        1.3290355|                    0.9614574|     0.2844266|        0.2493337|                    0.4279170|FALSE    |FALSE     |FALSE           |
|   25|     1.1505437|        0.3139296|                    1.2275563|     0.3314812|        0.5754388|                    0.2975915|FALSE    |FALSE     |FALSE           |
|   55|     1.1267000|       58.5737273|                    0.6138516|     0.3425934|        0.0000000|                    0.6527667|FALSE    |TRUE      |FALSE           |
|   57|     1.0772482|        0.0755859|                    0.2705806|     0.3665919|        0.7834434|                    0.8969670|FALSE    |FALSE     |FALSE           |
|   26|     1.0090238|        1.4336859|                    2.6829807|     0.4018440|        0.2315257|                    0.0304994|FALSE    |FALSE     |TRUE            |
|   29|     0.9648711|        0.3580603|                    1.6579150|     0.4259960|        0.5497583|                    0.1578579|FALSE    |FALSE     |FALSE           |
|   72|     0.8749506|        0.3500189|                    1.3983260|     0.4784092|        0.5542706|                    0.2327245|FALSE    |FALSE     |FALSE           |
|   31|     0.8741701|        0.1869842|                    0.1272236|     0.4788861|        0.6655566|                    0.9725820|FALSE    |FALSE     |FALSE           |
|    5|     0.8492615|        2.6053993|                    0.3402030|     0.4941760|        0.1069048|                    0.8508809|FALSE    |FALSE     |FALSE           |
|   50|     0.8309850|        0.6492873|                    0.6826282|     0.5055903|        0.4206122|                    0.6041076|FALSE    |FALSE     |FALSE           |
|   44|     0.8085406|        2.5340294|                    0.9622029|     0.5198391|        0.1118190|                    0.4274901|FALSE    |FALSE     |FALSE           |
|    3|     0.8070940|        0.9628887|                    1.2842968|     0.5207675|        0.3267644|                    0.2745228|FALSE    |FALSE     |FALSE           |
|   52|     0.6842748|        7.8488256|                    1.1883074|     0.6029625|        0.0052109|                    0.3144870|FALSE    |TRUE      |FALSE           |
|   47|     0.6800691|        0.8047690|                    0.5676482|     0.6058893|        0.3699471|                    0.6861998|FALSE    |FALSE     |FALSE           |
|   13|     0.6399242|        0.2858762|                    0.1178832|     0.6341419|        0.5930273|                    0.9761696|FALSE    |FALSE     |FALSE           |
|   32|     0.6303461|        0.0000172|                    0.9601086|     0.6409593|        0.9966875|                    0.4286592|FALSE    |FALSE     |FALSE           |
|   58|     0.6178960|        2.4286679|                    0.3246282|     0.6498648|        0.1195382|                    0.8615294|FALSE    |FALSE     |FALSE           |
|   27|     0.5714368|        6.0001746|                    0.3338573|     0.6834412|        0.0145222|                    0.8552398|FALSE    |TRUE      |FALSE           |
|   56|     0.5417729|        0.1006945|                    0.6797121|     0.7051009|        0.7510824|                    0.6061380|FALSE    |FALSE     |FALSE           |
|   48|     0.5191410|        3.9443471|                    0.4935295|     0.7216979|        0.0473774|                    0.7405137|FALSE    |TRUE      |FALSE           |
|   24|     0.5178378|        2.0049511|                    4.0666782|     0.7226548|        0.1571835|                    0.0028613|FALSE    |FALSE     |TRUE            |
|    6|     0.5165950|        0.0540361|                    0.5266194|     0.7235675|        0.8162444|                    0.7162090|FALSE    |FALSE     |FALSE           |
|   19|     0.5044773|        0.7067352|                    0.9273587|     0.7324691|        0.4007868|                    0.4473422|FALSE    |FALSE     |FALSE           |
|   64|     0.2642213|        0.0701084|                    0.8748174|     0.9009509|        0.7912496|                    0.4785043|FALSE    |FALSE     |FALSE           |
|   33|     0.2022468|        0.1059298|                    0.8923111|     0.9371569|        0.7449126|                    0.4679577|FALSE    |FALSE     |FALSE           |
|   60|     0.1000278|        0.6037955|                    2.6617419|     0.9824344|        0.4373682|                    0.0315967|FALSE    |FALSE     |TRUE            |



Table: Table B. Top 5 Myths with Strongest Year Effects

| Myth| F_School.year| F_Is.Psych.Major| F_School.year.Is.Psych.Major| p_School.year| p_Is.Psych.Major| p_School.year.Is.Psych.Major|Year_sig |Major_sig |Interaction_sig |
|----:|-------------:|----------------:|----------------------------:|-------------:|----------------:|----------------------------:|:--------|:---------|:---------------|
|    7|      8.889704|         5.319929|                    1.5148241|     0.0000005|        0.0213441|                    0.1959150|TRUE     |TRUE      |FALSE           |
|   20|      5.802765|        27.578599|                    0.3065471|     0.0001324|        0.0000002|                    0.8736678|TRUE     |TRUE      |FALSE           |
|   38|      5.152742|         7.504855|                    0.5763443|     0.0004216|        0.0062920|                    0.6798714|TRUE     |TRUE      |FALSE           |
|   71|      4.815153|         2.518750|                    0.6657926|     0.0007667|        0.1128974|                    0.6158696|TRUE     |FALSE     |FALSE           |
|   53|      4.742101|         2.138692|                    2.3681680|     0.0008736|        0.1440256|                    0.0512514|TRUE     |FALSE     |FALSE           |



Table: Table C. Top 5 Myths with Strongest Psych Major Effects

| Myth| F_School.year| F_Is.Psych.Major| F_School.year.Is.Psych.Major| p_School.year| p_Is.Psych.Major| p_School.year.Is.Psych.Major|Year_sig |Major_sig |Interaction_sig |
|----:|-------------:|----------------:|----------------------------:|-------------:|----------------:|----------------------------:|:--------|:---------|:---------------|
|   55|      1.126700|        58.573727|                    0.6138516|     0.3425934|        0.0000000|                    0.6527667|FALSE    |TRUE      |FALSE           |
|   20|      5.802765|        27.578599|                    0.3065471|     0.0001324|        0.0000002|                    0.8736678|TRUE     |TRUE      |FALSE           |
|   28|      2.121611|        24.114959|                    0.0281679|     0.0763682|        0.0000011|                    0.9984679|FALSE    |TRUE      |FALSE           |
|   41|      2.473050|        18.033582|                    1.3229557|     0.0431612|        0.0000243|                    0.2596845|TRUE     |TRUE      |FALSE           |
|   11|      3.804015|         9.426001|                    0.4254871|     0.0045199|        0.0022133|                    0.7903050|TRUE     |TRUE      |FALSE           |



Table: Table D. Top 5 Myths with Strongest Year × Psych Major Interactions

| Myth| F_School.year| F_Is.Psych.Major| F_School.year.Is.Psych.Major| p_School.year| p_Is.Psych.Major| p_School.year.Is.Psych.Major|Year_sig |Major_sig |Interaction_sig |
|----:|-------------:|----------------:|----------------------------:|-------------:|----------------:|----------------------------:|:--------|:---------|:---------------|
|   24|     0.5178378|        2.0049511|                     4.066678|     0.7226548|        0.1571835|                    0.0028613|FALSE    |FALSE     |TRUE            |
|   21|     1.4118115|        2.0970016|                     3.338039|     0.2281849|        0.1479881|                    0.0100878|FALSE    |FALSE     |TRUE            |
|   26|     1.0090238|        1.4336859|                     2.682981|     0.4018440|        0.2315257|                    0.0304994|FALSE    |FALSE     |TRUE            |
|   60|     0.1000278|        0.6037955|                     2.661742|     0.9824344|        0.4373682|                    0.0315967|FALSE    |FALSE     |TRUE            |
|   69|     4.3637156|        0.0009713|                     2.621465|     0.0017031|        0.9751455|                    0.0337927|TRUE     |FALSE     |TRUE            |

```
## [[1]]
```

![](July-correctness-archive_files/figure-docx/myths by year or major-1.png)<!-- -->

```
## 
## [[2]]
```

![](July-correctness-archive_files/figure-docx/myths by year or major-2.png)<!-- -->

```
## 
## [[3]]
```

![](July-correctness-archive_files/figure-docx/myths by year or major-3.png)<!-- -->

```
## 
## [[4]]
```

![](July-correctness-archive_files/figure-docx/myths by year or major-4.png)<!-- -->

```
## 
## [[5]]
```

![](July-correctness-archive_files/figure-docx/myths by year or major-5.png)<!-- -->

# Are there “sticky” myths or “learning” myths?
# Myth change from freshmen to seniors

Table: Table E. Learning Myths: Largest Change in Mean Response (Freshmen to Seniors)

| Myth| First-year student/Freshman| Fourth-year student/Senior|     Change|Type     |
|----:|---------------------------:|--------------------------:|----------:|:--------|
|    7|                  -1.1461538|                 -1.8775510| -0.7313972|Learning |
|   61|                   0.0232558|                 -0.7039474| -0.7272032|Learning |
|   38|                   0.4719101|                  0.9802632|  0.5083530|Learning |



Table: Table F. Sticky Myths: Smallest Change in Mean Response (Freshmen to Seniors)

| Myth| First-year student/Freshman| Fourth-year student/Senior|     Change|Type   |
|----:|---------------------------:|--------------------------:|----------:|:------|
|   49|                  -0.7509579|                 -1.2214765| -0.4705187|Sticky |
|   20|                  -0.3270677|                 -0.7933333| -0.4662657|Sticky |
|   71|                   1.3108614|                  1.7466667|  0.4358052|Sticky |
|   28|                  -0.6292135|                 -1.0592105| -0.4299970|Sticky |
|   69|                   0.8294574|                  0.4144737| -0.4149837|Sticky |
|    1|                   1.3692308|                  1.7823129|  0.4130822|Sticky |
|   11|                  -0.6090226|                 -1.0133333| -0.4043108|Sticky |
|    9|                  -1.3461538|                 -1.7414966| -0.3953428|Sticky |
|   21|                  -0.3520599|                  0.0394737|  0.3915336|Sticky |
|   53|                  -0.3218391|                 -0.6800000| -0.3581609|Sticky |
|   59|                  -0.4521073|                 -0.7866667| -0.3345594|Sticky |
|    8|                  -0.6730769|                 -1.0000000| -0.3269231|Sticky |
|   39|                  -0.5955056|                 -0.9210526| -0.3255470|Sticky |
|   45|                   1.6551724|                  1.9798658|  0.3246934|Sticky |
|   66|                   1.2829457|                  0.9605263| -0.3224194|Sticky |
|   57|                   0.3103448|                  0.0133333| -0.2970115|Sticky |
|   67|                  -0.2519380|                 -0.5394737| -0.2875357|Sticky |
|   16|                  -0.5187970|                 -0.8000000| -0.2812030|Sticky |
|   35|                   0.2734082|                  0.0000000| -0.2734082|Sticky |
|   15|                   1.8721805|                  1.6000000| -0.2721805|Sticky |
|   54|                   1.1647510|                  1.4266667|  0.2619157|Sticky |
|   34|                  -1.8501873|                 -2.1118421| -0.2616548|Sticky |
|   72|                   0.3370787|                  0.0866667| -0.2504120|Sticky |
|   30|                   0.5617978|                  0.3157895| -0.2460083|Sticky |
|   40|                  -0.1235955|                 -0.3552632| -0.2316677|Sticky |
|   29|                  -0.2883895|                 -0.5197368| -0.2313473|Sticky |
|   55|                   1.0038314|                  1.2333333|  0.2295019|Sticky |
|   41|                   0.8237548|                  1.0469799|  0.2232251|Sticky |
|   68|                   0.2054264|                 -0.0131579| -0.2185843|Sticky |
|   22|                   0.7265918|                  0.5197368| -0.2068549|Sticky |
|   18|                   1.5075188|                  1.7133333|  0.2058145|Sticky |
|    2|                   1.3192308|                  1.1156463| -0.2035845|Sticky |
|   47|                   0.1111111|                  0.3020134|  0.1909023|Sticky |
|   62|                  -1.6395349|                 -1.8223684| -0.1828335|Sticky |
|   36|                   0.2546816|                  0.0723684| -0.1823132|Sticky |
|   42|                  -0.3218391|                 -0.4899329| -0.1680938|Sticky |
|   43|                  -0.0919540|                 -0.2550336| -0.1630795|Sticky |
|   10|                  -0.0846154|                 -0.2448980| -0.1602826|Sticky |
|   24|                   0.3220974|                  0.1776316| -0.1444658|Sticky |
|   58|                   1.3256705|                  1.4666667|  0.1409962|Sticky |
|   19|                  -1.1729323|                 -1.3066667| -0.1337343|Sticky |
|   46|                  -0.1609195|                 -0.2885906| -0.1276711|Sticky |
|   14|                   0.1203008|                  0.2466667|  0.1263659|Sticky |
|   31|                   0.3183521|                  0.4276316|  0.1092795|Sticky |
|    6|                  -0.1737452|                 -0.2789116| -0.1051664|Sticky |
|    4|                   0.8230769|                  0.9251701|  0.1020931|Sticky |
|   56|                   1.1187739|                  1.2133333|  0.0945594|Sticky |
|   12|                   0.6240602|                  0.5400000| -0.0840602|Sticky |
|   33|                   0.7003745|                  0.7828947|  0.0825202|Sticky |
|    3|                   1.2538462|                  1.1768707| -0.0769754|Sticky |
|   27|                  -0.0187266|                 -0.0921053| -0.0733787|Sticky |
|   13|                   1.3834586|                  1.4533333|  0.0698747|Sticky |
|   26|                  -0.1161049|                 -0.1842105| -0.0681057|Sticky |
|   60|                   1.1724138|                  1.1066667| -0.0657471|Sticky |
|   17|                   0.3947368|                  0.4533333|  0.0585965|Sticky |
|   52|                   0.3984674|                  0.3400000| -0.0584674|Sticky |
|   25|                   0.8202247|                  0.8750000|  0.0547753|Sticky |
|   32|                   0.1910112|                  0.2434211|  0.0524098|Sticky |
|   37|                  -0.5955056|                 -0.5460526|  0.0494530|Sticky |
|   48|                   0.8582375|                  0.8993289|  0.0410913|Sticky |
|   23|                  -0.6329588|                 -0.5921053|  0.0408535|Sticky |
|   64|                   0.0193798|                 -0.0197368| -0.0391167|Sticky |
|   51|                   0.1609195|                  0.1933333|  0.0324138|Sticky |
|   44|                   1.0421456|                  1.0201342| -0.0220114|Sticky |
|   50|                   0.5019157|                  0.5234899|  0.0215742|Sticky |
|    5|                  -0.1500000|                 -0.1292517|  0.0207483|Sticky |
#  Is there a developmental trend across years in school?

```
## 
## Call:
## lm(formula = MeanResponse ~ School.year * Is.Psych.Major, data = participant_means)
## 
## Residuals:
##      Min       1Q   Median       3Q      Max 
## -1.29216 -0.29003 -0.02845  0.25638  2.40047 
## 
## Coefficients:
##                                                           Estimate Std. Error
## (Intercept)                                                0.08710    0.11135
## School.yearFirst-year student/Freshman                     0.16158    0.11547
## School.yearFourth-year student/Senior                      0.09707    0.12198
## School.yearSecond-year/Sophomore                           0.14425    0.11839
## School.yearThird-year student/Junior                       0.05696    0.12036
## Is.Psych.MajorTRUE                                         0.10663    0.16232
## School.yearFirst-year student/Freshman:Is.Psych.MajorTRUE -0.11893    0.17557
## School.yearFourth-year student/Senior:Is.Psych.MajorTRUE  -0.22135    0.17792
## School.yearSecond-year/Sophomore:Is.Psych.MajorTRUE       -0.26088    0.17677
## School.yearThird-year student/Junior:Is.Psych.MajorTRUE   -0.16116    0.17651
##                                                           t value Pr(>|t|)
## (Intercept)                                                 0.782    0.434
## School.yearFirst-year student/Freshman                      1.399    0.162
## School.yearFourth-year student/Senior                       0.796    0.426
## School.yearSecond-year/Sophomore                            1.218    0.223
## School.yearThird-year student/Junior                        0.473    0.636
## Is.Psych.MajorTRUE                                          0.657    0.511
## School.yearFirst-year student/Freshman:Is.Psych.MajorTRUE  -0.677    0.498
## School.yearFourth-year student/Senior:Is.Psych.MajorTRUE   -1.244    0.214
## School.yearSecond-year/Sophomore:Is.Psych.MajorTRUE        -1.476    0.140
## School.yearThird-year student/Junior:Is.Psych.MajorTRUE    -0.913    0.361
## 
## Residual standard error: 0.4724 on 890 degrees of freedom
## Multiple R-squared:  0.02141,	Adjusted R-squared:  0.01151 
## F-statistic: 2.163 on 9 and 890 DF,  p-value: 0.0225
```

![](July-correctness-archive_files/figure-docx/developmental trend-1.png)<!-- -->
# Do psych majors outperform non-majors within each year?

```
## $emmeans
## School.year = Fifth-year or beyond:
##  Is.Psych.Major emmean     SE  df lower.CL upper.CL
##  FALSE          0.0871 0.1110 890  -0.1314    0.306
##   TRUE          0.1937 0.1180 890  -0.0381    0.426
## 
## School.year = First-year student/Freshman:
##  Is.Psych.Major emmean     SE  df lower.CL upper.CL
##  FALSE          0.2487 0.0306 890   0.1887    0.309
##   TRUE          0.2364 0.0595 890   0.1196    0.353
## 
## School.year = Fourth-year student/Senior:
##  Is.Psych.Major emmean     SE  df lower.CL upper.CL
##  FALSE          0.1842 0.0498 890   0.0864    0.282
##   TRUE          0.0694 0.0532 890  -0.0349    0.174
## 
## School.year = Second-year/Sophomore:
##  Is.Psych.Major emmean     SE  df lower.CL upper.CL
##  FALSE          0.2313 0.0402 890   0.1524    0.310
##   TRUE          0.0771 0.0573 890  -0.0353    0.190
## 
## School.year = Third-year student/Junior:
##  Is.Psych.Major emmean     SE  df lower.CL upper.CL
##  FALSE          0.1441 0.0457 890   0.0544    0.234
##   TRUE          0.0895 0.0522 890  -0.0129    0.192
## 
## Confidence level used: 0.95 
## 
## $contrasts
## School.year = Fifth-year or beyond:
##  contrast     estimate     SE  df t.ratio p.value
##  FALSE - TRUE  -0.1066 0.1620 890  -0.657  0.5114
## 
## School.year = First-year student/Freshman:
##  contrast     estimate     SE  df t.ratio p.value
##  FALSE - TRUE   0.0123 0.0669 890   0.184  0.8542
## 
## School.year = Fourth-year student/Senior:
##  contrast     estimate     SE  df t.ratio p.value
##  FALSE - TRUE   0.1147 0.0728 890   1.575  0.1156
## 
## School.year = Second-year/Sophomore:
##  contrast     estimate     SE  df t.ratio p.value
##  FALSE - TRUE   0.1542 0.0700 890   2.204  0.0278
## 
## School.year = Third-year student/Junior:
##  contrast     estimate     SE  df t.ratio p.value
##  FALSE - TRUE   0.0545 0.0693 890   0.786  0.4319
```



Table: Table G. Pairwise Comparisons of Psychology Major vs Non-Major Within Each Year

|contrast     |School.year                 |   estimate|        SE|  df|    t.ratio|   p.value|
|:------------|:---------------------------|----------:|---------:|---:|----------:|---------:|
|FALSE - TRUE |Fifth-year or beyond        | -0.1066336| 0.1623237| 890| -0.6569193| 0.5114026|
|FALSE - TRUE |First-year student/Freshman |  0.0122998| 0.0669072| 890|  0.1838339| 0.8541856|
|FALSE - TRUE |Fourth-year student/Senior  |  0.1147205| 0.0728362| 890|  1.5750470| 0.1156010|
|FALSE - TRUE |Second-year/Sophomore       |  0.1542453| 0.0699968| 890|  2.2036033| 0.0278077|
|FALSE - TRUE |Third-year student/Junior   |  0.0545248| 0.0693379| 890|  0.7863629| 0.4318642|
# Numbers

```
## # A tibble: 10 × 5
##    Year                        Major OverallMean OverallSD     N
##    <chr>                       <chr>       <dbl>     <dbl> <int>
##  1 Fifth-year or beyond        FALSE        0.09      0.44    18
##  2 Fifth-year or beyond        TRUE         0.19      0.73    16
##  3 First-year student/Freshman FALSE        0.25      0.51   239
##  4 First-year student/Freshman TRUE         0.24      0.45    63
##  5 Fourth-year student/Senior  FALSE        0.18      0.41    90
##  6 Fourth-year student/Senior  TRUE         0.07      0.42    79
##  7 Second-year/Sophomore       FALSE        0.23      0.5    138
##  8 Second-year/Sophomore       TRUE         0.08      0.36    68
##  9 Third-year student/Junior   FALSE        0.14      0.48   107
## 10 Third-year student/Junior   TRUE         0.09      0.45    82
```

```
##                                                              Estimate
## (Intercept)                                                0.08709606
## School.yearFirst-year student/Freshman                     0.16158086
## School.yearFourth-year student/Senior                      0.09706932
## School.yearSecond-year/Sophomore                           0.14425314
## School.yearThird-year student/Junior                       0.05696109
## Is.Psych.MajorTRUE                                         0.10663360
## School.yearFirst-year student/Freshman:Is.Psych.MajorTRUE -0.11893342
## School.yearFourth-year student/Senior:Is.Psych.MajorTRUE  -0.22135407
## School.yearSecond-year/Sophomore:Is.Psych.MajorTRUE       -0.26087888
## School.yearThird-year student/Junior:Is.Psych.MajorTRUE   -0.16115839
##                                                           Std. Error    t value
## (Intercept)                                                0.1113532  0.7821606
## School.yearFirst-year student/Freshman                     0.1154703  1.3993286
## School.yearFourth-year student/Senior                      0.1219813  0.7957722
## School.yearSecond-year/Sophomore                           0.1183928  1.2184281
## School.yearThird-year student/Junior                       0.1203554  0.4732740
## Is.Psych.MajorTRUE                                         0.1623237  0.6569193
## School.yearFirst-year student/Freshman:Is.Psych.MajorTRUE  0.1755721 -0.6774049
## School.yearFourth-year student/Senior:Is.Psych.MajorTRUE   0.1779160 -1.2441491
## School.yearSecond-year/Sophomore:Is.Psych.MajorTRUE        0.1767726 -1.4757879
## School.yearThird-year student/Junior:Is.Psych.MajorTRUE    0.1765127 -0.9130128
##                                                            Pr(>|t|)
## (Intercept)                                               0.4343282
## School.yearFirst-year student/Freshman                    0.1620629
## School.yearFourth-year student/Senior                     0.4263766
## School.yearSecond-year/Sophomore                          0.2233842
## School.yearThird-year student/Junior                      0.6361338
## Is.Psych.MajorTRUE                                        0.5114026
## School.yearFirst-year student/Freshman:Is.Psych.MajorTRUE 0.4983251
## School.yearFourth-year student/Senior:Is.Psych.MajorTRUE  0.2137722
## School.yearSecond-year/Sophomore:Is.Psych.MajorTRUE       0.1403545
## School.yearThird-year student/Junior:Is.Psych.MajorTRUE   0.3614831
```

```
## Number of myths with significant year effect: 23
```

```
## Number of myths with significant major effect: 17
```

```
## Number of myths with significant interaction: 5
```

```
## # A tibble: 5 × 2
##    Myth p_School.year
##   <int>         <dbl>
## 1     7   0.000000507
## 2    20   0.000132   
## 3    38   0.000422   
## 4    71   0.000767   
## 5    53   0.000874
```

```
## # A tibble: 5 × 2
##    Myth p_Is.Psych.Major
##   <int>            <dbl>
## 1    55         5.76e-14
## 2    20         1.95e- 7
## 3    28         1.10e- 6
## 4    41         2.43e- 5
## 5    11         2.21e- 3
```

```
## # A tibble: 5 × 2
##    Myth p_School.year.Is.Psych.Major
##   <int>                        <dbl>
## 1    24                      0.00286
## 2    21                      0.0101 
## 3    26                      0.0305 
## 4    60                      0.0316 
## 5    69                      0.0338
```

```
## # A tibble: 5 × 3
##   Psych_Exposure     n Percent
##   <chr>          <int>   <dbl>
## 1 High Exposure    108    11.9
## 2 Neuro Major        9     1  
## 3 No Exposure       86     9.5
## 4 Psych Major      265    29.2
## 5 Some Exposure    438    48.3
```

```
## Number of learning myths: 3
```

```
## Number of sticky myths: 66
```

```
## Largest change in learning myths: -0.7313972
```

```
## Smallest change in sticky myths: 0.0207483
```
July 16 additions
## Table addition

```
## Warning in kable_styling(., full_width = FALSE): Please specify format in
## kable. kableExtra can customize either HTML or LaTeX outputs. See
## https://haozhu233.github.io/kableExtra/ for details.
```



Table: Table X
Myth-Level Summary: Mean Accuracy (SD), Percent IDK, and Percent Reporting Class as Source

 Myth   M Accuracy   SD Accuracy   % IDK   % In Class
-----  -----------  ------------  ------  -----------
    1         0.05          0.23    13.4         50.3
    2         0.05          0.23    19.8         40.9
    3         0.08          0.27    17.8         48.7
    4         0.17          0.38    22.1         56.9
    5         0.19          0.39    66.3         15.2
    6         0.33          0.47    40.8         19.0
    7         0.77          0.42     9.6         48.0
    8         0.60          0.49    16.1         59.4
    9         0.75          0.43    14.9         35.4
   10         0.34          0.47    39.5         26.0
   11         0.60          0.49    14.2         51.0
   12         0.22          0.42    22.9         25.7
   13         0.10          0.30    12.2         41.2
   14         0.36          0.48    19.2         51.1
   15         0.09          0.28     5.0         70.9
   16         0.58          0.49    14.6         39.0
   17         0.31          0.46    16.8         50.6
   18         0.07          0.26    11.8         45.8
   19         0.65          0.48    20.9         15.1
   20         0.52          0.50    21.6         58.0
   21         0.44          0.50    19.2         31.5
   22         0.15          0.35    34.4         23.1
   23         0.50          0.50    33.8         30.6
   24         0.16          0.37    55.6         18.0
   25         0.10          0.31    24.7         46.7
   26         0.36          0.48    33.2         38.5
   27         0.39          0.49    19.1         44.6
   28         0.60          0.49    12.8         57.0
   29         0.42          0.49    27.0         43.9
   30         0.29          0.46    17.6         62.7
   31         0.25          0.43    22.2         22.6
   32         0.28          0.45    34.6         36.8
   33         0.25          0.43    14.3         52.2
   34         0.86          0.35     8.7         77.7
   35         0.32          0.47    32.6         32.4
   36         0.19          0.40    47.3         27.5
   37         0.39          0.49    37.3         13.3
   38         0.19          0.39    23.3         42.4
   39         0.57          0.50    22.3         28.7
   40         0.34          0.47    38.0         21.3
   41         0.12          0.32    25.6         46.1
   42         0.37          0.48    34.9         16.3
   43         0.33          0.47    41.1         34.1
   44         0.10          0.30    22.1         43.1
   45         0.05          0.21     9.9         37.3
   46         0.50          0.50    14.7         30.4
   47         0.33          0.47    21.4         31.1
   48         0.21          0.41    11.4         33.4
   49         0.58          0.49    34.0         12.6
   50         0.16          0.36    30.7         25.7
   51         0.25          0.44    37.7         13.4
   52         0.15          0.35    43.3         21.6
   53         0.45          0.50    36.1         18.6
   54         0.04          0.20    20.9         62.5
   55         0.10          0.30    22.1         54.4
   56         0.12          0.32    15.8         32.5
   57         0.26          0.44    36.4         54.3
   58         0.11          0.31    15.1         51.9
   59         0.51          0.50    34.2         42.4
   60         0.10          0.30    23.6         45.6
   61         0.46          0.50    10.4         73.8
   62         0.76          0.43    17.3         35.8
   64         0.22          0.41    51.0         17.7
   66         0.14          0.34    16.7         46.8
   67         0.34          0.48    57.3         16.0
   68         0.24          0.43    44.3          8.1
   69         0.23          0.42    17.6         59.6
   71         0.04          0.20    16.4         42.0
   72         0.32          0.47    22.0         43.5
# Trying new mean

```
## Warning in kable_styling(., full_width = FALSE): Please specify format in
## kable. kableExtra can customize either HTML or LaTeX outputs. See
## https://haozhu233.github.io/kableExtra/ for details.
```



Table: Table X
Myth-Level Summary: Mean Response Score (SD), Percent IDK, and Percent Reporting Class as Source

 Myth   M Score   SD Score   % IDK   % In Class
-----  --------  ---------  ------  -----------
    1      1.59       1.28    13.4         50.3
    2      1.34       1.21    19.8         40.9
    3      1.18       1.29    17.8         48.7
    4      0.83       1.66    22.1         56.9
    5     -0.16       1.12    66.3         15.2
    6     -0.19       1.31    40.8         19.0
    7     -1.59       1.58     9.6         48.0
    8     -0.93       1.74    16.1         59.4
    9     -1.52       1.47    14.9         35.4
   10     -0.27       1.36    39.5         26.0
   11     -0.87       1.75    14.2         51.0
   12      0.55       1.52    22.9         25.7
   13      1.46       1.42    12.2         41.2
   14      0.04       1.63    19.2         51.1
   15      1.87       1.46     5.0         70.9
   16     -0.77       1.74    14.6         39.0
   17      0.29       1.59    16.8         50.6
   18      1.59       1.26    11.8         45.8
   19     -1.28       1.61    20.9         15.1
   20     -0.68       1.85    21.6         58.0
   21     -0.22       1.66    19.2         31.5
   22      0.56       1.31    34.4         23.1
   23     -0.59       1.40    33.8         30.6
   24      0.25       1.09    55.6         18.0
   25      0.89       1.25    24.7         46.7
   26     -0.18       1.56    33.2         38.5
   27     -0.08       1.66    19.1         44.6
   28     -0.90       1.95    12.8         57.0
   29     -0.46       1.81    27.0         43.9
   30      0.35       1.79    17.6         62.7
   31      0.41       1.43    22.2         22.6
   32      0.18       1.39    34.6         36.8
   33      0.73       1.81    14.3         52.2
   34     -2.02       1.31     8.7         77.7
   35      0.06       1.47    32.6         32.4
   36      0.17       1.27    47.3         27.5
   37     -0.49       1.54    37.3         13.3
   38      0.77       1.49    23.3         42.4
   39     -0.72       1.67    22.3         28.7
   40     -0.26       1.46    38.0         21.3
   41      1.03       1.51    25.6         46.1
   42     -0.30       1.45    34.9         16.3
   43     -0.27       1.53    41.1         34.1
   44      0.97       1.25    22.1         43.1
   45      1.80       1.25     9.9         37.3
   46     -0.33       1.64    14.7         30.4
   47      0.20       1.53    21.4         31.1
   48      0.87       1.57    11.4         33.4
   49     -1.00       1.36    34.0         12.6
   50      0.57       1.24    30.7         25.7
   51      0.15       1.46    37.7         13.4
   52      0.37       1.15    43.3         21.6
   53     -0.63       1.51    36.1         18.6
   54      1.29       1.20    20.9         62.5
   55      1.08       1.34    22.1         54.4
   56      1.18       1.35    15.8         32.5
   57      0.19       1.58    36.4         54.3
   58      1.38       1.59    15.1         51.9
   59     -0.65       1.30    34.2         42.4
   60      1.14       1.46    23.6         45.6
   61     -0.22       2.06    10.4         73.8
   62     -1.83       1.46    17.3         35.8
   64      0.03       1.17    51.0         17.7
   66      1.17       1.52    16.7         46.8
   67     -0.42       1.07    57.3         16.0
   68      0.13       1.30    44.3          8.1
   69      0.72       1.77    17.6         59.6
   71      1.52       1.26    16.4         42.0
   72      0.23       1.62    22.0         43.5
