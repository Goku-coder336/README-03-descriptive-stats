# README-03-descriptive-stats
portfolio-benchmark-analysis
# Portfolio & Benchmark Analysis — Descriptive Statistics & Regression

> 📈 Quantitative Methods | Individual Report | MSc Finance & Economics

---

## Project Overview

A quantitative analysis comparing an **investment portfolio allocation** against a **benchmark** using descriptive statistics, regression modelling, and rolling beta analysis. Covers return distributions, volatility characteristics, factor exposure, and temporal stability of systematic risk across a multi-year period.

---

## Key Statistics

| Metric | Portfolio Allocation | Benchmark |
|---|---|---|
| Mean Return | 3.89 | 3.46 |
| Standard Error | 0.0332 | 0.0248 |
| Median Return | 4.25 | 4.41 |
| Standard Deviation | 1.9007 | 1.4221 |
| Skewness | −0.5194 | +0.8231 |
| Kurtosis | −1.2411 | +0.4119 |

> Portfolio has higher volatility but lower mean return than the benchmark. Negative skewness indicates tail risk skewed toward losses.

---

## Analysis Components

### 1. Descriptive Statistics
- Portfolio SD (1.90) is 34% more volatile than benchmark (1.42)
- Negative kurtosis (−1.24) → platykurtic, fewer extreme returns than normal
- Negative skewness (−0.52) → left tail; benchmark has positive right tail (+0.82)

### 2. Return Time Series (2003–2008)
| Period | Observation |
|---|---|
| Pre-2003 | High early volatility |
| 2003–2006 | Sustained bull run |
| 2006 peak | Sharp reversal begins |
| 2006–2008 | Severe decline — pre-GFC stress |

### 3. OLS Regression
| Statistic | Value |
|---|---|
| R² | 0.0024 |
| Significance F | 0.0045 |
| β₁ coefficient | 0.0416 |
| Correlation (r) | 0.4957 |

> Statistically significant but near-zero R² — benchmark explains very little portfolio variance, indicating high idiosyncratic risk.

### 4. Dummy Variable Regression
| Statistic | Value |
|---|---|
| R² | 0.1074 |
| β₁ coefficient | 0.4037 |

Adding structural break dummies improves explanatory power from 0.24% to 10.74% — confirming regime-dependent return behaviour.

### 5. Rolling Beta
- Beta is time-varying across market regimes
- Pre-crisis (2003–2006) shows different factor exposure than stress period (2007–2008)
- High beta periods coincide with elevated market stress

---

## Skills Demonstrated

`Descriptive Statistics` `OLS Regression` `Dummy Variable Regression` `Rolling Beta`
`Time Series Analysis` `Skewness & Kurtosis` `Regime Analysis` `Python` `pandas` `statsmodels`

---

## Academic Context

**Module:** Quantitative Methods
**Degree:** MSc Finance & Economics
**Year:** 2024–2025
