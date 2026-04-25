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

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/chunky friend-1.png)<!-- -->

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
|Female            |American Indian/Alaska Native     |First-year student/Freshman |Some Exposure  |            -0.71|
|Female            |American Indian/Alaska Native     |Second-year/Sophomore       |Some Exposure  |            -0.50|
|Female            |American Indian/Alaska Native     |Third-year student/Junior   |Some Exposure  |            -0.62|
|Female            |Asian/Asian American              |Fifth-year or beyond        |High Exposure  |             0.28|
|Female            |Asian/Asian American              |First-year student/Freshman |High Exposure  |            -0.29|
|Female            |Asian/Asian American              |First-year student/Freshman |No Exposure    |             0.12|
|Female            |Asian/Asian American              |First-year student/Freshman |Psych Major    |            -0.75|
|Female            |Asian/Asian American              |First-year student/Freshman |Some Exposure  |            -0.25|
|Female            |Asian/Asian American              |Fourth-year student/Senior  |High Exposure  |            -0.22|
|Female            |Asian/Asian American              |Fourth-year student/Senior  |Psych Major    |            -0.33|
|Female            |Asian/Asian American              |Fourth-year student/Senior  |Some Exposure  |             0.15|
|Female            |Asian/Asian American              |Second-year/Sophomore       |High Exposure  |            -0.32|
|Female            |Asian/Asian American              |Second-year/Sophomore       |No Exposure    |            -0.20|
|Female            |Asian/Asian American              |Second-year/Sophomore       |Psych Major    |            -0.22|
|Female            |Asian/Asian American              |Second-year/Sophomore       |Some Exposure  |            -0.27|
|Female            |Asian/Asian American              |Third-year student/Junior   |High Exposure  |             0.62|
|Female            |Asian/Asian American              |Third-year student/Junior   |Neuro Major    |            -0.45|
|Female            |Asian/Asian American              |Third-year student/Junior   |Psych Major    |            -0.14|
|Female            |Asian/Asian American              |Third-year student/Junior   |Some Exposure  |            -0.74|
|Female            |Black/African American            |Fifth-year or beyond        |Psych Major    |            -0.26|
|Female            |Black/African American            |Fifth-year or beyond        |Some Exposure  |             1.43|
|Female            |Black/African American            |First-year student/Freshman |No Exposure    |             0.02|
|Female            |Black/African American            |First-year student/Freshman |Some Exposure  |            -0.11|
|Female            |Black/African American            |Fourth-year student/Senior  |High Exposure  |            -0.41|
|Female            |Black/African American            |Fourth-year student/Senior  |Psych Major    |            -0.30|
|Female            |Black/African American            |Second-year/Sophomore       |High Exposure  |            -0.44|
|Female            |Black/African American            |Second-year/Sophomore       |No Exposure    |             0.08|
|Female            |Black/African American            |Second-year/Sophomore       |Psych Major    |            -0.09|
|Female            |Black/African American            |Third-year student/Junior   |High Exposure  |            -0.08|
|Female            |Black/African American            |Third-year student/Junior   |Psych Major    |             0.05|
|Female            |Black/African American            |Third-year student/Junior   |Some Exposure  |            -0.19|
|Female            |Multi-racial                      |Fifth-year or beyond        |High Exposure  |            -1.30|
|Female            |Multi-racial                      |Fifth-year or beyond        |Psych Major    |            -0.31|
|Female            |Multi-racial                      |First-year student/Freshman |No Exposure    |             0.42|
|Female            |Multi-racial                      |First-year student/Freshman |Psych Major    |             0.08|
|Female            |Multi-racial                      |First-year student/Freshman |Some Exposure  |             0.04|
|Female            |Multi-racial                      |Fourth-year student/Senior  |High Exposure  |            -0.18|
|Female            |Multi-racial                      |Fourth-year student/Senior  |Psych Major    |            -0.16|
|Female            |Multi-racial                      |Fourth-year student/Senior  |Some Exposure  |            -0.01|
|Female            |Multi-racial                      |Second-year/Sophomore       |High Exposure  |            -1.02|
|Female            |Multi-racial                      |Second-year/Sophomore       |No Exposure    |             0.85|
|Female            |Multi-racial                      |Second-year/Sophomore       |Psych Major    |            -0.60|
|Female            |Multi-racial                      |Second-year/Sophomore       |Some Exposure  |            -0.30|
|Female            |Multi-racial                      |Third-year student/Junior   |No Exposure    |             0.19|
|Female            |Multi-racial                      |Third-year student/Junior   |Psych Major    |            -0.49|
|Female            |Multi-racial                      |Third-year student/Junior   |Some Exposure  |             0.33|
|Female            |Native Hawaiian/Pacific Islander  |First-year student/Freshman |No Exposure    |             0.19|
|Female            |Native Hawaiian/Pacific Islander  |Third-year student/Junior   |High Exposure  |            -0.33|
|Female            |Prefer not to say                 |First-year student/Freshman |No Exposure    |            -0.17|
|Female            |Prefer not to say                 |First-year student/Freshman |Some Exposure  |             0.86|
|Female            |Prefer not to say                 |Fourth-year student/Senior  |Psych Major    |             0.14|
|Female            |Prefer not to say                 |Second-year/Sophomore       |Psych Major    |             0.47|
|Female            |Prefer not to say                 |Third-year student/Junior   |High Exposure  |            -0.63|
|Female            |Prefer not to say                 |Third-year student/Junior   |Psych Major    |            -0.37|
|Female            |Some other race                   |Fifth-year or beyond        |Psych Major    |            -0.30|
|Female            |Some other race                   |First-year student/Freshman |No Exposure    |             0.39|
|Female            |Some other race                   |First-year student/Freshman |Psych Major    |            -0.82|
|Female            |Some other race                   |First-year student/Freshman |Some Exposure  |             0.70|
|Female            |Some other race                   |Fourth-year student/Senior  |High Exposure  |             0.04|
|Female            |Some other race                   |Fourth-year student/Senior  |Psych Major    |             0.17|
|Female            |Some other race                   |Fourth-year student/Senior  |Some Exposure  |             0.56|
|Female            |Some other race                   |Second-year/Sophomore       |Neuro Major    |             0.75|
|Female            |Some other race                   |Second-year/Sophomore       |No Exposure    |             0.10|
|Female            |Some other race                   |Second-year/Sophomore       |Psych Major    |            -0.37|
|Female            |Some other race                   |Second-year/Sophomore       |Some Exposure  |            -0.18|
|Female            |Some other race                   |Third-year student/Junior   |High Exposure  |            -0.33|
|Female            |Some other race                   |Third-year student/Junior   |Psych Major    |            -0.84|
|Female            |Some other race                   |Third-year student/Junior   |Some Exposure  |            -0.68|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |High Exposure  |             0.13|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |Neuro Major    |            -0.55|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |Psych Major    |            -0.53|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |Some Exposure  |            -0.34|
|Female            |White/Caucasian/European American |First-year student/Freshman |High Exposure  |            -0.44|
|Female            |White/Caucasian/European American |First-year student/Freshman |No Exposure    |             0.41|
|Female            |White/Caucasian/European American |First-year student/Freshman |Psych Major    |            -0.04|
|Female            |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |            -0.06|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |            -0.31|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |No Exposure    |            -0.82|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |Psych Major    |            -0.34|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |            -0.10|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |High Exposure  |             0.01|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |Neuro Major    |            -0.51|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |No Exposure    |            -0.04|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |            -0.39|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |Some Exposure  |            -0.04|
|Female            |White/Caucasian/European American |Third-year student/Junior   |High Exposure  |            -0.35|
|Female            |White/Caucasian/European American |Third-year student/Junior   |Neuro Major    |            -0.73|
|Female            |White/Caucasian/European American |Third-year student/Junior   |No Exposure    |             0.28|
|Female            |White/Caucasian/European American |Third-year student/Junior   |Psych Major    |            -0.43|
|Female            |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |             0.07|
|Male              |Asian/Asian American              |First-year student/Freshman |No Exposure    |             0.41|
|Male              |Asian/Asian American              |First-year student/Freshman |Some Exposure  |            -0.59|
|Male              |Asian/Asian American              |Second-year/Sophomore       |High Exposure  |            -0.69|
|Male              |Asian/Asian American              |Second-year/Sophomore       |No Exposure    |             0.48|
|Male              |Asian/Asian American              |Second-year/Sophomore       |Some Exposure  |            -0.04|
|Male              |Asian/Asian American              |Third-year student/Junior   |High Exposure  |            -0.34|
|Male              |Asian/Asian American              |Third-year student/Junior   |Some Exposure  |            -0.38|
|Male              |Black/African American            |Fifth-year or beyond        |Psych Major    |             0.00|
|Male              |Black/African American            |First-year student/Freshman |No Exposure    |            -0.03|
|Male              |Black/African American            |First-year student/Freshman |Some Exposure  |             0.29|
|Male              |Black/African American            |Fourth-year student/Senior  |High Exposure  |             0.55|
|Male              |Black/African American            |Fourth-year student/Senior  |Psych Major    |            -0.82|
|Male              |Black/African American            |Fourth-year student/Senior  |Some Exposure  |            -0.23|
|Male              |Black/African American            |Second-year/Sophomore       |No Exposure    |            -0.23|
|Male              |Black/African American            |Second-year/Sophomore       |Some Exposure  |             0.67|
|Male              |Multi-racial                      |First-year student/Freshman |High Exposure  |            -1.33|
|Male              |Multi-racial                      |First-year student/Freshman |Psych Major    |             0.08|
|Male              |Multi-racial                      |First-year student/Freshman |Some Exposure  |            -0.53|
|Male              |Multi-racial                      |Fourth-year student/Senior  |Psych Major    |            -0.42|
|Male              |Multi-racial                      |Fourth-year student/Senior  |Some Exposure  |             0.25|
|Male              |Multi-racial                      |Second-year/Sophomore       |No Exposure    |            -1.24|
|Male              |Multi-racial                      |Second-year/Sophomore       |Psych Major    |            -0.55|
|Male              |Multi-racial                      |Second-year/Sophomore       |Some Exposure  |            -0.41|
|Male              |Multi-racial                      |Third-year student/Junior   |High Exposure  |            -0.15|
|Male              |Multi-racial                      |Third-year student/Junior   |Psych Major    |             0.55|
|Male              |Some other race                   |First-year student/Freshman |No Exposure    |             0.26|
|Male              |Some other race                   |First-year student/Freshman |Some Exposure  |            -0.52|
|Male              |Some other race                   |Fourth-year student/Senior  |Psych Major    |            -0.07|
|Male              |Some other race                   |Fourth-year student/Senior  |Some Exposure  |             0.05|
|Male              |Some other race                   |Third-year student/Junior   |High Exposure  |             1.00|
|Male              |Some other race                   |Third-year student/Junior   |No Exposure    |            -0.44|
|Male              |Some other race                   |Third-year student/Junior   |Psych Major    |            -0.30|
|Male              |White/Caucasian/European American |Fifth-year or beyond        |Psych Major    |            -1.36|
|Male              |White/Caucasian/European American |Fifth-year or beyond        |Some Exposure  |            -0.47|
|Male              |White/Caucasian/European American |First-year student/Freshman |High Exposure  |            -0.43|
|Male              |White/Caucasian/European American |First-year student/Freshman |No Exposure    |             0.12|
|Male              |White/Caucasian/European American |First-year student/Freshman |Psych Major    |            -1.22|
|Male              |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |            -0.35|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |            -0.52|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |Neuro Major    |            -0.60|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |Psych Major    |            -0.67|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |            -0.01|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |High Exposure  |            -0.32|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |Neuro Major    |            -1.22|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |No Exposure    |             0.89|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |            -0.12|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |Some Exposure  |            -0.49|
|Male              |White/Caucasian/European American |Third-year student/Junior   |High Exposure  |            -0.66|
|Male              |White/Caucasian/European American |Third-year student/Junior   |Psych Major    |            -0.16|
|Male              |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |            -0.48|
|Male              |White/Caucasian/European American |NA                          |No Exposure    |            -0.25|
|Non-binary        |Native Hawaiian/Pacific Islander  |First-year student/Freshman |No Exposure    |            -0.59|
|Non-binary        |Prefer not to say                 |Second-year/Sophomore       |Some Exposure  |            -0.70|
|Non-binary        |White/Caucasian/European American |Fifth-year or beyond        |Psych Major    |            -0.40|
|Non-binary        |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |            -0.63|
|Non-binary        |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |            -0.52|
|Non-binary        |White/Caucasian/European American |Fourth-year student/Senior  |Psych Major    |            -0.55|
|Non-binary        |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |            -0.85|
|Non-binary        |White/Caucasian/European American |Second-year/Sophomore       |No Exposure    |            -0.58|
|Non-binary        |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |            -0.81|
|Non-binary        |White/Caucasian/European American |Second-year/Sophomore       |Some Exposure  |            -0.48|
|Non-binary        |White/Caucasian/European American |Third-year student/Junior   |High Exposure  |            -0.75|
|Non-binary        |White/Caucasian/European American |Third-year student/Junior   |Psych Major    |            -0.69|
|Non-binary        |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |            -0.77|
|Other             |Asian/Asian American              |First-year student/Freshman |Psych Major    |            -0.75|
|Other             |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |            -0.43|
|Other             |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |            -1.28|
|Prefer not to say |Asian/Asian American              |Fourth-year student/Senior  |Some Exposure  |            -0.02|
|Prefer not to say |Multi-racial                      |Fourth-year student/Senior  |Psych Major    |            -0.71|
|Prefer not to say |Prefer not to say                 |Third-year student/Junior   |Some Exposure  |            -0.22|
|Prefer not to say |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |            -0.67|
|Prefer not to say |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |            -0.63|
|Prefer not to say |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |            -1.04|
|Prefer not to say |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |            -0.38|
|NA                |NA                                |NA                          |No Exposure    |            -0.25|

```
## 
## ### ANOVA: Endorsement by Gender 
##              Df Sum Sq Mean Sq F value   Pr(>F)    
## Gender        4   10.5  2.6303   7.272 9.18e-06 ***
## Residuals   897  324.5  0.3617                     
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 4 observations deleted due to missingness
## 
## ### ANOVA: Endorsement by Race 
##              Df Sum Sq Mean Sq F value Pr(>F)
## Race          7    4.3  0.6077   1.643   0.12
## Residuals   894  330.7  0.3699               
## 4 observations deleted due to missingness
## 
## ### ANOVA: Endorsement by School.year 
##              Df Sum Sq Mean Sq F value  Pr(>F)   
## School.year   4    6.4  1.5934   4.343 0.00175 **
## Residuals   895  328.4  0.3669                   
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 6 observations deleted due to missingness
## 
## ### ANOVA: Endorsement by Psych_Exposure 
##                 Df Sum Sq Mean Sq F value   Pr(>F)    
## Psych_Exposure   4  20.89   5.223   14.93 8.05e-12 ***
## Residuals      898 314.09   0.350                     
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
## -2.11842 -0.39237  0.01136  0.36015  1.89077 
## 
## Coefficients:
##                                        Estimate Std. Error t value Pr(>|t|)    
## (Intercept)                             0.43211    0.36289   1.191  0.23410    
## GPA                                    -0.28384    0.03779  -7.511 1.56e-13 ***
## Num.psych.courses                      -0.07968    0.01130  -7.052 3.79e-12 ***
## GenderMale                             -0.28692    0.04953  -5.793 9.90e-09 ***
## GenderNon-binary                       -0.45560    0.11310  -4.028 6.15e-05 ***
## GenderOther                            -0.59996    0.39547  -1.517  0.12963    
## GenderPrefer not to say                -0.56107    0.21570  -2.601  0.00946 ** 
## RaceAsian/Asian American                0.49651    0.32763   1.515  0.13005    
## RaceBlack/African American              0.59599    0.33450   1.782  0.07517 .  
## RaceMulti-racial                        0.54086    0.33115   1.633  0.10279    
## RaceNative Hawaiian/Pacific Islander    0.61086    0.50880   1.201  0.23027    
## RacePrefer not to say                   0.68702    0.37336   1.840  0.06612 .  
## RaceSome other race                     0.72397    0.33509   2.161  0.03102 *  
## RaceWhite/Caucasian/European American   0.49089    0.32319   1.519  0.12918    
## School.yearFirst-year student/Freshman  0.12970    0.10811   1.200  0.23060    
## School.yearFourth-year student/Senior   0.20755    0.10760   1.929  0.05409 .  
## School.yearSecond-year/Sophomore        0.08797    0.10768   0.817  0.41420    
## School.yearThird-year student/Junior    0.09553    0.10627   0.899  0.36900    
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
## Residual standard error: 0.557 on 806 degrees of freedom
##   (82 observations deleted due to missingness)
## Multiple R-squared:  0.1659,	Adjusted R-squared:  0.1483 
## F-statistic:  9.43 on 17 and 806 DF,  p-value: < 2.2e-16
```

# Section 5 psych exposure

Table: Table X
Endorsement, Certainty, and IDK by Psychology Exposure Group

|Psych_Exposure | Endorsement_Mean| Certainty_Mean| IDK_Mean|   n|
|:--------------|----------------:|--------------:|--------:|---:|
|High Exposure  |            -0.29|           1.86|    24.23| 108|
|Neuro Major    |            -0.50|           1.96|    18.57|   9|
|No Exposure    |             0.17|           1.78|    29.05|  86|
|Psych Major    |            -0.36|           1.88|    23.25| 265|
|Some Exposure  |            -0.17|           1.79|    26.75| 438|

```
## 
## ### ANOVA: Endorsement by Psychology Exposure
```

```
##                 Df Sum Sq Mean Sq F value   Pr(>F)    
## Psych_Exposure   4  20.89   5.223   14.93 8.05e-12 ***
## Residuals      898 314.09   0.350                     
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 3 observations deleted due to missingness
```

```
## 
## ### ANOVA: Certainty by Psychology Exposure
```

```
##                 Df Sum Sq Mean Sq F value  Pr(>F)   
## Psych_Exposure   4   1.78  0.4447   4.398 0.00159 **
## Residuals      898  90.80  0.1011                   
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
##                                    diff         lwr        upr     p adj
## Neuro Major-High Exposure   -0.20736495 -0.76820290  0.3534730 0.8505420
## No Exposure-High Exposure    0.46413974  0.22975199  0.6985275 0.0000008
## Psych Major-High Exposure   -0.07066096 -0.25520380  0.1138819 0.8335111
## Some Exposure-High Exposure  0.12544315 -0.04830569  0.2991920 0.2798780
## No Exposure-Neuro Major      0.67150469  0.10486002  1.2381494 0.0108766
## Psych Major-Neuro Major      0.13670399 -0.41120533  0.6846133 0.9603560
## Some Exposure-Neuro Major    0.33280810 -0.21156055  0.8771767 0.4524825
## Psych Major-No Exposure     -0.53480070 -0.73630263 -0.3332988 0.0000000
## Some Exposure-No Exposure   -0.33869659 -0.53036200 -0.1470312 0.0000158
## Some Exposure-Psych Major    0.19610411  0.07019116  0.3220171 0.0002216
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
##                                     diff         lwr         upr     p adj
## Neuro Major-High Exposure    0.102448596 -0.19909731  0.40399451 0.8858091
## No Exposure-High Exposure   -0.072987443 -0.19901077  0.05303589 0.5086855
## Psych Major-High Exposure    0.021888857 -0.07733435  0.12111206 0.9746284
## Some Exposure-High Exposure -0.068902292 -0.16232188  0.02451730 0.2590597
## No Exposure-Neuro Major     -0.175436039 -0.48010405  0.12923197 0.5145798
## Psych Major-Neuro Major     -0.080559739 -0.37515431  0.21403483 0.9451555
## Some Exposure-Neuro Major   -0.171350888 -0.46404174  0.12133996 0.4976163
## Psych Major-No Exposure      0.094876300 -0.01346531  0.20321790 0.1179347
## Some Exposure-No Exposure    0.004085151 -0.09896765  0.10713795 0.9999689
## Some Exposure-Psych Major   -0.090791149 -0.15849081 -0.02309149 0.0024205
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
|Female            |American Indian/Alaska Native     |First-year student/Freshman |Some Exposure  |           1.86|    22.22|
|Female            |American Indian/Alaska Native     |Second-year/Sophomore       |Some Exposure  |           2.50|     0.00|
|Female            |American Indian/Alaska Native     |Third-year student/Junior   |Some Exposure  |           1.98|    27.54|
|Female            |Asian/Asian American              |Fifth-year or beyond        |High Exposure  |           1.79|    17.39|
|Female            |Asian/Asian American              |First-year student/Freshman |High Exposure  |           2.33|    15.94|
|Female            |Asian/Asian American              |First-year student/Freshman |No Exposure    |           1.73|    33.87|
|Female            |Asian/Asian American              |First-year student/Freshman |Psych Major    |           1.79|    27.54|
|Female            |Asian/Asian American              |First-year student/Freshman |Some Exposure  |           1.72|    22.83|
|Female            |Asian/Asian American              |Fourth-year student/Senior  |High Exposure  |           1.70|    37.65|
|Female            |Asian/Asian American              |Fourth-year student/Senior  |Psych Major    |           1.82|    29.71|
|Female            |Asian/Asian American              |Fourth-year student/Senior  |Some Exposure  |           1.62|    37.84|
|Female            |Asian/Asian American              |Second-year/Sophomore       |High Exposure  |           1.41|    29.73|
|Female            |Asian/Asian American              |Second-year/Sophomore       |No Exposure    |           1.82|    19.49|
|Female            |Asian/Asian American              |Second-year/Sophomore       |Psych Major    |           1.70|    23.19|
|Female            |Asian/Asian American              |Second-year/Sophomore       |Some Exposure  |           1.72|    29.47|
|Female            |Asian/Asian American              |Third-year student/Junior   |High Exposure  |           1.86|    27.54|
|Female            |Asian/Asian American              |Third-year student/Junior   |Neuro Major    |           1.64|    18.12|
|Female            |Asian/Asian American              |Third-year student/Junior   |Psych Major    |           1.73|    25.78|
|Female            |Asian/Asian American              |Third-year student/Junior   |Some Exposure  |           1.74|    16.67|
|Female            |Black/African American            |Fifth-year or beyond        |Psych Major    |           1.43|    33.33|
|Female            |Black/African American            |Fifth-year or beyond        |Some Exposure  |           1.86|    30.00|
|Female            |Black/African American            |First-year student/Freshman |No Exposure    |           1.73|    28.99|
|Female            |Black/African American            |First-year student/Freshman |Some Exposure  |           1.79|    30.14|
|Female            |Black/African American            |Fourth-year student/Senior  |High Exposure  |           2.30|    32.61|
|Female            |Black/African American            |Fourth-year student/Senior  |Psych Major    |           1.75|    36.25|
|Female            |Black/African American            |Second-year/Sophomore       |High Exposure  |           1.64|    16.86|
|Female            |Black/African American            |Second-year/Sophomore       |No Exposure    |           1.82|     8.99|
|Female            |Black/African American            |Second-year/Sophomore       |Psych Major    |           1.60|    35.05|
|Female            |Black/African American            |Third-year student/Junior   |High Exposure  |           2.11|     8.70|
|Female            |Black/African American            |Third-year student/Junior   |Psych Major    |           1.77|    21.05|
|Female            |Black/African American            |Third-year student/Junior   |Some Exposure  |           1.93|    26.20|
|Female            |Multi-racial                      |Fifth-year or beyond        |High Exposure  |           2.78|    33.33|
|Female            |Multi-racial                      |Fifth-year or beyond        |Psych Major    |           2.02|    11.59|
|Female            |Multi-racial                      |First-year student/Freshman |No Exposure    |           1.59|    33.79|
|Female            |Multi-racial                      |First-year student/Freshman |Psych Major    |           1.64|    21.38|
|Female            |Multi-racial                      |First-year student/Freshman |Some Exposure  |           1.83|    27.05|
|Female            |Multi-racial                      |Fourth-year student/Senior  |High Exposure  |           2.47|    26.81|
|Female            |Multi-racial                      |Fourth-year student/Senior  |Psych Major    |           1.83|    23.48|
|Female            |Multi-racial                      |Fourth-year student/Senior  |Some Exposure  |           1.66|    24.43|
|Female            |Multi-racial                      |Second-year/Sophomore       |High Exposure  |           2.17|    21.74|
|Female            |Multi-racial                      |Second-year/Sophomore       |No Exposure    |           1.80|    20.29|
|Female            |Multi-racial                      |Second-year/Sophomore       |Psych Major    |           2.05|    30.43|
|Female            |Multi-racial                      |Second-year/Sophomore       |Some Exposure  |           2.02|    14.75|
|Female            |Multi-racial                      |Third-year student/Junior   |No Exposure    |           1.48|    30.43|
|Female            |Multi-racial                      |Third-year student/Junior   |Psych Major    |           1.86|    20.46|
|Female            |Multi-racial                      |Third-year student/Junior   |Some Exposure  |           1.63|    51.59|
|Female            |Native Hawaiian/Pacific Islander  |First-year student/Freshman |No Exposure    |           1.43|    31.88|
|Female            |Native Hawaiian/Pacific Islander  |Third-year student/Junior   |High Exposure  |           2.02|    34.78|
|Female            |Prefer not to say                 |First-year student/Freshman |No Exposure    |           2.00|     0.00|
|Female            |Prefer not to say                 |First-year student/Freshman |Some Exposure  |           2.04|    26.09|
|Female            |Prefer not to say                 |Fourth-year student/Senior  |Psych Major    |           1.79|    19.57|
|Female            |Prefer not to say                 |Second-year/Sophomore       |Psych Major    |           1.87|    13.04|
|Female            |Prefer not to say                 |Third-year student/Junior   |High Exposure  |           1.83|    24.64|
|Female            |Prefer not to say                 |Third-year student/Junior   |Psych Major    |           2.12|    26.81|
|Female            |Some other race                   |Fifth-year or beyond        |Psych Major    |           1.51|    23.19|
|Female            |Some other race                   |First-year student/Freshman |No Exposure    |           1.69|    28.80|
|Female            |Some other race                   |First-year student/Freshman |Psych Major    |           2.01|    13.04|
|Female            |Some other race                   |First-year student/Freshman |Some Exposure  |           1.72|    37.25|
|Female            |Some other race                   |Fourth-year student/Senior  |High Exposure  |           1.88|    35.87|
|Female            |Some other race                   |Fourth-year student/Senior  |Psych Major    |           2.02|    19.63|
|Female            |Some other race                   |Fourth-year student/Senior  |Some Exposure  |           1.84|    27.54|
|Female            |Some other race                   |Second-year/Sophomore       |Neuro Major    |           1.75|    20.00|
|Female            |Some other race                   |Second-year/Sophomore       |No Exposure    |           1.83|    15.94|
|Female            |Some other race                   |Second-year/Sophomore       |Psych Major    |           2.20|    13.04|
|Female            |Some other race                   |Second-year/Sophomore       |Some Exposure  |           1.82|    31.01|
|Female            |Some other race                   |Third-year student/Junior   |High Exposure  |           1.85|    39.86|
|Female            |Some other race                   |Third-year student/Junior   |Psych Major    |           2.11|    13.05|
|Female            |Some other race                   |Third-year student/Junior   |Some Exposure  |           2.07|    14.49|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |High Exposure  |           1.83|    25.39|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |Neuro Major    |           1.98|    23.19|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |Psych Major    |           2.12|    26.63|
|Female            |White/Caucasian/European American |Fifth-year or beyond        |Some Exposure  |           1.83|    20.85|
|Female            |White/Caucasian/European American |First-year student/Freshman |High Exposure  |           1.96|    21.91|
|Female            |White/Caucasian/European American |First-year student/Freshman |No Exposure    |           1.65|    30.86|
|Female            |White/Caucasian/European American |First-year student/Freshman |Psych Major    |           1.84|    22.38|
|Female            |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |           1.72|    27.24|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |           1.88|    17.83|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |No Exposure    |           2.02|    37.32|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |Psych Major    |           1.86|    20.42|
|Female            |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |           1.71|    26.87|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |High Exposure  |           1.91|    20.68|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |Neuro Major    |           2.09|    17.39|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |No Exposure    |           1.96|    18.60|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |           1.85|    25.94|
|Female            |White/Caucasian/European American |Second-year/Sophomore       |Some Exposure  |           1.75|    22.30|
|Female            |White/Caucasian/European American |Third-year student/Junior   |High Exposure  |           1.85|    20.38|
|Female            |White/Caucasian/European American |Third-year student/Junior   |Neuro Major    |           1.81|    24.31|
|Female            |White/Caucasian/European American |Third-year student/Junior   |No Exposure    |           2.10|    35.13|
|Female            |White/Caucasian/European American |Third-year student/Junior   |Psych Major    |           1.93|    22.45|
|Female            |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |           1.83|    26.14|
|Male              |Asian/Asian American              |First-year student/Freshman |No Exposure    |           1.97|    21.13|
|Male              |Asian/Asian American              |First-year student/Freshman |Some Exposure  |           1.61|    32.00|
|Male              |Asian/Asian American              |Second-year/Sophomore       |High Exposure  |           1.93|    11.59|
|Male              |Asian/Asian American              |Second-year/Sophomore       |No Exposure    |           1.65|    70.29|
|Male              |Asian/Asian American              |Second-year/Sophomore       |Some Exposure  |           1.65|    35.82|
|Male              |Asian/Asian American              |Third-year student/Junior   |High Exposure  |           2.13|    26.09|
|Male              |Asian/Asian American              |Third-year student/Junior   |Some Exposure  |           1.45|    39.12|
|Male              |Black/African American            |Fifth-year or beyond        |Psych Major    |           1.55|    18.37|
|Male              |Black/African American            |First-year student/Freshman |No Exposure    |           2.06|     7.25|
|Male              |Black/African American            |First-year student/Freshman |Some Exposure  |           1.55|    37.26|
|Male              |Black/African American            |Fourth-year student/Senior  |High Exposure  |           1.35|    20.29|
|Male              |Black/African American            |Fourth-year student/Senior  |Psych Major    |           1.71|    28.99|
|Male              |Black/African American            |Fourth-year student/Senior  |Some Exposure  |           1.56|    43.48|
|Male              |Black/African American            |Second-year/Sophomore       |No Exposure    |           2.47|    23.19|
|Male              |Black/African American            |Second-year/Sophomore       |Some Exposure  |           1.79|    37.68|
|Male              |Multi-racial                      |First-year student/Freshman |High Exposure  |           1.67|    40.00|
|Male              |Multi-racial                      |First-year student/Freshman |Psych Major    |           1.80|    28.99|
|Male              |Multi-racial                      |First-year student/Freshman |Some Exposure  |           1.84|    40.58|
|Male              |Multi-racial                      |Fourth-year student/Senior  |Psych Major    |           1.80|    20.22|
|Male              |Multi-racial                      |Fourth-year student/Senior  |Some Exposure  |           1.83|    24.64|
|Male              |Multi-racial                      |Second-year/Sophomore       |No Exposure    |           2.00|    28.81|
|Male              |Multi-racial                      |Second-year/Sophomore       |Psych Major    |           2.00|    31.88|
|Male              |Multi-racial                      |Second-year/Sophomore       |Some Exposure  |           1.74|    36.96|
|Male              |Multi-racial                      |Third-year student/Junior   |High Exposure  |           1.96|    21.74|
|Male              |Multi-racial                      |Third-year student/Junior   |Psych Major    |           1.57|    23.19|
|Male              |Some other race                   |First-year student/Freshman |No Exposure    |           1.92|    23.19|
|Male              |Some other race                   |First-year student/Freshman |Some Exposure  |           1.93|    29.50|
|Male              |Some other race                   |Fourth-year student/Senior  |Psych Major    |           1.67|    11.59|
|Male              |Some other race                   |Fourth-year student/Senior  |Some Exposure  |           2.05|    20.29|
|Male              |Some other race                   |Third-year student/Junior   |High Exposure  |           1.00|    94.20|
|Male              |Some other race                   |Third-year student/Junior   |No Exposure    |           2.00|    10.00|
|Male              |Some other race                   |Third-year student/Junior   |Psych Major    |           1.57|    31.88|
|Male              |White/Caucasian/European American |Fifth-year or beyond        |Psych Major    |           2.13|    28.26|
|Male              |White/Caucasian/European American |Fifth-year or beyond        |Some Exposure  |           2.02|    26.33|
|Male              |White/Caucasian/European American |First-year student/Freshman |High Exposure  |           1.49|    31.88|
|Male              |White/Caucasian/European American |First-year student/Freshman |No Exposure    |           1.64|    38.95|
|Male              |White/Caucasian/European American |First-year student/Freshman |Psych Major    |           2.21|     6.28|
|Male              |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |           1.91|    26.15|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |           1.67|    27.17|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |Neuro Major    |           2.23|     5.80|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |Psych Major    |           1.95|    18.63|
|Male              |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |           1.87|    27.77|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |High Exposure  |           1.79|    18.84|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |Neuro Major    |           2.71|    15.94|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |No Exposure    |           1.97|    22.50|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |           1.92|    27.54|
|Male              |White/Caucasian/European American |Second-year/Sophomore       |Some Exposure  |           1.95|    26.99|
|Male              |White/Caucasian/European American |Third-year student/Junior   |High Exposure  |           1.88|    17.39|
|Male              |White/Caucasian/European American |Third-year student/Junior   |Psych Major    |           1.54|    28.99|
|Male              |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |           1.89|    24.71|
|Male              |White/Caucasian/European American |NA                          |No Exposure    |           1.59|    47.83|
|Non-binary        |Native Hawaiian/Pacific Islander  |First-year student/Freshman |No Exposure    |           1.80|    11.59|
|Non-binary        |Prefer not to say                 |Second-year/Sophomore       |Some Exposure  |           1.91|    23.19|
|Non-binary        |White/Caucasian/European American |Fifth-year or beyond        |Psych Major    |           2.15|    16.67|
|Non-binary        |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |           1.86|    18.84|
|Non-binary        |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |           1.55|    52.17|
|Non-binary        |White/Caucasian/European American |Fourth-year student/Senior  |Psych Major    |           1.89|    23.19|
|Non-binary        |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |           1.79|    20.77|
|Non-binary        |White/Caucasian/European American |Second-year/Sophomore       |No Exposure    |           2.16|    17.39|
|Non-binary        |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |           2.04|    31.88|
|Non-binary        |White/Caucasian/European American |Second-year/Sophomore       |Some Exposure  |           1.81|    18.84|
|Non-binary        |White/Caucasian/European American |Third-year student/Junior   |High Exposure  |           1.84|    36.23|
|Non-binary        |White/Caucasian/European American |Third-year student/Junior   |Psych Major    |           1.97|    17.87|
|Non-binary        |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |           1.85|    24.20|
|Other             |Asian/Asian American              |First-year student/Freshman |Psych Major    |           2.08|    47.83|
|Other             |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |           1.65|    21.74|
|Other             |White/Caucasian/European American |Second-year/Sophomore       |Psych Major    |           2.55|    13.04|
|Prefer not to say |Asian/Asian American              |Fourth-year student/Senior  |Some Exposure  |           2.06|    23.19|
|Prefer not to say |Multi-racial                      |Fourth-year student/Senior  |Psych Major    |           1.98|    40.58|
|Prefer not to say |Prefer not to say                 |Third-year student/Junior   |Some Exposure  |           1.39|    40.58|
|Prefer not to say |White/Caucasian/European American |First-year student/Freshman |Some Exposure  |           2.63|    13.04|
|Prefer not to say |White/Caucasian/European American |Fourth-year student/Senior  |High Exposure  |           1.71|    14.49|
|Prefer not to say |White/Caucasian/European American |Fourth-year student/Senior  |Some Exposure  |           2.07|    21.74|
|Prefer not to say |White/Caucasian/European American |Third-year student/Junior   |Some Exposure  |           2.23|    23.19|
|NA                |NA                                |NA                          |No Exposure    |           1.35|    26.09|

```
## 
## ### ANOVA: Certainty by Gender 
##              Df Sum Sq Mean Sq F value Pr(>F)
## Gender        4   0.74  0.1859    1.82  0.123
## Residuals   897  91.61  0.1021               
## 4 observations deleted due to missingness
## 
## ### ANOVA: Certainty by Race 
##              Df Sum Sq Mean Sq F value Pr(>F)  
## Race          7   1.68  0.2396   2.362 0.0215 *
## Residuals   894  90.68  0.1014                 
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 4 observations deleted due to missingness
## 
## ### ANOVA: Certainty by School.year 
##              Df Sum Sq Mean Sq F value  Pr(>F)   
## School.year   4   1.62  0.4040   3.993 0.00323 **
## Residuals   895  90.55  0.1012                   
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 6 observations deleted due to missingness
## 
## ### ANOVA: Certainty by Psych_Exposure 
##                 Df Sum Sq Mean Sq F value  Pr(>F)   
## Psych_Exposure   4   1.78  0.4447   4.398 0.00159 **
## Residuals      898  90.80  0.1011                   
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
|High Exposure  |            -0.29|           1.86|    24.23| 108|
|Neuro Major    |            -0.50|           1.96|    18.57|   9|
|No Exposure    |             0.17|           1.78|    29.05|  86|
|Psych Major    |            -0.36|           1.88|    23.25| 265|
|Some Exposure  |            -0.17|           1.79|    26.75| 438|

```
## 
## ### ANOVA: Endorsement by Psychology Exposure
```

```
##                 Df Sum Sq Mean Sq F value   Pr(>F)    
## Psych_Exposure   4  20.89   5.223   14.93 8.05e-12 ***
## Residuals      898 314.09   0.350                     
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 3 observations deleted due to missingness
```

```
## 
## ### ANOVA: Certainty by Psychology Exposure
```

```
##                 Df Sum Sq Mean Sq F value  Pr(>F)   
## Psych_Exposure   4   1.78  0.4447   4.398 0.00159 **
## Residuals      898  90.80  0.1011                   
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
##                                    diff         lwr        upr     p adj
## Neuro Major-High Exposure   -0.20736495 -0.76820290  0.3534730 0.8505420
## No Exposure-High Exposure    0.46413974  0.22975199  0.6985275 0.0000008
## Psych Major-High Exposure   -0.07066096 -0.25520380  0.1138819 0.8335111
## Some Exposure-High Exposure  0.12544315 -0.04830569  0.2991920 0.2798780
## No Exposure-Neuro Major      0.67150469  0.10486002  1.2381494 0.0108766
## Psych Major-Neuro Major      0.13670399 -0.41120533  0.6846133 0.9603560
## Some Exposure-Neuro Major    0.33280810 -0.21156055  0.8771767 0.4524825
## Psych Major-No Exposure     -0.53480070 -0.73630263 -0.3332988 0.0000000
## Some Exposure-No Exposure   -0.33869659 -0.53036200 -0.1470312 0.0000158
## Some Exposure-Psych Major    0.19610411  0.07019116  0.3220171 0.0002216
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
##                                     diff         lwr         upr     p adj
## Neuro Major-High Exposure    0.102448596 -0.19909731  0.40399451 0.8858091
## No Exposure-High Exposure   -0.072987443 -0.19901077  0.05303589 0.5086855
## Psych Major-High Exposure    0.021888857 -0.07733435  0.12111206 0.9746284
## Some Exposure-High Exposure -0.068902292 -0.16232188  0.02451730 0.2590597
## No Exposure-Neuro Major     -0.175436039 -0.48010405  0.12923197 0.5145798
## Psych Major-Neuro Major     -0.080559739 -0.37515431  0.21403483 0.9451555
## Some Exposure-Neuro Major   -0.171350888 -0.46404174  0.12133996 0.4976163
## Psych Major-No Exposure      0.094876300 -0.01346531  0.20321790 0.1179347
## Some Exposure-No Exposure    0.004085151 -0.09896765  0.10713795 0.9999689
## Some Exposure-Psych Major   -0.090791149 -0.15849081 -0.02309149 0.0024205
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
##                                    diff        lwr          upr     p adj
## Male-Female                  -0.1492435 -0.2828068 -0.015680182 0.0196396
## Non-binary-Female            -0.4698623 -0.7816905 -0.158034038 0.0004001
## Other-Female                 -0.6622471 -1.6134794  0.288985124 0.3164229
## Prefer not to say-Female     -0.3644766 -0.9890604  0.260107191 0.5009292
## Non-binary-Male              -0.3206188 -0.6476859  0.006448385 0.0578194
## Other-Male                   -0.5130036 -1.4693398  0.443332535 0.5847826
## Prefer not to say-Male       -0.2152331 -0.8475630  0.417096703 0.8851131
## Other-Non-binary             -0.1923849 -1.1893686  0.804598862 0.9845542
## Prefer not to say-Non-binary  0.1053856 -0.5868850  0.797656324 0.9937205
## Prefer not to say-Other       0.2977705 -0.8366212  1.432162267 0.9525082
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
##                                     diff         lwr       upr     p adj
## Male-Female                   0.03620975 -0.03476191 0.1071814 0.6313403
## Non-binary-Female             0.06376691 -0.10192954 0.2294634 0.8309156
## Other-Female                  0.28067664 -0.22478054 0.7861338 0.5511044
## Prefer not to say-Female      0.19658439 -0.13530130 0.5284701 0.4855136
## Non-binary-Male               0.02755716 -0.14623682 0.2013511 0.9926591
## Other-Male                    0.24446689 -0.26370236 0.7526361 0.6819869
## Prefer not to say-Male        0.16037464 -0.17562706 0.4963763 0.6884183
## Other-Non-binary              0.21690973 -0.31285845 0.7466779 0.7964647
## Prefer not to say-Non-binary  0.13281748 -0.23503505 0.5006700 0.8612650
## Prefer not to say-Other      -0.08409225 -0.68687507 0.5186906 0.9955139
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
## Asian/Asian American-American Indian/Alaska Native                  0.394923718
## Black/African American-American Indian/Alaska Native                0.555780332
## Multi-racial-American Indian/Alaska Native                          0.396196458
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native      0.367425936
## Prefer not to say-American Indian/Alaska Native                     0.526358313
## Some other race-American Indian/Alaska Native                       0.617339679
## White/Caucasian/European American-American Indian/Alaska Native     0.375892162
## Black/African American-Asian/Asian American                         0.160856614
## Multi-racial-Asian/Asian American                                   0.001272740
## Native Hawaiian/Pacific Islander-Asian/Asian American              -0.027497782
## Prefer not to say-Asian/Asian American                              0.131434595
## Some other race-Asian/Asian American                                0.222415961
## White/Caucasian/European American-Asian/Asian American             -0.019031556
## Multi-racial-Black/African American                                -0.159583874
## Native Hawaiian/Pacific Islander-Black/African American            -0.188354396
## Prefer not to say-Black/African American                           -0.029422019
## Some other race-Black/African American                              0.061559347
## White/Caucasian/European American-Black/African American           -0.179888170
## Native Hawaiian/Pacific Islander-Multi-racial                      -0.028770522
## Prefer not to say-Multi-racial                                      0.130161855
## Some other race-Multi-racial                                        0.221143221
## White/Caucasian/European American-Multi-racial                     -0.020304296
## Prefer not to say-Native Hawaiian/Pacific Islander                  0.158932377
## Some other race-Native Hawaiian/Pacific Islander                    0.249913743
## White/Caucasian/European American-Native Hawaiian/Pacific Islander  0.008466226
## Some other race-Prefer not to say                                   0.090981366
## White/Caucasian/European American-Prefer not to say                -0.150466151
## White/Caucasian/European American-Some other race                  -0.241447517
##                                                                           lwr
## Asian/Asian American-American Indian/Alaska Native                 -0.6873530
## Black/African American-American Indian/Alaska Native               -0.5426106
## Multi-racial-American Indian/Alaska Native                         -0.6957609
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     -1.1413300
## Prefer not to say-American Indian/Alaska Native                    -0.6900396
## Some other race-American Indian/Alaska Native                      -0.4861002
## White/Caucasian/European American-American Indian/Alaska Native    -0.6935086
## Black/African American-Asian/Asian American                        -0.1576414
## Multi-racial-Asian/Asian American                                  -0.2942765
## Native Hawaiian/Pacific Islander-Asian/Asian American              -1.1097745
## Prefer not to say-Asian/Asian American                             -0.4806131
## Some other race-Asian/Asian American                               -0.1130807
## White/Caucasian/European American-Asian/Asian American             -0.2154913
## Multi-racial-Black/African American                                -0.5095682
## Native Hawaiian/Pacific Islander-Black/African American            -1.2867453
## Prefer not to say-Black/African American                           -0.6695330
## Some other race-Black/African American                             -0.3227552
## White/Caucasian/European American-Black/African American           -0.4514322
## Native Hawaiian/Pacific Islander-Multi-racial                      -1.1207279
## Prefer not to say-Multi-racial                                     -0.4988456
## Some other race-Multi-racial                                       -0.1443784
## White/Caucasian/European American-Multi-racial                     -0.2645265
## Prefer not to say-Native Hawaiian/Pacific Islander                 -1.0574656
## Some other race-Native Hawaiian/Pacific Islander                   -0.8535262
## White/Caucasian/European American-Native Hawaiian/Pacific Islander -1.0609346
## Some other race-Prefer not to say                                  -0.5577551
## White/Caucasian/European American-Prefer not to say                -0.7394462
## White/Caucasian/European American-Some other race                  -0.5327432
##                                                                           upr
## Asian/Asian American-American Indian/Alaska Native                 1.47720044
## Black/African American-American Indian/Alaska Native               1.65417124
## Multi-racial-American Indian/Alaska Native                         1.48815384
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     1.87618188
## Prefer not to say-American Indian/Alaska Native                    1.74275624
## Some other race-American Indian/Alaska Native                      1.72077958
## White/Caucasian/European American-American Indian/Alaska Native    1.44529295
## Black/African American-Asian/Asian American                        0.47935462
## Multi-racial-Asian/Asian American                                  0.29682193
## Native Hawaiian/Pacific Islander-Asian/Asian American              1.05477894
## Prefer not to say-Asian/Asian American                             0.74348224
## Some other race-Asian/Asian American                               0.55791263
## White/Caucasian/European American-Asian/Asian American             0.17742823
## Multi-racial-Black/African American                                0.19040043
## Native Hawaiian/Pacific Islander-Black/African American            0.91003651
## Prefer not to say-Black/African American                           0.61068892
## Some other race-Black/African American                             0.44587393
## White/Caucasian/European American-Black/African American           0.09165581
## Native Hawaiian/Pacific Islander-Multi-racial                      1.06318686
## Prefer not to say-Multi-racial                                     0.75916929
## Some other race-Multi-racial                                       0.58666483
## White/Caucasian/European American-Multi-racial                     0.22391790
## Prefer not to say-Native Hawaiian/Pacific Islander                 1.37533031
## Some other race-Native Hawaiian/Pacific Islander                   1.35335364
## White/Caucasian/European American-Native Hawaiian/Pacific Islander 1.07786702
## Some other race-Prefer not to say                                  0.73971786
## White/Caucasian/European American-Prefer not to say                0.43851388
## White/Caucasian/European American-Some other race                  0.04984815
##                                                                        p adj
## Asian/Asian American-American Indian/Alaska Native                 0.9549996
## Black/African American-American Indian/Alaska Native               0.7870523
## Multi-racial-American Indian/Alaska Native                         0.9563485
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     0.9957502
## Prefer not to say-American Indian/Alaska Native                    0.8933813
## Some other race-American Indian/Alaska Native                      0.6875228
## White/Caucasian/European American-American Indian/Alaska Native    0.9632305
## Black/African American-Asian/Asian American                        0.7886719
## Multi-racial-Asian/Asian American                                  1.0000000
## Native Hawaiian/Pacific Islander-Asian/Asian American              1.0000000
## Prefer not to say-Asian/Asian American                             0.9980788
## Some other race-Asian/Asian American                               0.4728058
## White/Caucasian/European American-Asian/Asian American             0.9999907
## Multi-racial-Black/African American                                0.8640180
## Native Hawaiian/Pacific Islander-Black/African American            0.9995557
## Prefer not to say-Black/African American                           0.9999999
## Some other race-Black/African American                             0.9997173
## White/Caucasian/European American-Black/African American           0.4737970
## Native Hawaiian/Pacific Islander-Multi-racial                      1.0000000
## Prefer not to say-Multi-racial                                     0.9984853
## Some other race-Multi-racial                                       0.5940958
## White/Caucasian/European American-Multi-racial                     0.9999967
## Prefer not to say-Native Hawaiian/Pacific Islander                 0.9999281
## Some other race-Native Hawaiian/Pacific Islander                   0.9973048
## White/Caucasian/European American-Native Hawaiian/Pacific Islander 1.0000000
## Some other race-Prefer not to say                                  0.9998840
## White/Caucasian/European American-Prefer not to say                0.9942850
## White/Caucasian/European American-Some other race                  0.1889821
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
## Asian/Asian American-American Indian/Alaska Native                 -0.387133887
## Black/African American-American Indian/Alaska Native               -0.340616862
## Multi-racial-American Indian/Alaska Native                         -0.261250024
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     -0.362036677
## Prefer not to say-American Indian/Alaska Native                    -0.225954354
## Some other race-American Indian/Alaska Native                      -0.268489388
## White/Caucasian/European American-American Indian/Alaska Native    -0.271907969
## Black/African American-Asian/Asian American                         0.046517025
## Multi-racial-Asian/Asian American                                   0.125883863
## Native Hawaiian/Pacific Islander-Asian/Asian American               0.025097210
## Prefer not to say-Asian/Asian American                              0.161179533
## Some other race-Asian/Asian American                                0.118644499
## White/Caucasian/European American-Asian/Asian American              0.115225918
## Multi-racial-Black/African American                                 0.079366838
## Native Hawaiian/Pacific Islander-Black/African American            -0.021419815
## Prefer not to say-Black/African American                            0.114662509
## Some other race-Black/African American                              0.072127474
## White/Caucasian/European American-Black/African American            0.068708893
## Native Hawaiian/Pacific Islander-Multi-racial                      -0.100786653
## Prefer not to say-Multi-racial                                      0.035295671
## Some other race-Multi-racial                                       -0.007239364
## White/Caucasian/European American-Multi-racial                     -0.010657945
## Prefer not to say-Native Hawaiian/Pacific Islander                  0.136082324
## Some other race-Native Hawaiian/Pacific Islander                    0.093547289
## White/Caucasian/European American-Native Hawaiian/Pacific Islander  0.090128708
## Some other race-Prefer not to say                                  -0.042535035
## White/Caucasian/European American-Prefer not to say                -0.045953615
## White/Caucasian/European American-Some other race                  -0.003418581
##                                                                            lwr
## Asian/Asian American-American Indian/Alaska Native                 -0.95383954
## Black/African American-American Indian/Alaska Native               -0.91576029
## Multi-racial-American Indian/Alaska Native                         -0.83302471
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     -1.15205693
## Prefer not to say-American Indian/Alaska Native                    -0.86288904
## Some other race-American Indian/Alaska Native                      -0.84627659
## White/Caucasian/European American-American Indian/Alaska Native    -0.83187148
## Black/African American-Asian/Asian American                        -0.12025606
## Multi-racial-Asian/Asian American                                  -0.02887268
## Native Hawaiian/Pacific Islander-Asian/Asian American              -0.54160845
## Prefer not to say-Asian/Asian American                             -0.15930307
## Some other race-Asian/Asian American                               -0.05702948
## White/Caucasian/European American-Asian/Asian American              0.01235493
## Multi-racial-Black/African American                                -0.10389321
## Native Hawaiian/Pacific Islander-Black/African American            -0.59656324
## Prefer not to say-Black/African American                           -0.22051470
## Some other race-Black/African American                             -0.12910872
## White/Caucasian/European American-Black/African American           -0.07347795
## Native Hawaiian/Pacific Islander-Multi-racial                      -0.67256133
## Prefer not to say-Multi-racial                                     -0.29406748
## Some other race-Multi-racial                                       -0.19863511
## White/Caucasian/European American-Multi-racial                     -0.13853845
## Prefer not to say-Native Hawaiian/Pacific Islander                 -0.50085237
## Some other race-Native Hawaiian/Pacific Islander                   -0.48423991
## White/Caucasian/European American-Native Hawaiian/Pacific Islander -0.46983481
## Some other race-Prefer not to say                                  -0.38222879
## White/Caucasian/European American-Prefer not to say                -0.35435747
## White/Caucasian/European American-Some other race                  -0.15594787
##                                                                          upr
## Asian/Asian American-American Indian/Alaska Native                 0.1795718
## Black/African American-American Indian/Alaska Native               0.2345266
## Multi-racial-American Indian/Alaska Native                         0.3105247
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     0.4279836
## Prefer not to say-American Indian/Alaska Native                    0.4109803
## Some other race-American Indian/Alaska Native                      0.3092978
## White/Caucasian/European American-American Indian/Alaska Native    0.2880555
## Black/African American-Asian/Asian American                        0.2132901
## Multi-racial-Asian/Asian American                                  0.2806404
## Native Hawaiian/Pacific Islander-Asian/Asian American              0.5918029
## Prefer not to say-Asian/Asian American                             0.4816621
## Some other race-Asian/Asian American                               0.2943185
## White/Caucasian/European American-Asian/Asian American             0.2180969
## Multi-racial-Black/African American                                0.2626269
## Native Hawaiian/Pacific Islander-Black/African American            0.5537236
## Prefer not to say-Black/African American                           0.4498397
## Some other race-Black/African American                             0.2733637
## White/Caucasian/European American-Black/African American           0.2108957
## Native Hawaiian/Pacific Islander-Multi-racial                      0.4709880
## Prefer not to say-Multi-racial                                     0.3646588
## Some other race-Multi-racial                                       0.1841564
## White/Caucasian/European American-Multi-racial                     0.1172226
## Prefer not to say-Native Hawaiian/Pacific Islander                 0.7730170
## Some other race-Native Hawaiian/Pacific Islander                   0.6713345
## White/Caucasian/European American-Native Hawaiian/Pacific Islander 0.6500922
## Some other race-Prefer not to say                                  0.2971587
## White/Caucasian/European American-Prefer not to say                0.2624502
## White/Caucasian/European American-Some other race                  0.1491107
##                                                                        p adj
## Asian/Asian American-American Indian/Alaska Native                 0.4317484
## Black/African American-American Indian/Alaska Native               0.6207718
## Multi-racial-American Indian/Alaska Native                         0.8627470
## Native Hawaiian/Pacific Islander-American Indian/Alaska Native     0.8609003
## Prefer not to say-American Indian/Alaska Native                    0.9613401
## Some other race-American Indian/Alaska Native                      0.8519337
## White/Caucasian/European American-American Indian/Alaska Native    0.8206234
## Black/African American-Asian/Asian American                        0.9902552
## Multi-racial-Asian/Asian American                                  0.2091503
## Native Hawaiian/Pacific Islander-Asian/Asian American              1.0000000
## Prefer not to say-Asian/Asian American                             0.7922744
## Some other race-Asian/Asian American                               0.4474073
## White/Caucasian/European American-Asian/Asian American             0.0159376
## Multi-racial-Black/African American                                0.8929542
## Native Hawaiian/Pacific Islander-Black/African American            1.0000000
## Prefer not to say-Black/African American                           0.9683163
## Some other race-Black/African American                             0.9591266
## White/Caucasian/European American-Black/African American           0.8243068
## Native Hawaiian/Pacific Islander-Multi-racial                      0.9994672
## Prefer not to say-Multi-racial                                     0.9999814
## Some other race-Multi-racial                                       1.0000000
## White/Caucasian/European American-Multi-racial                     0.9999967
## Prefer not to say-Native Hawaiian/Pacific Islander                 0.9981406
## Some other race-Native Hawaiian/Pacific Islander                   0.9996964
## White/Caucasian/European American-Native Hawaiian/Pacific Islander 0.9997081
## Some other race-Prefer not to say                                  0.9999461
## White/Caucasian/European American-Prefer not to say                0.9998256
## White/Caucasian/European American-Some other race                  1.0000000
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
## First-year student/Freshman-Fifth-year or beyond        0.28014438 -0.01930744
## Fourth-year student/Senior-Fifth-year or beyond         0.12494429 -0.18625456
## Second-year/Sophomore-Fifth-year or beyond              0.15720493 -0.14938319
## Third-year student/Junior-Fifth-year or beyond          0.08577982 -0.22264893
## Fourth-year student/Senior-First-year student/Freshman -0.15520009 -0.31415688
## Second-year/Sophomore-First-year student/Freshman      -0.12293944 -0.27266860
## Third-year student/Junior-First-year student/Freshman  -0.19436456 -0.34782736
## Second-year/Sophomore-Fourth-year student/Senior        0.03226064 -0.13976306
## Third-year student/Junior-Fourth-year student/Senior   -0.03916448 -0.21444757
## Third-year student/Junior-Second-year/Sophomore        -0.07142512 -0.23838536
##                                                                 upr     p adj
## First-year student/Freshman-Fifth-year or beyond        0.579596194 0.0793966
## Fourth-year student/Senior-Fifth-year or beyond         0.436143142 0.8079145
## Second-year/Sophomore-Fifth-year or beyond              0.463793064 0.6268274
## Third-year student/Junior-Fifth-year or beyond          0.394208560 0.9418231
## Fourth-year student/Senior-First-year student/Freshman  0.003756713 0.0594889
## Second-year/Sophomore-First-year student/Freshman       0.026789716 0.1644877
## Third-year student/Junior-First-year student/Freshman  -0.040901765 0.0050834
## Second-year/Sophomore-Fourth-year student/Senior        0.204284345 0.9861227
## Third-year student/Junior-Fourth-year student/Senior    0.136118618 0.9734129
## Third-year student/Junior-Second-year/Sophomore         0.095535119 0.7689367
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
##                                                                diff
## First-year student/Freshman-Fifth-year or beyond       -0.195233467
## Fourth-year student/Senior-Fifth-year or beyond        -0.143790447
## Second-year/Sophomore-Fifth-year or beyond             -0.138904083
## Third-year student/Junior-Fifth-year or beyond         -0.117475010
## Fourth-year student/Senior-First-year student/Freshman  0.051443021
## Second-year/Sophomore-First-year student/Freshman       0.056329385
## Third-year student/Junior-First-year student/Freshman   0.077758457
## Second-year/Sophomore-Fourth-year student/Senior        0.004886364
## Third-year student/Junior-Fourth-year student/Senior    0.026315437
## Third-year student/Junior-Second-year/Sophomore         0.021429073
##                                                                 lwr         upr
## First-year student/Freshman-Fifth-year or beyond       -0.352476810 -0.03799012
## Fourth-year student/Senior-Fifth-year or beyond        -0.307202203  0.01962131
## Second-year/Sophomore-Fifth-year or beyond             -0.299894731  0.02208657
## Third-year student/Junior-Fifth-year or beyond         -0.279432173  0.04448215
## Fourth-year student/Senior-First-year student/Freshman -0.032025828  0.13491187
## Second-year/Sophomore-First-year student/Freshman      -0.022293994  0.13495276
## Third-year student/Junior-First-year student/Freshman  -0.002825469  0.15834238
## Second-year/Sophomore-Fourth-year student/Senior       -0.085443968  0.09521670
## Third-year student/Junior-Fourth-year student/Senior   -0.065726415  0.11835729
## Third-year student/Junior-Second-year/Sophomore        -0.066242413  0.10910056
##                                                            p adj
## First-year student/Freshman-Fifth-year or beyond       0.0064514
## Fourth-year student/Senior-Fifth-year or beyond        0.1148145
## Second-year/Sophomore-Fifth-year or beyond             0.1278954
## Third-year student/Junior-Fifth-year or beyond         0.2752929
## Fourth-year student/Senior-First-year student/Freshman 0.4440034
## Second-year/Sophomore-First-year student/Freshman      0.2875027
## Third-year student/Junior-First-year student/Freshman  0.0645899
## Second-year/Sophomore-Fourth-year student/Senior       0.9998926
## Third-year student/Junior-Fourth-year student/Senior   0.9359756
## Third-year student/Junior-Second-year/Sophomore        0.9631733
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

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/supplementary Tukey and plots-1.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/supplementary Tukey and plots-2.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/supplementary Tukey and plots-3.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/supplementary Tukey and plots-4.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/supplementary Tukey and plots-5.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/supplementary Tukey and plots-6.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/supplementary Tukey and plots-7.png)<!-- -->

```
## Warning: Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
## Removed 3 rows containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/supplementary Tukey and plots-8.png)<!-- -->

```
## Warning: Removed 1 row containing non-finite outside the scale range
## (`stat_summary()`).
```

```
## Warning: Removed 1 row containing non-finite outside the scale range
## (`stat_summary()`).
```

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/supplementary Tukey and plots-9.png)<!-- -->

```
## Warning: Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
## Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
```

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/supplementary Tukey and plots-10.png)<!-- -->

```
## Warning: Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
## Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
```

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/supplementary Tukey and plots-11.png)<!-- -->

```
## Warning: Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
## Removed 1 row containing non-finite outside the scale range (`stat_summary()`).
```

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/supplementary Tukey and plots-12.png)<!-- -->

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

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/second supplementary-1.png)<!-- -->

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

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/myths by year or major-1.png)<!-- -->

```
## 
## [[2]]
```

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/myths by year or major-2.png)<!-- -->

```
## 
## [[3]]
```

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/myths by year or major-3.png)<!-- -->

```
## 
## [[4]]
```

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/myths by year or major-4.png)<!-- -->

```
## 
## [[5]]
```

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/myths by year or major-5.png)<!-- -->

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

![](July-Additions2--WORKING-adding-incorrect-correct-split-_files/figure-docx/developmental trend-1.png)<!-- -->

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

