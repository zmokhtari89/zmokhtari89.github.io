+++
title = "Menstrual Cycle Length Forecasting"
description = "Forecasting a woman's next menstrual cycle from her earlier ones."
date = 2026-12-22
weight = 9

[extra]
thumbnail = "demo.mp4"
tags = ["Python", "Empirical Bayes", "Forecasting", "Cross-Validation", "Women's Health"]
+++

## Problem

How well can a woman's next menstrual cycle length be forecast from her earlier cycles, also when she has logged only one? I test this on a public data set from Marquette University: 1649 cycles from 159 women, 12 cycles each on average (median).

## Approach

The forecast is a blend of her own average cycle and the average of all users (**empirical Bayes**):

$$\text{forecast} = w \cdot \text{her average} + (1 - w) \cdot \text{population average}, \qquad w = \frac{n}{n + n_0}$$

Here $n$ is her number of logged cycles, and $n_0$ is estimated from the data. It is about 1 in this data set: one woman's cycles vary about as much as the typical lengths differ between women. So one of her own cycles already counts as much as the population average. Unusual cycles are not deleted but get a lower weight, because long cycles tend to come back in the same women. Each forecast comes with an 80% range.

I compare it with a moving average and with the population average alone, in a repeated 5-fold cross-validation where each woman is forecast by models fitted without her.

## Results

Mean absolute error in days:

| | all | regular users | irregular users |
|---|---|---|---|
| population average | 2.96 | 2.60 | 3.64 |
| moving average | 2.19 | 1.69 | 3.15 |
| **empirical Bayes** | **2.13** | **1.59** | **3.14** |
| all her other cycles | 2.04 | 1.51 | 3.06 |

The last row is a forecast that knows all her other cycles, including later ones. Empirical Bayes is only 0.1 days behind it, so cycle lengths alone leave little room to improve. Further gains need other data, such as the day of ovulation.

![Two example users: logged cycles, forecasts and the 80% range](learning.png)

*Two example users. For the regular user, the forecast moves quickly to her own cycles and the range narrows. For the irregular user, the range stays wide and half of her cycles fall outside it.*

Over all users, the 80% range holds 82% of the next cycles: 88% for regular and 71% for irregular users. The women took part in a study of natural family planning, so the numbers describe this group, not women in general.

## Data

R. J. Fehring, *Menstrual Cycle Data*, Marquette University (2012). [epublications.marquette.edu/data_nfp/7](https://epublications.marquette.edu/data_nfp/7), licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).

## Code

Full source, notebooks and setup instructions: [github.com/zmokhtari89/cycle_length_forecasting](https://github.com/zmokhtari89/cycle_length_forecasting)
