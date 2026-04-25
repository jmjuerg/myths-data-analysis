---
title: "July Additions (current)"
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
UPDATES: Average Certainty is now abs, made a new major variable, redefined exposure to just coursework 0, 1-2, 3+

### Load Packages and Data


### Helper Functions


### Reverse-Code True Myths and Define Non-Filler Columns

### Filler Myths

### Removing fillers

### Define non-fillers

## Define Psychology Exposure Groups

```
## 
## ### How Psychology Exposure Was Coded
## 
## Participants were assigned to one of three mutually exclusive groups:
## 
## - **High Exposure**: 3+ psychology courses
## - **Some Exposure**: 1–2 psychology courses
## - **No Exposure**: 0 psychology courses
```



Table: High Exposure Majors: Counts and Percentages

|PsychMajor_Group    |   n| Percent|
|:-------------------|---:|-------:|
|Neuro Major         |   9|    2.36|
|Other High Exposure | 108|   28.27|
|Psych Major         | 265|   69.37|
### Long Certainty

### Participant-Level Summaries

### Summarize for item-level means


# Adding new analyses July 10

Table: Table X
Overall Proportions of Where Participants Learned Psychological Myths

|Source                                      |     n| Percent|
|:-------------------------------------------|-----:|-------:|
|Elsewhere                                   | 20738|   33.05|
|I have never heard or read about this topic | 16522|   26.33|
|In a class in high school or college        | 25488|   40.62|

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/chunky friend-1.png)<!-- -->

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

# ANOVA by Demographics
## GENDER Endorsement

```
## For one-way between subjects designs, partial eta squared is equivalent
##   to eta squared. Returning eta squared.
```

```
## Warning in leveneTest.default(y = y, group = group, ...): group coerced to
## factor.
```

## ANOVA: Endorsement by Gender

### ANOVA Table



|term          |  df|   sumsq| meansq| statistic| p.value|
|:-------------|---:|-------:|------:|---------:|-------:|
|Gender_Recode |   3|  10.221|  3.407|     9.432|       0|
|Residuals     | 899| 324.755|  0.361|        NA|      NA|


### Effect Size (Eta Squared)



|Parameter     |  Eta2|   CI| CI_low| CI_high|
|:-------------|-----:|----:|------:|-------:|
|Gender_Recode | 0.031| 0.95|  0.013|       1|


### Levene’s Test



|      |  Df| F value| Pr(>F)|
|:-----|---:|-------:|------:|
|group |   3|   4.562|  0.004|
|      | 899|      NA|     NA|


### Post-hoc Comparisons (Tukey HSD)



|contrast                  | estimate|    SE|  df| t.ratio| p.value|
|:-------------------------|--------:|-----:|---:|-------:|-------:|
|Female - Male             |    0.149| 0.049| 899|   3.056|   0.012|
|Female - (Non-binary)     |    0.470| 0.114| 899|   4.121|   0.000|
|Female - (Other/NA)       |    0.421| 0.183| 899|   2.306|   0.097|
|Male - (Non-binary)       |    0.321| 0.120| 899|   2.681|   0.037|
|Male - (Other/NA)         |    0.272| 0.186| 899|   1.461|   0.461|
|(Non-binary) - (Other/NA) |   -0.048| 0.213| 899|  -0.228|   0.996|


*QQ plot code suppressed in output.*


### Descriptive Statistics



Table: Table X. Misconception Endorsement by Gender

|Gender_Recode |  Mean|   SD|   N|
|:-------------|-----:|----:|---:|
|Female        | -0.16| 0.61| 667|
|Male          | -0.31| 0.62| 199|
|Non-binary    | -0.63| 0.33|  29|
|Other/NA      | -0.58| 0.37|  11|
## GENDER Certainty and IDK

```
## For one-way between subjects designs, partial eta squared is equivalent
##   to eta squared. Returning eta squared.
```

```
## Warning in leveneTest.default(y = y, group = group, ...): group coerced to
## factor.
```

Certainty by Gender

## ANOVA Table



|term      |  df|  sumsq| meansq| statistic| p.value|
|:---------|---:|------:|------:|---------:|-------:|
|Gender    |   4|  0.744|  0.186|      1.82|   0.123|
|Residuals | 897| 91.611|  0.102|        NA|      NA|


### Effect Size (Eta Squared)



|Parameter |  Eta2|   CI| CI_low| CI_high|
|:---------|-----:|----:|------:|-------:|
|Gender    | 0.008| 0.95|      0|       1|


### Levene’s Test



|      |  Df| F value| Pr(>F)|
|:-----|---:|-------:|------:|
|group |   4|    1.56|  0.183|
|      | 897|      NA|     NA|


### Post-hoc Comparisons (Tukey HSD)



|contrast                         | estimate|    SE|  df| t.ratio| p.value|
|:--------------------------------|--------:|-----:|---:|-------:|-------:|
|Female - Male                    |   -0.036| 0.026| 897|  -1.395|   0.631|
|Female - (Non-binary)            |   -0.064| 0.061| 897|  -1.052|   0.831|
|Female - Other                   |   -0.281| 0.185| 897|  -1.518|   0.551|
|Female - Prefer not to say       |   -0.197| 0.121| 897|  -1.619|   0.486|
|Male - (Non-binary)              |   -0.028| 0.064| 897|  -0.433|   0.993|
|Male - Other                     |   -0.244| 0.186| 897|  -1.315|   0.682|
|Male - Prefer not to say         |   -0.160| 0.123| 897|  -1.305|   0.688|
|(Non-binary) - Other             |   -0.217| 0.194| 897|  -1.119|   0.796|
|(Non-binary) - Prefer not to say |   -0.133| 0.135| 897|  -0.987|   0.861|
|Other - Prefer not to say        |    0.084| 0.221| 897|   0.381|   0.996|


### Descriptive Statistics



Table: Table X. Certainty (Avg_Certainty) by Gender

|Gender            | Mean|   SD|   N|
|:-----------------|----:|----:|---:|
|Female            | 1.81| 0.31| 667|
|Male              | 1.85| 0.34| 199|
|Non-binary        | 1.88| 0.23|  29|
|Other             | 2.09| 0.45|   3|
|Prefer not to say | 2.01| 0.39|   7|
|NA                | 1.35|   NA|   1|

```
## For one-way between subjects designs, partial eta squared is equivalent
##   to eta squared. Returning eta squared.
```

```
## Warning in leveneTest.default(y = y, group = group, ...): group coerced to
## factor.
```



# IDK by Gender

## ANOVA Table



|term      |  df|      sumsq|  meansq| statistic| p.value|
|:---------|---:|----------:|-------:|---------:|-------:|
|Gender    |   4|   2147.872| 536.968|     2.693|    0.03|
|Residuals | 899| 179242.109| 199.379|        NA|      NA|


### Effect Size (Eta Squared)



|Parameter |  Eta2|   CI| CI_low| CI_high|
|:---------|-----:|----:|------:|-------:|
|Gender    | 0.012| 0.95|  0.001|       1|


### Levene’s Test



|      |  Df| F value| Pr(>F)|
|:-----|---:|-------:|------:|
|group |   4|    4.07|  0.003|
|      | 899|      NA|     NA|


### Post-hoc Comparisons (Tukey HSD)



|contrast                         | estimate|    SE|  df| t.ratio| p.value|
|:--------------------------------|--------:|-----:|---:|-------:|-------:|
|Female - Male                    |   -3.367| 1.143| 899|  -2.946|   0.027|
|Female - (Non-binary)            |    3.027| 2.678| 899|   1.130|   0.791|
|Female - Other                   |   -2.630| 8.171| 899|  -0.322|   0.998|
|Female - Prefer not to say       |   -0.353| 5.365| 899|  -0.066|   1.000|
|Male - (Non-binary)              |    6.394| 2.808| 899|   2.277|   0.153|
|Male - Other                     |    0.737| 8.214| 899|   0.090|   1.000|
|Male - Prefer not to say         |    3.014| 5.430| 899|   0.555|   0.981|
|(Non-binary) - Other             |   -5.657| 8.564| 899|  -0.661|   0.965|
|(Non-binary) - Prefer not to say |   -3.380| 5.946| 899|  -0.568|   0.980|
|Other - Prefer not to say        |    2.277| 9.744| 899|   0.234|   0.999|


### Descriptive Statistics



Table: Table X. IDK Rate (IDK_Percentage) by Gender

|Gender            |  Mean|    SD|   N|
|:-----------------|-----:|-----:|---:|
|Female            | 24.91| 13.14| 667|
|Male              | 28.27| 17.41| 199|
|Non-binary        | 21.88| 10.53|  29|
|Other             | 27.54| 18.10|   3|
|Prefer not to say | 25.26| 11.22|   7|
|NA                | 26.09|    NA|   1|


*QQ plot code suppressed in output.*
##  RACE Endorsement

```
## For one-way between subjects designs, partial eta squared is equivalent
##   to eta squared. Returning eta squared.
```

```
## Warning in leveneTest.default(y = y, group = group, ...): group coerced to
## factor.
```

## ANOVA: Endorsement by Race

### ANOVA Table



|term      |  df|   sumsq| meansq| statistic| p.value|
|:---------|---:|-------:|------:|---------:|-------:|
|Race      |   7|   4.254|  0.608|     1.643|    0.12|
|Residuals | 894| 330.721|  0.370|        NA|      NA|


### Effect Size (Eta Squared)



|Parameter |  Eta2|   CI| CI_low| CI_high|
|:---------|-----:|----:|------:|-------:|
|Race      | 0.013| 0.95|      0|       1|


### Levene’s Test



|      |  Df| F value| Pr(>F)|
|:-----|---:|-------:|------:|
|group |   7|   1.359|  0.219|
|      | 894|      NA|     NA|


### Post-hoc Comparisons (Tukey HSD)



|contrast                                                                 | estimate|    SE|  df| t.ratio| p.value|
|:------------------------------------------------------------------------|--------:|-----:|---:|-------:|-------:|
|(American Indian/Alaska Native) - (Asian/Asian American)                 |   -0.395| 0.356| 894|  -1.109|   0.955|
|(American Indian/Alaska Native) - (Black/African American)               |   -0.556| 0.362| 894|  -1.537|   0.787|
|(American Indian/Alaska Native) - (Multi-racial)                         |   -0.396| 0.359| 894|  -1.102|   0.956|
|(American Indian/Alaska Native) - (Native Hawaiian/Pacific Islander)     |   -0.367| 0.497| 894|  -0.740|   0.996|
|(American Indian/Alaska Native) - Prefer not to say                      |   -0.526| 0.400| 894|  -1.315|   0.893|
|(American Indian/Alaska Native) - Some other race                        |   -0.617| 0.363| 894|  -1.700|   0.688|
|(American Indian/Alaska Native) - (White/Caucasian/European American)    |   -0.376| 0.352| 894|  -1.068|   0.963|
|(Asian/Asian American) - (Black/African American)                        |   -0.161| 0.105| 894|  -1.534|   0.789|
|(Asian/Asian American) - (Multi-racial)                                  |   -0.001| 0.097| 894|  -0.013|   1.000|
|(Asian/Asian American) - (Native Hawaiian/Pacific Islander)              |    0.027| 0.356| 894|   0.077|   1.000|
|(Asian/Asian American) - Prefer not to say                               |   -0.131| 0.201| 894|  -0.652|   0.998|
|(Asian/Asian American) - Some other race                                 |   -0.222| 0.110| 894|  -2.014|   0.473|
|(Asian/Asian American) - (White/Caucasian/European American)             |    0.019| 0.065| 894|   0.294|   1.000|
|(Black/African American) - (Multi-racial)                                |    0.160| 0.115| 894|   1.385|   0.864|
|(Black/African American) - (Native Hawaiian/Pacific Islander)            |    0.188| 0.362| 894|   0.521|   1.000|
|(Black/African American) - Prefer not to say                             |    0.029| 0.211| 894|   0.140|   1.000|
|(Black/African American) - Some other race                               |   -0.062| 0.126| 894|  -0.487|   1.000|
|(Black/African American) - (White/Caucasian/European American)           |    0.180| 0.089| 894|   2.013|   0.474|
|(Multi-racial) - (Native Hawaiian/Pacific Islander)                      |    0.029| 0.359| 894|   0.080|   1.000|
|(Multi-racial) - Prefer not to say                                       |   -0.130| 0.207| 894|  -0.629|   0.998|
|(Multi-racial) - Some other race                                         |   -0.221| 0.120| 894|  -1.838|   0.594|
|(Multi-racial) - (White/Caucasian/European American)                     |    0.020| 0.080| 894|   0.253|   1.000|
|(Native Hawaiian/Pacific Islander) - Prefer not to say                   |   -0.159| 0.400| 894|  -0.397|   1.000|
|(Native Hawaiian/Pacific Islander) - Some other race                     |   -0.250| 0.363| 894|  -0.688|   0.997|
|(Native Hawaiian/Pacific Islander) - (White/Caucasian/European American) |   -0.008| 0.352| 894|  -0.024|   1.000|
|Prefer not to say - Some other race                                      |   -0.091| 0.214| 894|  -0.426|   1.000|
|Prefer not to say - (White/Caucasian/European American)                  |    0.150| 0.194| 894|   0.776|   0.994|
|Some other race - (White/Caucasian/European American)                    |    0.241| 0.096| 894|   2.518|   0.189|


*QQ plot code suppressed in output.*


### Descriptive Statistics



Table: Table X. Misconception Endorsement by Race

|Race                              |  Mean|   SD|   N|
|:---------------------------------|-----:|----:|---:|
|American Indian/Alaska Native     | -0.61| 0.11|   3|
|Asian/Asian American              | -0.22| 0.55| 103|
|Black/African American            | -0.06| 0.58|  50|
|Multi-racial                      | -0.22| 0.66|  63|
|Native Hawaiian/Pacific Islander  | -0.24| 0.40|   3|
|Prefer not to say                 | -0.09| 0.56|  10|
|Some other race                   |  0.01| 0.69|  43|
|White/Caucasian/European American | -0.24| 0.61| 630|
|NA                                | -0.25|   NA|   1|
## RACE Certainty and IDK

```
## For one-way between subjects designs, partial eta squared is equivalent
##   to eta squared. Returning eta squared.
```

```
## Warning in leveneTest.default(y = y, group = group, ...): group coerced to
## factor.
```

Certainty by Race

### ANOVA Table



|term      |  df|  sumsq| meansq| statistic| p.value|
|:---------|---:|------:|------:|---------:|-------:|
|Race      |   7|  1.677|  0.240|     2.362|   0.021|
|Residuals | 894| 90.678|  0.101|        NA|      NA|


### Effect Size (Eta Squared)



|Parameter |  Eta2|   CI| CI_low| CI_high|
|:---------|-----:|----:|------:|-------:|
|Race      | 0.018| 0.95|  0.001|       1|


### Levene’s Test



|      |  Df| F value| Pr(>F)|
|:-----|---:|-------:|------:|
|group |   7|   1.488|  0.168|
|      | 894|      NA|     NA|


### Post-hoc Comparisons (Tukey HSD)



|contrast                                                                 | estimate|    SE|  df| t.ratio| p.value|
|:------------------------------------------------------------------------|--------:|-----:|---:|-------:|-------:|
|(American Indian/Alaska Native) - (Asian/Asian American)                 |    0.387| 0.187| 894|   2.075|   0.432|
|(American Indian/Alaska Native) - (Black/African American)               |    0.341| 0.189| 894|   1.799|   0.621|
|(American Indian/Alaska Native) - (Multi-racial)                         |    0.261| 0.188| 894|   1.388|   0.863|
|(American Indian/Alaska Native) - (Native Hawaiian/Pacific Islander)     |    0.362| 0.260| 894|   1.392|   0.861|
|(American Indian/Alaska Native) - Prefer not to say                      |    0.226| 0.210| 894|   1.078|   0.961|
|(American Indian/Alaska Native) - Some other race                        |    0.268| 0.190| 894|   1.412|   0.852|
|(American Indian/Alaska Native) - (White/Caucasian/European American)    |    0.272| 0.184| 894|   1.475|   0.821|
|(Asian/Asian American) - (Black/African American)                        |   -0.047| 0.055| 894|  -0.847|   0.990|
|(Asian/Asian American) - (Multi-racial)                                  |   -0.126| 0.051| 894|  -2.471|   0.209|
|(Asian/Asian American) - (Native Hawaiian/Pacific Islander)              |   -0.025| 0.187| 894|  -0.135|   1.000|
|(Asian/Asian American) - Prefer not to say                               |   -0.161| 0.105| 894|  -1.528|   0.792|
|(Asian/Asian American) - Some other race                                 |   -0.119| 0.058| 894|  -2.052|   0.447|
|(Asian/Asian American) - (White/Caucasian/European American)             |   -0.115| 0.034| 894|  -3.403|   0.016|
|(Black/African American) - (Multi-racial)                                |   -0.079| 0.060| 894|  -1.316|   0.893|
|(Black/African American) - (Native Hawaiian/Pacific Islander)            |    0.021| 0.189| 894|   0.113|   1.000|
|(Black/African American) - Prefer not to say                             |   -0.115| 0.110| 894|  -1.039|   0.968|
|(Black/African American) - Some other race                               |   -0.072| 0.066| 894|  -1.089|   0.959|
|(Black/African American) - (White/Caucasian/European American)           |   -0.069| 0.047| 894|  -1.468|   0.824|
|(Multi-racial) - (Native Hawaiian/Pacific Islander)                      |    0.101| 0.188| 894|   0.536|   0.999|
|(Multi-racial) - Prefer not to say                                       |   -0.035| 0.108| 894|  -0.326|   1.000|
|(Multi-racial) - Some other race                                         |    0.007| 0.063| 894|   0.115|   1.000|
|(Multi-racial) - (White/Caucasian/European American)                     |    0.011| 0.042| 894|   0.253|   1.000|
|(Native Hawaiian/Pacific Islander) - Prefer not to say                   |   -0.136| 0.210| 894|  -0.649|   0.998|
|(Native Hawaiian/Pacific Islander) - Some other race                     |   -0.094| 0.190| 894|  -0.492|   1.000|
|(Native Hawaiian/Pacific Islander) - (White/Caucasian/European American) |   -0.090| 0.184| 894|  -0.489|   1.000|
|Prefer not to say - Some other race                                      |    0.043| 0.112| 894|   0.380|   1.000|
|Prefer not to say - (White/Caucasian/European American)                  |    0.046| 0.102| 894|   0.453|   1.000|
|Some other race - (White/Caucasian/European American)                    |    0.003| 0.050| 894|   0.068|   1.000|


### Descriptive Statistics



Table: Table X. Certainty (Avg_Certainty) by Race

|Race                              | Mean|   SD|   N|
|:---------------------------------|----:|----:|---:|
|American Indian/Alaska Native     | 2.11| 0.34|   3|
|Asian/Asian American              | 1.73| 0.30| 103|
|Black/African American            | 1.77| 0.37|  50|
|Multi-racial                      | 1.85| 0.33|  63|
|Native Hawaiian/Pacific Islander  | 1.75| 0.30|   3|
|Prefer not to say                 | 1.89| 0.22|  10|
|Some other race                   | 1.84| 0.26|  43|
|White/Caucasian/European American | 1.84| 0.32| 630|
|NA                                | 1.35|   NA|   1|

```
## For one-way between subjects designs, partial eta squared is equivalent
##   to eta squared. Returning eta squared.
```

```
## Warning in leveneTest.default(y = y, group = group, ...): group coerced to
## factor.
```



IDK by Race

### ANOVA Table



|term      |  df|      sumsq|  meansq| statistic| p.value|
|:---------|---:|----------:|-------:|---------:|-------:|
|Race      |   7|   3118.068| 445.438|     2.239|   0.029|
|Residuals | 896| 178271.913| 198.964|        NA|      NA|


### Effect Size (Eta Squared)



|Parameter |  Eta2|   CI| CI_low| CI_high|
|:---------|-----:|----:|------:|-------:|
|Race      | 0.017| 0.95|  0.001|       1|


### Levene’s Test



|      |  Df| F value| Pr(>F)|
|:-----|---:|-------:|------:|
|group |   7|   0.816|  0.574|
|      | 896|      NA|     NA|


### Post-hoc Comparisons (Tukey HSD)



|contrast                                                                 | estimate|     SE|  df| t.ratio| p.value|
|:------------------------------------------------------------------------|--------:|------:|---:|-------:|-------:|
|(American Indian/Alaska Native) - (Asian/Asian American)                 |  -12.463|  8.262| 896|  -1.509|   0.803|
|(American Indian/Alaska Native) - (Black/African American)               |  -11.594|  8.385| 896|  -1.383|   0.865|
|(American Indian/Alaska Native) - (Multi-racial)                         |  -11.350|  8.335| 896|  -1.362|   0.874|
|(American Indian/Alaska Native) - (Native Hawaiian/Pacific Islander)     |   -9.501| 11.517| 896|  -0.825|   0.992|
|(American Indian/Alaska Native) - Prefer not to say                      |   -5.443|  9.285| 896|  -0.586|   0.999|
|(American Indian/Alaska Native) - Some other race                        |  -10.643|  8.423| 896|  -1.264|   0.912|
|(American Indian/Alaska Native) - (White/Caucasian/European American)    |   -7.935|  8.163| 896|  -0.972|   0.978|
|(Asian/Asian American) - (Black/African American)                        |    0.870|  2.431| 896|   0.358|   1.000|
|(Asian/Asian American) - (Multi-racial)                                  |    1.113|  2.256| 896|   0.493|   1.000|
|(Asian/Asian American) - (Native Hawaiian/Pacific Islander)              |    2.962|  8.262| 896|   0.359|   1.000|
|(Asian/Asian American) - Prefer not to say                               |    7.020|  4.672| 896|   1.503|   0.806|
|(Asian/Asian American) - Some other race                                 |    1.820|  2.561| 896|   0.711|   0.997|
|(Asian/Asian American) - (White/Caucasian/European American)             |    4.528|  1.499| 896|   3.020|   0.053|
|(Black/African American) - (Multi-racial)                                |    0.243|  2.672| 896|   0.091|   1.000|
|(Black/African American) - (Native Hawaiian/Pacific Islander)            |    2.093|  8.385| 896|   0.250|   1.000|
|(Black/African American) - Prefer not to say                             |    6.151|  4.886| 896|   1.259|   0.914|
|(Black/African American) - Some other race                               |    0.950|  2.934| 896|   0.324|   1.000|
|(Black/African American) - (White/Caucasian/European American)           |    3.658|  2.073| 896|   1.765|   0.644|
|(Multi-racial) - (Native Hawaiian/Pacific Islander)                      |    1.849|  8.335| 896|   0.222|   1.000|
|(Multi-racial) - Prefer not to say                                       |    5.907|  4.802| 896|   1.230|   0.923|
|(Multi-racial) - Some other race                                         |    0.707|  2.790| 896|   0.253|   1.000|
|(Multi-racial) - (White/Caucasian/European American)                     |    3.415|  1.864| 896|   1.832|   0.598|
|(Native Hawaiian/Pacific Islander) - Prefer not to say                   |    4.058|  9.285| 896|   0.437|   1.000|
|(Native Hawaiian/Pacific Islander) - Some other race                     |   -1.142|  8.423| 896|  -0.136|   1.000|
|(Native Hawaiian/Pacific Islander) - (White/Caucasian/European American) |    1.565|  8.163| 896|   0.192|   1.000|
|Prefer not to say - Some other race                                      |   -5.200|  4.952| 896|  -1.050|   0.966|
|Prefer not to say - (White/Caucasian/European American)                  |   -2.493|  4.496| 896|  -0.554|   0.999|
|Some other race - (White/Caucasian/European American)                    |    2.708|  2.223| 896|   1.218|   0.927|


### Descriptive Statistics



Table: Table X. IDK Rate (IDK_Percentage) by Race

|Race                              |  Mean|    SD|   N|
|:---------------------------------|-----:|-----:|---:|
|American Indian/Alaska Native     | 16.59| 14.61|   3|
|Asian/Asian American              | 29.05| 16.39| 103|
|Black/African American            | 28.18| 15.31|  50|
|Multi-racial                      | 27.94| 14.13|  63|
|Native Hawaiian/Pacific Islander  | 26.09| 12.63|   3|
|Prefer not to say                 | 22.03| 10.78|  10|
|Some other race                   | 27.23| 15.78|  43|
|White/Caucasian/European American | 24.52| 13.52| 630|
|NA                                | 26.09|    NA|   1|


*QQ plot code suppressed in output.*


## SCHOOL YEAR Endorsement 

```
## For one-way between subjects designs, partial eta squared is equivalent
##   to eta squared. Returning eta squared.
```

```
## Warning in leveneTest.default(y = y, group = group, ...): group coerced to
## factor.
```

## ANOVA: Endorsement by Year in School

### ANOVA Table



|term        |  df|   sumsq| meansq| statistic| p.value|
|:-----------|---:|-------:|------:|---------:|-------:|
|School.year |   4|   6.373|  1.593|     4.343|   0.002|
|Residuals   | 895| 328.382|  0.367|        NA|      NA|


### Effect Size (Eta Squared)



|Parameter   |  Eta2|   CI| CI_low| CI_high|
|:-----------|-----:|----:|------:|-------:|
|School.year | 0.019| 0.95|  0.004|       1|


### Levene’s Test



|      |  Df| F value| Pr(>F)|
|:-----|---:|-------:|------:|
|group |   4|   2.257|  0.061|
|      | 895|      NA|     NA|


### Post-hoc Comparisons (Tukey HSD)



|contrast                                                     | estimate|    SE|  df| t.ratio| p.value|
|:------------------------------------------------------------|--------:|-----:|---:|-------:|-------:|
|(Fifth-year or beyond) - (First-year student/Freshman)       |   -0.280| 0.110| 895|  -2.557|   0.079|
|(Fifth-year or beyond) - (Fourth-year student/Senior)        |   -0.125| 0.114| 895|  -1.097|   0.808|
|(Fifth-year or beyond) - (Second-year/Sophomore)             |   -0.157| 0.112| 895|  -1.402|   0.627|
|(Fifth-year or beyond) - (Third-year student/Junior)         |   -0.086| 0.113| 895|  -0.760|   0.942|
|(First-year student/Freshman) - (Fourth-year student/Senior) |    0.155| 0.058| 895|   2.669|   0.059|
|(First-year student/Freshman) - (Second-year/Sophomore)      |    0.123| 0.055| 895|   2.244|   0.164|
|(First-year student/Freshman) - (Third-year student/Junior)  |    0.194| 0.056| 895|   3.462|   0.005|
|(Fourth-year student/Senior) - (Second-year/Sophomore)       |   -0.032| 0.063| 895|  -0.513|   0.986|
|(Fourth-year student/Senior) - (Third-year student/Junior)   |    0.039| 0.064| 895|   0.611|   0.973|
|(Second-year/Sophomore) - (Third-year student/Junior)        |    0.071| 0.061| 895|   1.169|   0.769|


*QQ plot code suppressed in output.*


### Descriptive Statistics



Table: Table X. Misconception Endorsement by Year in School

|School.year                 |  Mean|   SD|   N|
|:---------------------------|-----:|----:|---:|
|Fifth-year or beyond        | -0.38| 0.70|  34|
|First-year student/Freshman | -0.10| 0.67| 304|
|Fourth-year student/Senior  | -0.26| 0.56| 169|
|Second-year/Sophomore       | -0.22| 0.55| 206|
|Third-year student/Junior   | -0.30| 0.58| 189|
|NA                          | -0.25| 0.33|   4|
## SCHOOL YEAR CERTAINTY AND IDK

```
## For one-way between subjects designs, partial eta squared is equivalent
##   to eta squared. Returning eta squared.
```

```
## Warning in leveneTest.default(y = y, group = group, ...): group coerced to
## factor.
```

Certainty by Year in School

### ANOVA Table



|term        |  df|  sumsq| meansq| statistic| p.value|
|:-----------|---:|------:|------:|---------:|-------:|
|School.year |   4|  1.616|  0.404|     3.993|   0.003|
|Residuals   | 895| 90.546|  0.101|        NA|      NA|


### Effect Size (Eta Squared)



|Parameter   |  Eta2|   CI| CI_low| CI_high|
|:-----------|-----:|----:|------:|-------:|
|School.year | 0.018| 0.95|  0.004|       1|


### Levene’s Test



|      |  Df| F value| Pr(>F)|
|:-----|---:|-------:|------:|
|group |   4|   1.215|  0.303|
|      | 895|      NA|     NA|


### Post-hoc Comparisons (Tukey HSD)



|contrast                                                     | estimate|    SE|  df| t.ratio| p.value|
|:------------------------------------------------------------|--------:|-----:|---:|-------:|-------:|
|(Fifth-year or beyond) - (First-year student/Freshman)       |    0.195| 0.058| 895|   3.394|   0.006|
|(Fifth-year or beyond) - (Fourth-year student/Senior)        |    0.144| 0.060| 895|   2.405|   0.115|
|(Fifth-year or beyond) - (Second-year/Sophomore)             |    0.139| 0.059| 895|   2.358|   0.128|
|(Fifth-year or beyond) - (Third-year student/Junior)         |    0.117| 0.059| 895|   1.983|   0.275|
|(First-year student/Freshman) - (Fourth-year student/Senior) |   -0.051| 0.031| 895|  -1.685|   0.444|
|(First-year student/Freshman) - (Second-year/Sophomore)      |   -0.056| 0.029| 895|  -1.958|   0.288|
|(First-year student/Freshman) - (Third-year student/Junior)  |   -0.078| 0.029| 895|  -2.638|   0.065|
|(Fourth-year student/Senior) - (Second-year/Sophomore)       |   -0.005| 0.033| 895|  -0.148|   1.000|
|(Fourth-year student/Senior) - (Third-year student/Junior)   |   -0.026| 0.034| 895|  -0.781|   0.936|
|(Second-year/Sophomore) - (Third-year student/Junior)        |   -0.021| 0.032| 895|  -0.668|   0.963|


### Descriptive Statistics



Table: Table X. Certainty (Avg_Certainty) by Year in School

|School.year                 | Mean|   SD|   N|
|:---------------------------|----:|----:|---:|
|Fifth-year or beyond        | 1.98| 0.35|  34|
|First-year student/Freshman | 1.78| 0.34| 304|
|Fourth-year student/Senior  | 1.83| 0.31| 169|
|Second-year/Sophomore       | 1.84| 0.31| 206|
|Third-year student/Junior   | 1.86| 0.30| 189|
|NA                          | 1.51| 0.25|   4|

```
## For one-way between subjects designs, partial eta squared is equivalent
##   to eta squared. Returning eta squared.
```

```
## Warning in leveneTest.default(y = y, group = group, ...): group coerced to
## factor.
```

### ANOVA Table



|term        |  df|      sumsq|  meansq| statistic| p.value|
|:-----------|---:|----------:|-------:|---------:|-------:|
|School.year |   4|   1294.472| 323.618|     1.662|   0.157|
|Residuals   | 896| 174414.739| 194.659|        NA|      NA|


### Effect Size (Eta Squared)



|Parameter   |  Eta2|   CI| CI_low| CI_high|
|:-----------|-----:|----:|------:|-------:|
|School.year | 0.007| 0.95|      0|       1|


### Levene’s Test



|      |  Df| F value| Pr(>F)|
|:-----|---:|-------:|------:|
|group |   4|   1.914|  0.106|
|      | 896|      NA|     NA|


### Post-hoc Comparisons (Tukey HSD)



|contrast                                                     | estimate|    SE|  df| t.ratio| p.value|
|:------------------------------------------------------------|--------:|-----:|---:|-------:|-------:|
|(Fifth-year or beyond) - (First-year student/Freshman)       |   -2.702| 2.523| 896|  -1.071|   0.822|
|(Fifth-year or beyond) - (Fourth-year student/Senior)        |   -0.038| 2.622| 896|  -0.015|   1.000|
|(Fifth-year or beyond) - (Second-year/Sophomore)             |   -0.202| 2.583| 896|  -0.078|   1.000|
|(Fifth-year or beyond) - (Third-year student/Junior)         |   -0.287| 2.599| 896|  -0.110|   1.000|
|(First-year student/Freshman) - (Fourth-year student/Senior) |    2.663| 1.340| 896|   1.988|   0.273|
|(First-year student/Freshman) - (Second-year/Sophomore)      |    2.500| 1.260| 896|   1.984|   0.275|
|(First-year student/Freshman) - (Third-year student/Junior)  |    2.415| 1.293| 896|   1.867|   0.336|
|(Fourth-year student/Senior) - (Second-year/Sophomore)       |   -0.164| 1.448| 896|  -0.113|   1.000|
|(Fourth-year student/Senior) - (Third-year student/Junior)   |   -0.248| 1.477| 896|  -0.168|   1.000|
|(Second-year/Sophomore) - (Third-year student/Junior)        |   -0.085| 1.405| 896|  -0.060|   1.000|


### Descriptive Statistics



Table: Table X. IDK Rate (IDK_Percentage) by Year in School

|School.year                 |  Mean|    SD|   N|
|:---------------------------|-----:|-----:|---:|
|Fifth-year or beyond        | 24.46| 11.82|  34|
|First-year student/Freshman | 27.16| 15.19| 304|
|Fourth-year student/Senior  | 24.50| 13.19| 169|
|Second-year/Sophomore       | 24.66| 13.99| 206|
|Third-year student/Junior   | 24.75| 12.79| 189|
|NA                          | 42.39| 38.91|   4|


*QQ plot code suppressed in output.*

# PSYCH EXPOSURE Endorsement

```
## For one-way between subjects designs, partial eta squared is equivalent
##   to eta squared. Returning eta squared.
```

```
## Warning in leveneTest.default(y = y, group = group, ...): group coerced to
## factor.
```

## ANOVA: Endorsement by Psychology Course Exposure

### ANOVA Table



|term           |  df|   sumsq| meansq| statistic| p.value|
|:--------------|---:|-------:|------:|---------:|-------:|
|Psych_Exposure |   2|  20.291| 10.145|    29.016|       0|
|Residuals      | 900| 314.686|  0.350|        NA|      NA|


### Effect Size (Eta Squared)



|Parameter      |  Eta2|   CI| CI_low| CI_high|
|:--------------|-----:|----:|------:|-------:|
|Psych_Exposure | 0.061| 0.95|  0.037|       1|


### Levene’s Test



|      |  Df| F value| Pr(>F)|
|:-----|---:|-------:|------:|
|group |   2|   0.277|  0.758|
|      | 900|      NA|     NA|


### Post-hoc Comparisons (Tukey HSD)



|contrast                      | estimate|    SE|  df| t.ratio| p.value|
|:-----------------------------|--------:|-----:|---:|-------:|-------:|
|High Exposure - No Exposure   |   -0.518| 0.071| 900|  -7.305|       0|
|High Exposure - Some Exposure |   -0.179| 0.041| 900|  -4.328|       0|
|No Exposure - Some Exposure   |    0.339| 0.070| 900|   4.831|       0|


## *QQ plot code suppressed in output.*


## Descriptive Statistics



Table: Table X. Misconception Endorsement by Psychology Course Exposure

|Psych_Exposure |  Mean|   SD|   N|
|:--------------|-----:|----:|---:|
|High Exposure  | -0.35| 0.58| 382|
|No Exposure    |  0.17| 0.61|  86|
|Some Exposure  | -0.17| 0.59| 438|
# PSYCH EXPOSURE Certainty and IDK

```
## For one-way between subjects designs, partial eta squared is equivalent
##   to eta squared. Returning eta squared.
```

```
## Warning in leveneTest.default(y = y, group = group, ...): group coerced to
## factor.
```

Certainty by Psychology Course Exposure

### ANOVA Table



|term           |  df|  sumsq| meansq| statistic| p.value|
|:--------------|---:|------:|------:|---------:|-------:|
|Psych_Exposure |   2|  1.676|  0.838|     8.296|       0|
|Residuals      | 900| 90.902|  0.101|        NA|      NA|


### Effect Size (Eta Squared)



|Parameter      |  Eta2|   CI| CI_low| CI_high|
|:--------------|-----:|----:|------:|-------:|
|Psych_Exposure | 0.018| 0.95|  0.006|       1|


### Levene’s Test



|      |  Df| F value| Pr(>F)|
|:-----|---:|-------:|------:|
|group |   2|   1.275|   0.28|
|      | 900|      NA|     NA|


### Post-hoc Comparisons (Tukey HSD)



|contrast                      | estimate|    SE|  df| t.ratio| p.value|
|:-----------------------------|--------:|-----:|---:|-------:|-------:|
|High Exposure - No Exposure   |    0.091| 0.038| 900|   2.377|   0.046|
|High Exposure - Some Exposure |    0.087| 0.022| 900|   3.884|   0.000|
|No Exposure - Some Exposure   |   -0.004| 0.038| 900|  -0.108|   0.994|


### Descriptive Statistics



Table: Table X. Certainty (Avg_Certainty) by Psychology Course Exposure

|Psych_Exposure | Mean|   SD|   N|
|:--------------|----:|----:|---:|
|High Exposure  | 1.88| 0.33| 382|
|No Exposure    | 1.78| 0.34|  86|
|Some Exposure  | 1.79| 0.30| 438|

```
## For one-way between subjects designs, partial eta squared is equivalent
##   to eta squared. Returning eta squared.
```

```
## Warning in leveneTest.default(y = y, group = group, ...): group coerced to
## factor.
```



IDK by Psychology Course Exposure

### ANOVA Table



|term           |  df|      sumsq|   meansq| statistic| p.value|
|:--------------|---:|----------:|--------:|---------:|-------:|
|Psych_Exposure |   2|   3420.624| 1710.312|     8.668|       0|
|Residuals      | 902| 177969.637|  197.306|        NA|      NA|


### Effect Size (Eta Squared)



|Parameter      |  Eta2|   CI| CI_low| CI_high|
|:--------------|-----:|----:|------:|-------:|
|Psych_Exposure | 0.019| 0.95|  0.006|       1|


### Levene’s Test



|      |  Df| F value| Pr(>F)|
|:-----|---:|-------:|------:|
|group |   2|   7.894|      0|
|      | 902|      NA|     NA|


### Post-hoc Comparisons (Tukey HSD)



|contrast                      | estimate|    SE|  df| t.ratio| p.value|
|:-----------------------------|--------:|-----:|---:|-------:|-------:|
|High Exposure - No Exposure   |   -5.637| 1.677| 902|  -3.362|   0.002|
|High Exposure - Some Exposure |   -3.330| 0.984| 902|  -3.385|   0.002|
|No Exposure - Some Exposure   |    2.307| 1.657| 902|   1.392|   0.345|


### Descriptive Statistics



Table: Table X. IDK Rate (IDK_Percentage) by Psychology Course Exposure

|Psych_Exposure |  Mean|    SD|   N|
|:--------------|-----:|-----:|---:|
|High Exposure  | 23.41| 11.97| 382|
|No Exposure    | 29.05| 19.19|  86|
|Some Exposure  | 26.75| 14.53| 438|


*QQ plot code suppressed in output.*

# PSYCH EXPOSURE with In/correct certainty

```
## `summarise()` has grouped output by 'id'. You can override using the `.groups`
## argument.
## Converting to factor: Psych_Exposure
```

```
## Warning: Missing values for 18 ID(s), which were removed before analysis:
## 227, 711, 783, 796, 797, 801, 802, 810, 815, 818, ... [showing first 10 only]
## Below the first few rows (in wide format) of the removed cases with missing data.
##        id Psych_Exposure Correct Incorrect
## # 227 227  Some Exposure     NaN  2.000000
## # 711 711    No Exposure     NaN  1.700000
## # 783 783  High Exposure     NaN  1.000000
## # 796 796    No Exposure     NaN       NaN
## # 797 797  Some Exposure     NaN  1.833333
## # 801 801  High Exposure     NaN  1.000000
```

```
## Contrasts set to contr.sum for the following variables: Psych_Exposure
```

```
## Anova Table (Type 3 tests)
## 
## Response: Certainty
##                            num Df den Df      MSE       F      ges    Pr(>F)
## Psych_Exposure                  2    885 0.193754 10.2171 0.017099 4.104e-05
## Correctness                     1    885 0.063408 49.7975 0.013684 3.441e-12
## Psych_Exposure:Correctness      2    885 0.063408  5.6836 0.003157  0.003527
##                               
## Psych_Exposure             ***
## Correctness                ***
## Psych_Exposure:Correctness ** 
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
```

```
## `summarise()` has grouped output by 'Psych_Exposure'. You can override using
## the `.groups` argument.
```

```
## # A tibble: 6 × 5
## # Groups:   Psych_Exposure [3]
##   Psych_Exposure Certainty_Type     Mean    SD     n
##   <chr>          <chr>             <dbl> <dbl> <int>
## 1 High Exposure  Certainty_Correct  2.01 0.827 26358
## 2 No Exposure    Certainty_Correct  1.84 0.823  5934
## 3 Some Exposure  Certainty_Correct  1.91 0.826 30222
## 4 High Exposure  Certainty_Wrong    1.81 0.810 26358
## 5 No Exposure    Certainty_Wrong    1.79 0.809  5934
## 6 Some Exposure  Certainty_Wrong    1.75 0.784 30222
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/Means SD-1.png)<!-- -->

# Group Means: Certainty and IDK by Demographics

```
## ### Descriptive Table
```



Table: Table Y. Group Means for Certainty (Avg_Certainty) and IDK (IDK_Percentage) by Demographic Variables

|Gender            |Race                              |School.year                 |Psych_Exposure | Certainty_Mean| IDK_Mean|
|:-----------------|:---------------------------------|:---------------------------|:--------------|--------------:|--------:|
|Female            |American Indian/Alaska Native     |First-year student/Freshman |Some Exposure  |           1.86|    22.22|
|Female            |American Indian/Alaska Native     |Second-year/Sophomore       |Some Exposure  |           2.50|     0.00|
|Female            |American Indian/Alaska Native     |Third-year student/Junior   |Some Exposure  |           1.98|    27.54|
|Female            |Asian/Asian American              |Fifth-year or beyond        |High Exposure  |           1.79|    17.39|
|Female            |Asian/Asian American              |First-year student/Freshman |High Exposure  |           1.88|    25.60|
|Female            |Asian/Asian American              |First-year student/Freshman |No Exposure    |           1.73|    33.87|
|Female            |Asian/Asian American              |First-year student/Freshman |Some Exposure  |           1.72|    22.83|
|Female            |Asian/Asian American              |Fourth-year student/Senior  |High Exposure  |           1.75|    34.47|
|Female            |Asian/Asian American              |Fourth-year student/Senior  |Some Exposure  |           1.62|    37.84|
|Female            |Asian/Asian American              |Second-year/Sophomore       |High Exposure  |           1.57|    26.10|
|Female            |Asian/Asian American              |Second-year/Sophomore       |No Exposure    |           1.82|    19.49|
|Female            |Asian/Asian American              |Second-year/Sophomore       |Some Exposure  |           1.72|    29.47|
|Female            |Asian/Asian American              |Third-year student/Junior   |High Exposure  |           1.72|    23.84|
|Female            |Asian/Asian American              |Third-year student/Junior   |Some Exposure  |           1.74|    16.67|
|Female            |Black/African American            |Fifth-year or beyond        |High Exposure  |           1.43|    33.33|
|Female            |Black/African American            |Fifth-year or beyond        |Some Exposure  |           1.86|    30.00|
|Female            |Black/African American            |First-year student/Freshman |No Exposure    |           1.73|    28.99|
|Female            |Black/African American            |First-year student/Freshman |Some Exposure  |           1.79|    30.14|
|Female            |Black/African American            |Fourth-year student/Senior  |High Exposure  |           1.91|    35.21|
|Female            |Black/African American            |Second-year/Sophomore       |High Exposure  |           1.62|    28.23|
|Female            |Black/African American            |Second-year/Sophomore       |No Exposure    |           1.82|     8.99|
|Female            |Black/African American            |Third-year student/Junior   |High Exposure  |           1.83|    18.99|
|Female            |Black/African American            |Third-year student/Junior   |Some Exposure  |           1.93|    26.20|
|Female            |Multi-racial                      |Fifth-year or beyond        |High Exposure  |           2.40|    22.46|
|Female            |Multi-racial                      |First-year student/Freshman |High Exposure  |           1.64|    21.38|
|Female            |Multi-racial                      |First-year student/Freshman |No Exposure    |           1.59|    33.79|
|Female            |Multi-racial                      |First-year student/Freshman |Some Exposure  |           1.83|    27.05|
|Female            |Multi-racial                      |Fourth-year student/Senior  |High Exposure  |           2.01|    24.43|
|Female            |Multi-racial                      |Fourth-year student/Senior  |Some Exposure  |           1.66|    24.43|
|Female            |Multi-racial                      |Second-year/Sophomore       |High Exposure  |           2.07|    28.70|
|Female            |Multi-racial                      |Second-year/Sophomore       |No Exposure    |           1.80|    20.29|
|Female            |Multi-racial                      |Second-year/Sophomore       |Some Exposure  |           2.02|    14.75|
|Female            |Multi-racial                      |Third-year student/Junior   |High Exposure  |           1.86|    20.46|
|Female            |Multi-racial                      |Third-year student/Junior   |No Exposure    |           1.48|    30.43|
|Female            |Multi-racial                      |Third-year student/Junior   |Some Exposure  |           1.63|    51.59|
|Female            |Native Hawaiian/Pacific Islander  |First-year student/Freshman |No Exposure    |           1.43|    31.88|
|Female            |Native Hawaiian/Pacific Islander  |Third-year student/Junior   |High Exposure  |           2.02|    34.78|
|Female            |Prefer not to say                 |First-year student/Freshman |No Exposure    |           2.00|     0.00|
|Female            |Prefer not to say                 |First-year student/Freshman |Some Exposure  |           2.04|    26.09|
|Female            |Prefer not to say                 |Fourth-year student/Senior  |High Exposure  |           1.79|    19.57|
|Female            |Prefer not to say                 |Second-year/Sophomore       |High Exposure  |           1.87|    13.04|
|Female            |Prefer not to say                 |Third-year student/Junior   |High Exposure  |           2.03|    26.09|
|Female            |Some other race                   |Fifth-year or beyond        |High Exposure  |           1.51|    23.19|
|Female            |Some other race                   |First-year student/Freshman |High Exposure  |           2.01|    13.04|
|Female            |Some other race                   |First-year student/Freshman |No Exposure    |           1.69|    28.80|
|Female            |Some other race                   |First-year student/Freshman |Some Exposure  |           1.72|    37.25|
|Female            |Some other race                   |Fourth-year student/Senior  |High Exposure  |           1.97|    25.05|
|Female            |Some other race                   |Fourth-year student/Senior  |Some Exposure  |           1.84|    27.54|
|Female            |Some other race                   |Second-year/Sophomore       |High Exposure  |           1.98|    16.52|
|Female            |Some other race                   |Second-year/Sophomore       |No Exposure    |           1.83|    15.94|
|Female            |Some other race                   |Second-year/Sophomore       |Some Exposure  |           1.82|    31.01|
|Female            |Some other race                   |Third-year student/Junior   |High Exposure  |           2.01|    23.77|
|Female            |Some other race                   |Third-year student/Junior   |Some Exposure  |           2.07|    14.49|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |High Exposure  |           2.04|    26.03|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |Some Exposure  |           1.83|    20.85|
|Female            |White/Caucasian/European American |First-year student/Freshman |High Exposure  |           1.88|    22.23|
|Female            |White/Caucasian/European American |First-year student/Freshman |No Exposure    |           1.65|    30.86|
|Female            |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |           1.72|    27.24|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |           1.87|    19.66|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |No Exposure    |           2.02|    37.32|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |           1.71|    26.87|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |High Exposure  |           1.87|    24.54|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |No Exposure    |           1.96|    18.60|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |Some Exposure  |           1.75|    22.30|
|Female            |White/Caucasian/European American |Third-year student/Junior   |High Exposure  |           1.91|    21.94|
|Female            |White/Caucasian/European American |Third-year student/Junior   |No Exposure    |           2.10|    35.13|
|Female            |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |           1.83|    26.14|
|Male              |Asian/Asian American              |First-year student/Freshman |No Exposure    |           1.97|    21.13|
|Male              |Asian/Asian American              |First-year student/Freshman |Some Exposure  |           1.61|    32.00|
|Male              |Asian/Asian American              |Second-year/Sophomore       |High Exposure  |           1.93|    11.59|
|Male              |Asian/Asian American              |Second-year/Sophomore       |No Exposure    |           1.65|    70.29|
|Male              |Asian/Asian American              |Second-year/Sophomore       |Some Exposure  |           1.65|    35.82|
|Male              |Asian/Asian American              |Third-year student/Junior   |High Exposure  |           2.13|    26.09|
|Male              |Asian/Asian American              |Third-year student/Junior   |Some Exposure  |           1.45|    39.12|
|Male              |Black/African American            |Fifth-year or beyond        |High Exposure  |           1.55|    18.37|
|Male              |Black/African American            |First-year student/Freshman |No Exposure    |           2.06|     7.25|
|Male              |Black/African American            |First-year student/Freshman |Some Exposure  |           1.55|    37.26|
|Male              |Black/African American            |Fourth-year student/Senior  |High Exposure  |           1.53|    24.64|
|Male              |Black/African American            |Fourth-year student/Senior  |Some Exposure  |           1.56|    43.48|
|Male              |Black/African American            |Second-year/Sophomore       |No Exposure    |           2.47|    23.19|
|Male              |Black/African American            |Second-year/Sophomore       |Some Exposure  |           1.79|    37.68|
|Male              |Multi-racial                      |First-year student/Freshman |High Exposure  |           1.73|    34.49|
|Male              |Multi-racial                      |First-year student/Freshman |Some Exposure  |           1.84|    40.58|
|Male              |Multi-racial                      |Fourth-year student/Senior  |High Exposure  |           1.80|    20.22|
|Male              |Multi-racial                      |Fourth-year student/Senior  |Some Exposure  |           1.83|    24.64|
|Male              |Multi-racial                      |Second-year/Sophomore       |High Exposure  |           2.00|    31.88|
|Male              |Multi-racial                      |Second-year/Sophomore       |No Exposure    |           2.00|    28.81|
|Male              |Multi-racial                      |Second-year/Sophomore       |Some Exposure  |           1.74|    36.96|
|Male              |Multi-racial                      |Third-year student/Junior   |High Exposure  |           1.76|    22.46|
|Male              |Some other race                   |First-year student/Freshman |No Exposure    |           1.92|    23.19|
|Male              |Some other race                   |First-year student/Freshman |Some Exposure  |           1.93|    29.50|
|Male              |Some other race                   |Fourth-year student/Senior  |High Exposure  |           1.67|    11.59|
|Male              |Some other race                   |Fourth-year student/Senior  |Some Exposure  |           2.05|    20.29|
|Male              |Some other race                   |Third-year student/Junior   |High Exposure  |           1.29|    63.04|
|Male              |Some other race                   |Third-year student/Junior   |No Exposure    |           2.00|    10.00|
|Male              |White/Caucasian/European American |Fifth-year or beyond        |High Exposure  |           2.13|    28.26|
|Male              |White/Caucasian/European American |Fifth-year or beyond        |Some Exposure  |           2.02|    26.33|
|Male              |White/Caucasian/European American |First-year student/Freshman |High Exposure  |           2.03|    12.68|
|Male              |White/Caucasian/European American |First-year student/Freshman |No Exposure    |           1.64|    38.95|
|Male              |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |           1.91|    26.15|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |           1.88|    20.41|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |           1.87|    27.77|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |High Exposure  |           2.08|    22.46|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |No Exposure    |           1.97|    22.50|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |Some Exposure  |           1.95|    26.99|
|Male              |White/Caucasian/European American |Third-year student/Junior   |High Exposure  |           1.71|    23.19|
|Male              |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |           1.89|    24.71|
|Male              |White/Caucasian/European American |NA                          |No Exposure    |           1.59|    47.83|
|Non-binary        |Native Hawaiian/Pacific Islander  |First-year student/Freshman |No Exposure    |           1.80|    11.59|
|Non-binary        |Prefer not to say                 |Second-year/Sophomore       |Some Exposure  |           1.91|    23.19|
|Non-binary        |White/Caucasian/European American |Fifth-year or beyond        |High Exposure  |           2.15|    16.67|
|Non-binary        |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |           1.86|    18.84|
|Non-binary        |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |           1.78|    32.85|
|Non-binary        |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |           1.79|    20.77|
|Non-binary        |White/Caucasian/European American |Second-year/Sophomore       |High Exposure  |           2.04|    31.88|
|Non-binary        |White/Caucasian/European American |Second-year/Sophomore       |No Exposure    |           2.16|    17.39|
|Non-binary        |White/Caucasian/European American |Second-year/Sophomore       |Some Exposure  |           1.81|    18.84|
|Non-binary        |White/Caucasian/European American |Third-year student/Junior   |High Exposure  |           1.94|    22.46|
|Non-binary        |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |           1.85|    24.20|
|Other             |Asian/Asian American              |First-year student/Freshman |High Exposure  |           2.08|    47.83|
|Other             |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |           1.65|    21.74|
|Other             |White/Caucasian/European American |Second-year/Sophomore       |High Exposure  |           2.55|    13.04|
|Prefer not to say |Asian/Asian American              |Fourth-year student/Senior  |Some Exposure  |           2.06|    23.19|
|Prefer not to say |Multi-racial                      |Fourth-year student/Senior  |High Exposure  |           1.98|    40.58|
|Prefer not to say |Prefer not to say                 |Third-year student/Junior   |Some Exposure  |           1.39|    40.58|
|Prefer not to say |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |           2.63|    13.04|
|Prefer not to say |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |           1.71|    14.49|
|Prefer not to say |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |           2.07|    21.74|
|Prefer not to say |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |           2.23|    23.19|
|NA                |NA                                |NA                          |No Exposure    |           1.35|    26.09|

# Psychology Exposure Summary Table

```
## ### Descriptive Table
```



Table: Table X. Endorsement, Certainty, and IDK by Psychology Course Exposure Group

|Psych_Exposure | Endorsement_Mean| Certainty_Mean| IDK_Mean|   N|
|:--------------|----------------:|--------------:|--------:|---:|
|High Exposure  |            -0.35|           1.88|    23.41| 382|
|No Exposure    |             0.17|           1.78|    29.05|  86|
|Some Exposure  |            -0.17|           1.79|    26.75| 438|

# Plots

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

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/plots-1.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/plots-2.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/plots-3.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/plots-4.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/plots-5.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/plots-6.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/plots-7.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/plots-8.png)<!-- -->

```
## Warning: Removed 1 row containing non-finite outside the scale range
## (`stat_summary()`).
```

```
## Warning: Removed 1 row containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/plots-9.png)<!-- -->

```
## Warning: Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
## Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/plots-10.png)<!-- -->

```
## Warning: Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
## Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/plots-11.png)<!-- -->

```
## Warning: Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
## Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/plots-12.png)<!-- -->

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
## # A tibble: 3 × 5
##   Source               Count Percent_Responses Percent_Correct Percent_Incorrect
##   <chr>                <int>             <dbl>           <dbl>             <dbl>
## 1 In a class in high … 20767              38.4            53.1              46.9
## 2 Elsewhere            17841              33              42.8              57.2
## 3 I have never heard … 15445              28.6            18.7              81.3
```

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
## (Intercept)                                               -0.28977    0.01513
## factor(Source)I have never heard or read about this topic -1.17866    0.02558
## factor(Source)In a class in high school or college         0.41253    0.02055
##                                                           z value Pr(>|z|)    
## (Intercept)                                                -19.15   <2e-16 ***
## factor(Source)I have never heard or read about this topic  -46.07   <2e-16 ***
## factor(Source)In a class in high school or college          20.07   <2e-16 ***
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
## (Dispersion parameter for binomial family taken to be 1)
## 
##     Null deviance: 72697  on 54052  degrees of freedom
## Residual deviance: 67966  on 54050  degrees of freedom
## AIC: 67972
## 
## Number of Fisher Scoring iterations: 4
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/second supplementary-1.png)<!-- -->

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
|Myth 18 | -1.5899371| 1.264871|
|Myth 19 | -1.2842767| 1.605937|
|Myth 20 | -0.6817610| 1.850347|
|Myth 21 |  0.2170640| 1.663021|
|Myth 22 |  0.5570891| 1.312221|
|Myth 23 |  0.5897114| 1.403887|
|Myth 24 | -0.2484316| 1.086007|
|Myth 25 |  0.8933501| 1.248081|
|Myth 26 |  0.1819322| 1.560593|
|Myth 27 | -0.0765370| 1.662599|
|Myth 28 | -0.8971142| 1.951537|
|Myth 29 | -0.4629862| 1.811520|
|Myth 30 |  0.3538269| 1.791318|
|Myth 31 |  0.4084682| 1.432619|
|Myth 32 | -0.1793275| 1.392076|
|Myth 33 |  0.7347447| 1.805540|
|Myth 34 | -2.0186800| 1.314944|
|Myth 35 |  0.0621891| 1.469868|
|Myth 36 | -0.1731009| 1.268720|
|Myth 37 | -0.4850746| 1.537745|
|Myth 38 | -0.7745953| 1.489030|
|Myth 39 |  0.7173101| 1.671542|
|Myth 40 | -0.2615193| 1.463215|
|Myth 41 |  1.0263819| 1.507401|
|Myth 42 | -0.3015075| 1.453531|
|Myth 43 | -0.2675879| 1.530406|
|Myth 44 |  0.9711055| 1.249068|
|Myth 45 | -1.8015075| 1.252237|
|Myth 46 | -0.3266332| 1.644153|
|Myth 47 | -0.2035176| 1.531649|
|Myth 48 |  0.8668342| 1.566105|
|Myth 49 |  1.0037688| 1.362106|
|Myth 50 |  0.5741206| 1.237073|
|Myth 51 |  0.1482412| 1.460812|
|Myth 52 |  0.3693467| 1.146727|
|Myth 53 | -0.6268844| 1.512291|
|Myth 54 | -1.2914573| 1.202922|
|Myth 55 | -1.0778894| 1.337966|
|Myth 56 | -1.1821608| 1.353582|
|Myth 57 | -0.1947236| 1.579275|
|Myth 58 | -1.3806533| 1.590721|
|Myth 59 | -0.6532663| 1.298428|
|Myth 60 | -1.1419598| 1.456695|
|Myth 61 | -0.2229299| 2.064640|
|Myth 62 | -1.8305732| 1.459691|
|Myth 64 |  0.0318066| 1.171968|
|Myth 66 | -1.1707006| 1.519904|
|Myth 67 | -0.4216561| 1.068706|
|Myth 68 |  0.1312102| 1.300258|
|Myth 69 | -0.7248408| 1.770134|
|Myth 71 | -1.5154512| 1.259644|
|Myth 72 |  0.2274413| 1.621388|
|NA      |         NA|       NA|
|NA      |         NA|       NA|

# July 14 additional work
## Average Responses by Year in School and Psych Major Status

Table: Table Y. Average Misconception Response Across All Myths by Year in School and Psychology Major Status

|School.year                 |Is.Psych.Major | OverallMean| OverallSD|   N|
|:---------------------------|:--------------|-----------:|---------:|---:|
|Fifth-year or beyond        |FALSE          |       -0.17|      0.54|  18|
|Fifth-year or beyond        |TRUE           |       -0.37|      0.52|  16|
|First-year student/Freshman |FALSE          |       -0.08|      0.47| 239|
|First-year student/Freshman |TRUE           |       -0.16|      0.49|  63|
|Fourth-year student/Senior  |FALSE          |       -0.16|      0.43|  90|
|Fourth-year student/Senior  |TRUE           |       -0.27|      0.46|  79|
|Second-year/Sophomore       |FALSE          |       -0.14|      0.43| 138|
|Second-year/Sophomore       |TRUE           |       -0.26|      0.40|  68|
|Third-year student/Junior   |FALSE          |       -0.17|      0.42| 107|
|Third-year student/Junior   |TRUE           |       -0.31|      0.49|  82|

```
## Table X omitted from Word output (too wide). See HTML version.
```

```
## Table X omitted from Word output (too wide). See HTML version.
```



Table: Table X. Percent of Participants by Psychology Exposure Group

|Psych_Exposure |   n| Percent|
|:--------------|---:|-------:|
|High Exposure  | 382|    42.2|
|No Exposure    |  86|     9.5|
|Some Exposure  | 438|    48.3|
# Added 7/31 Mean change in endorsement score from first-year to senior, psych  and non-majors:

```
## # A tibble: 2 × 8
##   Is.Psych.Major MeanEndorsement_First-year student/Fre…¹ MeanEndorsement_Four…²
##   <lgl>                                             <dbl>                  <dbl>
## 1 FALSE                                           -0.0778                 -0.162
## 2 TRUE                                            -0.156                  -0.265
## # ℹ abbreviated names: ¹​`MeanEndorsement_First-year student/Freshman`,
## #   ²​`MeanEndorsement_Fourth-year student/Senior`
## # ℹ 5 more variables: `SD_First-year student/Freshman` <dbl>,
## #   `SD_Fourth-year student/Senior` <dbl>,
## #   `N_First-year student/Freshman` <int>,
## #   `N_Fourth-year student/Senior` <int>, Change <dbl>
```

```
## 
## Call:
## lm(formula = MeanEndorsement ~ School.year * Is.Psych.Major, 
##     data = analysis_df)
## 
## Residuals:
##      Min       1Q   Median       3Q      Max 
## -1.31456 -0.33019  0.03436  0.29523  1.47784 
## 
## Coefficients:
##                                                          Estimate Std. Error
## (Intercept)                                              -0.07784    0.02991
## School.yearFourth-year student/Senior                    -0.08374    0.05718
## Is.Psych.MajorTRUE                                       -0.07847    0.06548
## School.yearFourth-year student/Senior:Is.Psych.MajorTRUE -0.02510    0.09679
##                                                          t value Pr(>|t|)   
## (Intercept)                                               -2.603  0.00955 **
## School.yearFourth-year student/Senior                     -1.464  0.14376   
## Is.Psych.MajorTRUE                                        -1.198  0.23138   
## School.yearFourth-year student/Senior:Is.Psych.MajorTRUE  -0.259  0.79548   
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
## Residual standard error: 0.4624 on 467 degrees of freedom
## Multiple R-squared:  0.02167,	Adjusted R-squared:  0.01538 
## F-statistic: 3.447 on 3 and 467 DF,  p-value: 0.01663
```

```
## # Effect Size for ANOVA (Type I)
## 
## Parameter                  | Eta2 (partial) |       95% CI
## ----------------------------------------------------------
## School.year                |           0.01 | [0.00, 1.00]
## Is.Psych.Major             |       7.40e-03 | [0.00, 1.00]
## School.year:Is.Psych.Major |       1.44e-04 | [0.00, 1.00]
## 
## - One-sided CIs: upper bound fixed at [1.00].
```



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

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/myths by year or major-1.png)<!-- -->

```
## 
## [[2]]
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/myths by year or major-2.png)<!-- -->

```
## 
## [[3]]
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/myths by year or major-3.png)<!-- -->

```
## 
## [[4]]
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/myths by year or major-4.png)<!-- -->

```
## 
## [[5]]
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/myths by year or major-5.png)<!-- -->

# Are there “sticky” myths or “learning” myths?
# Myth change from freshmen to seniors

Table: Table E. Learning Myths: Largest Change in Mean Response (Freshmen to Seniors)

| Myth| First-year student/Freshman| Fourth-year student/Senior|     Change|Type     |
|----:|---------------------------:|--------------------------:|----------:|:--------|
|    7|                  -1.1461538|                 -1.8775510| -0.7313972|Learning |
|   61|                   0.0232558|                 -0.7039474| -0.7272032|Learning |
|   38|                  -0.4719101|                 -0.9802632| -0.5083530|Learning |



Table: Table F. Sticky Myths: Smallest Change in Mean Response (Freshmen to Seniors)

| Myth| First-year student/Freshman| Fourth-year student/Senior|     Change|Type   |
|----:|---------------------------:|--------------------------:|----------:|:------|
|   49|                   0.7509579|                  1.2214765|  0.4705187|Sticky |
|   20|                  -0.3270677|                 -0.7933333| -0.4662657|Sticky |
|   71|                  -1.3108614|                 -1.7466667| -0.4358052|Sticky |
|   28|                  -0.6292135|                 -1.0592105| -0.4299970|Sticky |
|   69|                  -0.8294574|                 -0.4144737|  0.4149837|Sticky |
|    1|                   1.3692308|                  1.7823129|  0.4130822|Sticky |
|   11|                  -0.6090226|                 -1.0133333| -0.4043108|Sticky |
|    9|                  -1.3461538|                 -1.7414966| -0.3953428|Sticky |
|   21|                   0.3520599|                 -0.0394737| -0.3915336|Sticky |
|   53|                  -0.3218391|                 -0.6800000| -0.3581609|Sticky |
|   59|                  -0.4521073|                 -0.7866667| -0.3345594|Sticky |
|    8|                  -0.6730769|                 -1.0000000| -0.3269231|Sticky |
|   39|                   0.5955056|                  0.9210526|  0.3255470|Sticky |
|   45|                  -1.6551724|                 -1.9798658| -0.3246934|Sticky |
|   66|                  -1.2829457|                 -0.9605263|  0.3224194|Sticky |
|   57|                  -0.3103448|                 -0.0133333|  0.2970115|Sticky |
|   67|                  -0.2519380|                 -0.5394737| -0.2875357|Sticky |
|   16|                  -0.5187970|                 -0.8000000| -0.2812030|Sticky |
|   35|                   0.2734082|                  0.0000000| -0.2734082|Sticky |
|   15|                   1.8721805|                  1.6000000| -0.2721805|Sticky |
|   54|                  -1.1647510|                 -1.4266667| -0.2619157|Sticky |
|   34|                  -1.8501873|                 -2.1118421| -0.2616548|Sticky |
|   72|                   0.3370787|                  0.0866667| -0.2504120|Sticky |
|   30|                   0.5617978|                  0.3157895| -0.2460083|Sticky |
|   40|                  -0.1235955|                 -0.3552632| -0.2316677|Sticky |
|   29|                  -0.2883895|                 -0.5197368| -0.2313473|Sticky |
|   55|                  -1.0038314|                 -1.2333333| -0.2295019|Sticky |
|   41|                   0.8237548|                  1.0469799|  0.2232251|Sticky |
|   68|                   0.2054264|                 -0.0131579| -0.2185843|Sticky |
|   22|                   0.7265918|                  0.5197368| -0.2068549|Sticky |
|   18|                  -1.5075188|                 -1.7133333| -0.2058145|Sticky |
|    2|                   1.3192308|                  1.1156463| -0.2035845|Sticky |
|   47|                  -0.1111111|                 -0.3020134| -0.1909023|Sticky |
|   62|                  -1.6395349|                 -1.8223684| -0.1828335|Sticky |
|   36|                  -0.2546816|                 -0.0723684|  0.1823132|Sticky |
|   42|                  -0.3218391|                 -0.4899329| -0.1680938|Sticky |
|   43|                  -0.0919540|                 -0.2550336| -0.1630795|Sticky |
|   10|                  -0.0846154|                 -0.2448980| -0.1602826|Sticky |
|   24|                  -0.3220974|                 -0.1776316|  0.1444658|Sticky |
|   58|                  -1.3256705|                 -1.4666667| -0.1409962|Sticky |
|   19|                  -1.1729323|                 -1.3066667| -0.1337343|Sticky |
|   46|                  -0.1609195|                 -0.2885906| -0.1276711|Sticky |
|   14|                   0.1203008|                  0.2466667|  0.1263659|Sticky |
|   31|                   0.3183521|                  0.4276316|  0.1092795|Sticky |
|    6|                  -0.1737452|                 -0.2789116| -0.1051664|Sticky |
|    4|                   0.8230769|                  0.9251701|  0.1020931|Sticky |
|   56|                  -1.1187739|                 -1.2133333| -0.0945594|Sticky |
|   12|                   0.6240602|                  0.5400000| -0.0840602|Sticky |
|   33|                   0.7003745|                  0.7828947|  0.0825202|Sticky |
|    3|                   1.2538462|                  1.1768707| -0.0769754|Sticky |
|   27|                  -0.0187266|                 -0.0921053| -0.0733787|Sticky |
|   13|                   1.3834586|                  1.4533333|  0.0698747|Sticky |
|   26|                   0.1161049|                  0.1842105|  0.0681057|Sticky |
|   60|                  -1.1724138|                 -1.1066667|  0.0657471|Sticky |
|   17|                   0.3947368|                  0.4533333|  0.0585965|Sticky |
|   52|                   0.3984674|                  0.3400000| -0.0584674|Sticky |
|   25|                   0.8202247|                  0.8750000|  0.0547753|Sticky |
|   32|                  -0.1910112|                 -0.2434211| -0.0524098|Sticky |
|   37|                  -0.5955056|                 -0.5460526|  0.0494530|Sticky |
|   48|                   0.8582375|                  0.8993289|  0.0410913|Sticky |
|   23|                   0.6329588|                  0.5921053| -0.0408535|Sticky |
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
## -1.52967 -0.30192  0.02105  0.29523  1.51268 
## 
## Coefficients:
##                                                            Estimate Std. Error
## (Intercept)                                               -0.165468   0.107083
## School.yearFirst-year student/Freshman                     0.087630   0.111042
## School.yearFourth-year student/Senior                      0.003894   0.117304
## School.yearSecond-year/Sophomore                           0.028473   0.113853
## School.yearThird-year student/Junior                      -0.005170   0.115740
## Is.Psych.MajorTRUE                                        -0.202285   0.156099
## School.yearFirst-year student/Freshman:Is.Psych.MajorTRUE  0.123815   0.168840
## School.yearFourth-year student/Senior:Is.Psych.MajorTRUE   0.098711   0.171094
## School.yearSecond-year/Sophomore:Is.Psych.MajorTRUE        0.083150   0.169994
## School.yearThird-year student/Junior:Is.Psych.MajorTRUE    0.058499   0.169744
##                                                           t value Pr(>|t|)
## (Intercept)                                                -1.545    0.123
## School.yearFirst-year student/Freshman                      0.789    0.430
## School.yearFourth-year student/Senior                       0.033    0.974
## School.yearSecond-year/Sophomore                            0.250    0.803
## School.yearThird-year student/Junior                       -0.045    0.964
## Is.Psych.MajorTRUE                                         -1.296    0.195
## School.yearFirst-year student/Freshman:Is.Psych.MajorTRUE   0.733    0.464
## School.yearFourth-year student/Senior:Is.Psych.MajorTRUE    0.577    0.564
## School.yearSecond-year/Sophomore:Is.Psych.MajorTRUE         0.489    0.625
## School.yearThird-year student/Junior:Is.Psych.MajorTRUE     0.345    0.730
## 
## Residual standard error: 0.4543 on 890 degrees of freedom
## Multiple R-squared:  0.03038,	Adjusted R-squared:  0.02057 
## F-statistic: 3.098 on 9 and 890 DF,  p-value: 0.001129
```

![](July-Additions2--WORKING-7-28-fixing-as-I-go-_files/figure-docx/developmental trend-1.png)<!-- -->

# Do psych majors outperform non-majors within each year?

```
## $emmeans
## School.year = Fifth-year or beyond:
##  Is.Psych.Major  emmean     SE  df lower.CL upper.CL
##  FALSE          -0.1655 0.1070 890   -0.376   0.0447
##   TRUE          -0.3678 0.1140 890   -0.591  -0.1448
## 
## School.year = First-year student/Freshman:
##  Is.Psych.Major  emmean     SE  df lower.CL upper.CL
##  FALSE          -0.0778 0.0294 890   -0.136  -0.0202
##   TRUE          -0.1563 0.0572 890   -0.269  -0.0440
## 
## School.year = Fourth-year student/Senior:
##  Is.Psych.Major  emmean     SE  df lower.CL upper.CL
##  FALSE          -0.1616 0.0479 890   -0.256  -0.0676
##   TRUE          -0.2651 0.0511 890   -0.365  -0.1648
## 
## School.year = Second-year/Sophomore:
##  Is.Psych.Major  emmean     SE  df lower.CL upper.CL
##  FALSE          -0.1370 0.0387 890   -0.213  -0.0611
##   TRUE          -0.2561 0.0551 890   -0.364  -0.1480
## 
## School.year = Third-year student/Junior:
##  Is.Psych.Major  emmean     SE  df lower.CL upper.CL
##  FALSE          -0.1706 0.0439 890   -0.257  -0.0844
##   TRUE          -0.3144 0.0502 890   -0.413  -0.2160
## 
## Confidence level used: 0.95 
## 
## $contrasts
## School.year = Fifth-year or beyond:
##  contrast     estimate     SE  df t.ratio p.value
##  FALSE - TRUE   0.2023 0.1560 890   1.296  0.1954
## 
## School.year = First-year student/Freshman:
##  contrast     estimate     SE  df t.ratio p.value
##  FALSE - TRUE   0.0785 0.0643 890   1.220  0.2229
## 
## School.year = Fourth-year student/Senior:
##  contrast     estimate     SE  df t.ratio p.value
##  FALSE - TRUE   0.1036 0.0700 890   1.479  0.1396
## 
## School.year = Second-year/Sophomore:
##  contrast     estimate     SE  df t.ratio p.value
##  FALSE - TRUE   0.1191 0.0673 890   1.770  0.0771
## 
## School.year = Third-year student/Junior:
##  contrast     estimate     SE  df t.ratio p.value
##  FALSE - TRUE   0.1438 0.0667 890   2.156  0.0313
```



Table: Table G. Pairwise Comparisons of Psychology Major vs Non-Major Within Each Year

|contrast     |School.year                 |  estimate|        SE|  df|  t.ratio|   p.value|
|:------------|:---------------------------|---------:|---------:|---:|--------:|---------:|
|FALSE - TRUE |Fifth-year or beyond        | 0.2022852| 0.1560993| 890| 1.295875| 0.1953546|
|FALSE - TRUE |First-year student/Freshman | 0.0784707| 0.0643416| 890| 1.219594| 0.2229419|
|FALSE - TRUE |Fourth-year student/Senior  | 0.1035743| 0.0700433| 890| 1.478718| 0.1395694|
|FALSE - TRUE |Second-year/Sophomore       | 0.1191356| 0.0673128| 890| 1.769881| 0.0770894|
|FALSE - TRUE |Third-year student/Junior   | 0.1437866| 0.0666791| 890| 2.156395| 0.0313201|

# Numbers

```
## # A tibble: 10 × 5
##    Year                        Major OverallMean OverallSD     N
##    <chr>                       <chr>       <dbl>     <dbl> <int>
##  1 Fifth-year or beyond        FALSE       -0.17      0.54    18
##  2 Fifth-year or beyond        TRUE        -0.37      0.52    16
##  3 First-year student/Freshman FALSE       -0.08      0.47   239
##  4 First-year student/Freshman TRUE        -0.16      0.49    63
##  5 Fourth-year student/Senior  FALSE       -0.16      0.43    90
##  6 Fourth-year student/Senior  TRUE        -0.27      0.46    79
##  7 Second-year/Sophomore       FALSE       -0.14      0.43   138
##  8 Second-year/Sophomore       TRUE        -0.26      0.4     68
##  9 Third-year student/Junior   FALSE       -0.17      0.42   107
## 10 Third-year student/Junior   TRUE        -0.31      0.49    82
```

```
##                                                               Estimate
## (Intercept)                                               -0.165468431
## School.yearFirst-year student/Freshman                     0.087629681
## School.yearFourth-year student/Senior                      0.003893906
## School.yearSecond-year/Sophomore                           0.028473334
## School.yearThird-year student/Junior                      -0.005169549
## Is.Psych.MajorTRUE                                        -0.202285193
## School.yearFirst-year student/Freshman:Is.Psych.MajorTRUE  0.123814514
## School.yearFourth-year student/Senior:Is.Psych.MajorTRUE   0.098710929
## School.yearSecond-year/Sophomore:Is.Psych.MajorTRUE        0.083149619
## School.yearThird-year student/Junior:Is.Psych.MajorTRUE    0.058498626
##                                                           Std. Error
## (Intercept)                                                0.1070833
## School.yearFirst-year student/Freshman                     0.1110425
## School.yearFourth-year student/Senior                      0.1173038
## School.yearSecond-year/Sophomore                           0.1138530
## School.yearThird-year student/Junior                       0.1157403
## Is.Psych.MajorTRUE                                         0.1560993
## School.yearFirst-year student/Freshman:Is.Psych.MajorTRUE  0.1688397
## School.yearFourth-year student/Senior:Is.Psych.MajorTRUE   0.1710937
## School.yearSecond-year/Sophomore:Is.Psych.MajorTRUE        0.1699942
## School.yearThird-year student/Junior:Is.Psych.MajorTRUE    0.1697443
##                                                               t value  Pr(>|t|)
## (Intercept)                                               -1.54523145 0.1226458
## School.yearFirst-year student/Freshman                     0.78915445 0.4302319
## School.yearFourth-year student/Senior                      0.03319504 0.9735265
## School.yearSecond-year/Sophomore                           0.25008864 0.8025765
## School.yearThird-year student/Junior                      -0.04466506 0.9643843
## Is.Psych.MajorTRUE                                        -1.29587472 0.1953546
## School.yearFirst-year student/Freshman:Is.Psych.MajorTRUE  0.73332574 0.4635529
## School.yearFourth-year student/Senior:Is.Psych.MajorTRUE   0.57694065 0.5641254
## School.yearSecond-year/Sophomore:Is.Psych.MajorTRUE        0.48913221 0.6248686
## School.yearThird-year student/Junior:Is.Psych.MajorTRUE    0.34462802 0.7304555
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
## # A tibble: 3 × 3
##   Psych_Exposure     n Percent
##   <chr>          <int>   <dbl>
## 1 High Exposure    382    42.2
## 2 No Exposure       86     9.5
## 3 Some Exposure    438    48.3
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



# July 16 additions
### Table addition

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
   18         0.81          0.39    11.8         45.8
   19         0.65          0.48    20.9         15.1
   20         0.52          0.50    21.6         58.0
   21         0.37          0.48    19.2         31.5
   22         0.15          0.35    34.4         23.1
   23         0.16          0.37    33.8         30.6
   24         0.28          0.45    55.6         18.0
   25         0.10          0.31    24.7         46.7
   26         0.31          0.46    33.2         38.5
   27         0.39          0.49    19.1         44.6
   28         0.60          0.49    12.8         57.0
   29         0.42          0.49    27.0         43.9
   30         0.29          0.46    17.6         62.7
   31         0.25          0.43    22.2         22.6
   32         0.37          0.48    34.6         36.8
   33         0.25          0.43    14.3         52.2
   34         0.86          0.35     8.7         77.7
   35         0.32          0.47    32.6         32.4
   36         0.33          0.47    47.3         27.5
   37         0.39          0.49    37.3         13.3
   38         0.58          0.49    23.3         42.4
   39         0.21          0.41    22.3         28.7
   40         0.34          0.47    38.0         21.3
   41         0.12          0.32    25.6         46.1
   42         0.37          0.48    34.9         16.3
   43         0.33          0.47    41.1         34.1
   44         0.10          0.30    22.1         43.1
   45         0.85          0.35     9.9         37.3
   46         0.50          0.50    14.7         30.4
   47         0.45          0.50    21.4         31.1
   48         0.21          0.41    11.4         33.4
   49         0.08          0.28    34.0         12.6
   50         0.16          0.36    30.7         25.7
   51         0.25          0.44    37.7         13.4
   52         0.15          0.35    43.3         21.6
   53         0.45          0.50    36.1         18.6
   54         0.75          0.43    20.9         62.5
   55         0.68          0.47    22.1         54.4
   56         0.72          0.45    15.8         32.5
   57         0.38          0.49    36.4         54.3
   58         0.74          0.44    15.1         51.9
   59         0.51          0.50    34.2         42.4
   60         0.66          0.47    23.6         45.6
   61         0.46          0.50    10.4         73.8
   62         0.76          0.43    17.3         35.8
   64         0.22          0.41    51.0         17.7
   66         0.70          0.46    16.7         46.8
   67         0.34          0.48    57.3         16.0
   68         0.24          0.43    44.3          8.1
   69         0.59          0.49    17.6         59.6
   71         0.79          0.41    16.4         42.0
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
   18     -1.59       1.26    11.8         45.8
   19     -1.28       1.61    20.9         15.1
   20     -0.68       1.85    21.6         58.0
   21      0.22       1.66    19.2         31.5
   22      0.56       1.31    34.4         23.1
   23      0.59       1.40    33.8         30.6
   24     -0.25       1.09    55.6         18.0
   25      0.89       1.25    24.7         46.7
   26      0.18       1.56    33.2         38.5
   27     -0.08       1.66    19.1         44.6
   28     -0.90       1.95    12.8         57.0
   29     -0.46       1.81    27.0         43.9
   30      0.35       1.79    17.6         62.7
   31      0.41       1.43    22.2         22.6
   32     -0.18       1.39    34.6         36.8
   33      0.73       1.81    14.3         52.2
   34     -2.02       1.31     8.7         77.7
   35      0.06       1.47    32.6         32.4
   36     -0.17       1.27    47.3         27.5
   37     -0.49       1.54    37.3         13.3
   38     -0.77       1.49    23.3         42.4
   39      0.72       1.67    22.3         28.7
   40     -0.26       1.46    38.0         21.3
   41      1.03       1.51    25.6         46.1
   42     -0.30       1.45    34.9         16.3
   43     -0.27       1.53    41.1         34.1
   44      0.97       1.25    22.1         43.1
   45     -1.80       1.25     9.9         37.3
   46     -0.33       1.64    14.7         30.4
   47     -0.20       1.53    21.4         31.1
   48      0.87       1.57    11.4         33.4
   49      1.00       1.36    34.0         12.6
   50      0.57       1.24    30.7         25.7
   51      0.15       1.46    37.7         13.4
   52      0.37       1.15    43.3         21.6
   53     -0.63       1.51    36.1         18.6
   54     -1.29       1.20    20.9         62.5
   55     -1.08       1.34    22.1         54.4
   56     -1.18       1.35    15.8         32.5
   57     -0.19       1.58    36.4         54.3
   58     -1.38       1.59    15.1         51.9
   59     -0.65       1.30    34.2         42.4
   60     -1.14       1.46    23.6         45.6
   61     -0.22       2.06    10.4         73.8
   62     -1.83       1.46    17.3         35.8
   64      0.03       1.17    51.0         17.7
   66     -1.17       1.52    16.7         46.8
   67     -0.42       1.07    57.3         16.0
   68      0.13       1.30    44.3          8.1
   69     -0.72       1.77    17.6         59.6
   71     -1.52       1.26    16.4         42.0
   72      0.23       1.62    22.0         43.5

# July 23 additions

Table: Table 1. Descriptive characteristics of participants at each institution.

|Institution                    |   N|GPA M (SD)  |Gender (M/F/NB/O) |Race (W/B/A/M/O) |
|:------------------------------|---:|:-----------|:-----------------|:----------------|
|Bridgewater State University   | 120|3.16 (0.68) |15/103/2/0        |77/12/7/14/10    |
|California Baptist University  |  91|3.52 (0.38) |18/72/1/0         |56/4/6/9/16      |
|Carthage College               |  28|3.76 (0.28) |5/17/6/0          |26/0/1/1/0       |
|Creighton University           |  99|3.49 (0.44) |33/65/1/0         |73/2/16/5/3      |
|University of Michigan         | 154|3.68 (0.33) |45/106/1/1        |92/12/33/10/6    |
|University of Minnesota Duluth |  17|3.69 (0.32) |3/11/1/2          |15/0/2/0/0       |
|University of South Florida    | 175|3.57 (0.54) |32/134/7/2        |103/11/28/15/18  |
|Western Kentucky University    | 222|3.38 (0.56) |48/159/10/5       |188/9/10/9/6     |
|All Institutions               | 906|3.48 (0.53) |199/667/29/10     |630/50/103/63/59 |

