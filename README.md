# Hybrid Credit Risk Modeling & Corporate Bankruptcy Prediction

### The Incremental Predictive Value of Accounting, Market-Based, and Structural Credit Risk Indicators

**Researcher:** Hyemin Park  
**Research Period:** August 2026 – Present  
**Status:** Research in Progress  
**Research Areas:** Credit Risk, Quantitative Finance, Financial Econometrics, Machine Learning  
**Target Deliverable:** Reproducible Empirical Analysis and Working Paper

---

## Project Overview

This independent research project investigates whether market-based and structural credit risk indicators provide incremental predictive value beyond accounting fundamentals in forecasting corporate bankruptcy.

The research originated from an exploratory machine-learning study using corporate bankruptcy data from Taiwan, focusing on class imbalance, financial feature engineering, and decision threshold selection.

Building on the methodological limitations identified during the initial experiments, the project has evolved into a more rigorous empirical investigation of U.S. corporate bankruptcy, integrating historical accounting information, market-based indicators, and Merton's Distance to Default under point-in-time data constraints.

The primary objective is not simply to maximize predictive accuracy, but to evaluate the incremental information content of different financial risk indicators and their implications for downside risk assessment.

---

## 1. Research Motivation

Investment decisions in private equity, asset management, and credit markets require an understanding of both potential returns and downside exposure.

Corporate financial statements provide information about profitability, liquidity, leverage, and financial condition. However, accounting information is released periodically and may not immediately reflect changes in market expectations.

Market-based indicators, including equity returns, volatility, and market capitalization, may provide complementary information about a firm's financial condition.

Structural credit risk models offer an additional perspective by relating the probability of financial distress to the relationship between a firm's asset value, liabilities, and asset volatility.

This research aims to connect traditional financial statement analysis, structural credit risk theory, and statistical learning within a consistent empirical framework.

---

## 2. Research Evolution

### Phase I — Exploratory Corporate Distress Classification

The initial research examined corporate bankruptcy classification using the Taiwan Bankruptcy Dataset, characterized by a bankruptcy rate of approximately 3.23%.

The exploratory experiments focused on:

- Financial feature engineering
- Merton-inspired solvency proxies
- Class imbalance and class-weighted learning
- XGBoost and LightGBM classification
- Train-only preprocessing
- Precision–recall trade-offs
- Decision threshold selection

The initial objective was to examine how machine-learning classifiers could support downside risk screening when distressed companies represent a small proportion of the observed sample.

### Phase II — Structural Credit Risk and Point-in-Time Prediction

The current research extends the initial framework by addressing several methodological limitations:

- Replacing simplified solvency proxies with a financially grounded Merton Distance to Default estimation procedure.
- Integrating historical accounting and market information.
- Constructing defensible bankruptcy and nonbankruptcy labels.
- Aligning financial information with actual filing dates.
- Replacing random holdout evaluation with chronological out-of-sample validation.
- Separating the incremental value of financial information from the effects of model complexity.

### Phase III — Empirical Validation and Working Paper

The final stage will focus on model estimation, robustness analysis, probability calibration, interpretation, and research documentation.

---

## 3. Preliminary Experiments

### 3.1 Initial Machine-Learning Framework

The initial classification pipeline incorporated:

1. Stratified training and test partitions.
2. Financial feature engineering.
3. Training-only estimation of preprocessing parameters.
4. Class-weighted XGBoost and LightGBM classifiers.
5. Evaluation of alternative decision thresholds.
6. Analysis of precision and recall under class imbalance.

### 3.2 Preliminary Classification Results

The following results were recorded during the initial LightGBM experiments.

| Decision Threshold | Recall | Precision |
|---:|---:|---:|
| 0.5000 | 0.52 | — |
| 0.1000 | 0.61 | 0.42 |
| 0.0152 | 0.82 | 0.28 |

**Reported ROC-AUC: 0.9473**

The results illustrate the trade-off between identifying distressed firms and limiting false-positive alerts.

Lower decision thresholds increased recall but reduced precision, highlighting the importance of selecting operating thresholds that reflect the intended risk-screening objective.

These results are exploratory and have not yet been independently reproduced under chronological out-of-sample evaluation.

### 3.3 Methodological Lessons

The initial experiments identified several areas requiring further investigation:

- Classification accuracy alone is insufficient for evaluating rare-event prediction.
- A conventional probability threshold of 0.50 may not reflect asymmetric screening objectives.
- Lower decision thresholds can increase false-positive alerts and operational review costs.
- Class-weighted model outputs should not automatically be interpreted as calibrated bankruptcy probabilities.
- Preprocessing parameters must be estimated using training data only.
- Decision thresholds should be selected using validation data rather than the final test sample.
- Random holdout evaluation does not establish performance under realistic temporal information constraints.

### 3.4 Limitations of the Initial Structural Features

The initial experiments used simplified, debt-ratio-based solvency indicators inspired by structural credit risk theory.

These indicators were heuristic transformations of accounting information rather than estimates derived from a fully specified Merton model.

Accordingly, they should not be interpreted as actual Distance to Default estimates or calibrated probabilities of default.

This limitation motivated the transition toward a structural credit risk framework using historical equity values, equity volatility, and validated liability information.

---

## 4. Research Questions and Hypotheses

### Research Questions

- **RQ1:** Do conventional market-based indicators improve corporate bankruptcy prediction beyond accounting fundamentals?
- **RQ2:** Does Merton's Distance to Default provide additional predictive information beyond conventional accounting and market indicators?
- **RQ3:** Do any incremental improvements persist under point-in-time information constraints and chronological out-of-sample evaluation?

### Research Hypotheses

- **H1:** Market-based indicators provide incremental predictive value beyond accounting fundamentals.
- **H2:** Merton's Distance to Default provides incremental predictive value beyond conventional accounting and market indicators.

Both hypotheses are subject to empirical testing. Positive results are not assumed in advance.

---

## 5. Research Framework

The primary empirical analysis compares three nested information sets.

| Model | Information Set | Research Purpose |
|---|---|---|
| A | Accounting Fundamentals | Establish an accounting-based baseline |
| B | Accounting + Market Indicators | Evaluate the incremental value of market information |
| C | Accounting + Market Indicators + Merton DD | Evaluate the incremental value of structural credit risk |

**Model B vs. Model A**

Measures whether conventional market indicators improve predictive performance beyond accounting fundamentals.

**Model C vs. Model B**

Measures whether Merton's Distance to Default provides additional predictive information after conventional market indicators have been incorporated.

The initial comparisons will use the same estimation method, eligible observations, and evaluation periods to isolate information-set effects.

Comparisons across statistical and machine-learning algorithms will be conducted separately.

---

## 6. Prediction Target

The primary prediction target is whether a publicly traded U.S. company files for bankruptcy within 12 months after a specified prediction date.

The target variable is defined as:

- **Y = 1:** A qualifying bankruptcy filing occurs within the following 12 months.
- **Y = 0:** No qualifying bankruptcy filing occurs within the prediction window, subject to sufficient follow-up and event coverage.

Companies with insufficient follow-up information will not automatically be classified as nonbankrupt.

The distinction between legal bankruptcy, financial distress, and structural default will be maintained throughout the analysis.

The final observation frequency, sample period, and eligibility criteria will be determined following data availability assessment.

---

## 7. Data Sources

| Data Source | Research Application | Current Status |
|---|---|---|
| Taiwan Bankruptcy Dataset | Initial classification experiments | Preliminary experiments conducted |
| LoPucki Bankruptcy Research Database | U.S. bankruptcy event identification | Initial exploration completed |
| SEC EDGAR CompanyFacts | Historical accounting fundamentals | Initial API testing completed |
| CRSP / WRDS or alternative market-data providers | Historical equity information | Access under investigation |

### Bankruptcy Event Data

Preliminary exploration of the LoPucki database identified:

- 1,218 bankruptcy event records
- 992 records with available CIK identifiers
- 276 records with CIK identifiers during 2012–2022

These figures represent preliminary database exploration rather than the final modeling sample.

Because the database does not cover every corporate bankruptcy, absence from the database cannot independently establish nonbankruptcy status.

### Accounting Fundamentals

Potential accounting variables include:

- Total assets and liabilities
- Current assets and liabilities
- Revenue and net income
- Operating cash flow
- Cash and cash equivalents
- Shareholders' equity

Derived indicators may include leverage, liquidity, profitability, cash flow, and asset growth measures.

### Market-Based Indicators

Potential market variables include:

- Historical equity returns
- Equity return volatility
- Market capitalization
- Shares outstanding

Historical coverage of delisted and bankrupt companies will be evaluated to address survivorship bias.

---

## 8. Preliminary Financial Statement Analysis

### Case Study: A123 Systems

Initial SEC financial data exploration examined A123 Systems, which filed for bankruptcy in 2012.

| Reporting Date | Total Assets (USD) | Total Liabilities (USD) | Liabilities / Assets |
|---|---:|---:|---:|
| 2011-12-31 | 625,902,000 | 329,537,000 | 52.6% |
| 2012-03-31 | 513,661,000 | 327,148,000 | 63.7% |
| 2012-06-30 | 494,965,000 | 388,000,000 | 78.4% |

The exploratory observations indicate:

- A decline in total assets of approximately 20.9%.
- An increase in the liabilities-to-assets ratio of approximately 25.7 percentage points.

These observations suggest deterioration in the company's balance-sheet position before bankruptcy.

However, a single-company case study cannot establish the predictive performance of a financial indicator or classification model.

---

## 9. Point-in-Time Data Construction

A central requirement of the current research is that every prediction uses only information publicly available at the prediction date.

SEC CompanyFacts records contain both financial reporting-period dates and filing dates. These dates must be distinguished to avoid incorporating financial information that was not yet publicly available.

| Reporting Period End | Filing Date | Prediction Date | Eligible |
|---|---|---|---|
| 2011-12-31 | 2012-03-12 | 2012-04-30 | Yes |
| 2012-03-31 | 2012-05-15 | 2012-04-30 | No |

The proposed data construction process includes:

1. Define eligible prediction dates.
2. Identify financial filings available at each prediction date.
3. Resolve duplicate accounting observations and filing amendments.
4. Construct financial ratios using eligible information.
5. Align historical market information with the prediction date.
6. Construct forward-looking bankruptcy labels.
7. Validate information availability and temporal consistency.

This procedure is intended to mitigate look-ahead bias and support realistic historical evaluation.

---

## 10. Structural Credit Risk Modeling

### Merton Distance to Default

The Merton model interprets corporate equity as a contingent claim on the value of a firm's assets.

Distance to Default can be expressed as:

$$
DD = \frac{\ln(V_A/D)+(\mu_A-\frac{1}{2}\sigma_A^2)T}{\sigma_A\sqrt{T}}
$$

Where:

- $V_A$: Estimated market value of firm assets
- $D$: Default threshold
- $\mu_A$: Expected asset return
- $\sigma_A$: Estimated asset volatility
- $T$: Time horizon

The current research aims to estimate unobservable asset value and asset volatility using historical equity information and a documented structural estimation procedure.

The implementation will require:

- Validated historical equity values
- Equity volatility estimation
- An explicitly defined default threshold
- A justified asset-return assumption
- Numerical estimation and convergence checks
- Sensitivity analysis of model assumptions

The precise estimation procedure will be finalized following literature review and market-data availability assessment.

Structural default probabilities will be distinguished from observed legal bankruptcy frequencies.

---

## 11. Empirical Methodology

### Baseline Models

- Logistic Regression
- Accounting-based financial indicators
- Conventional market-based indicators
- Structural credit risk indicators

### Machine-Learning Extensions

- XGBoost
- LightGBM
- Class-weighted classification

Complex models will be introduced only after the underlying data pipeline and baseline evaluation framework have been validated.

### Temporal Validation

The proposed evaluation procedure will prioritize chronological training, validation, and test partitions.

Particular attention will be given to:

- Overlapping prediction horizons
- Repeated firm-level observations
- Class imbalance
- Information leakage
- Sample-selection bias
- Survivorship bias

### Evaluation Metrics

Primary metrics:

- Precision–Recall AUC
- ROC-AUC

Complementary metrics:

- Precision
- Recall
- F2-score
- Confusion Matrix
- Brier Score
- Probability Calibration

Performance differences will be assessed using appropriate uncertainty estimates where feasible.

### Decision Threshold Selection

Alternative operating thresholds will be evaluated using validation data.

The analysis will examine the trade-off between missed bankruptcy events and false-positive alerts under different screening objectives.

The final test sample will be reserved for performance evaluation rather than threshold selection.

### Model Interpretation

SHAP may be used to examine feature contributions and model predictions.

Feature attribution will be interpreted as an explanation of model behavior rather than evidence of causal relationships.

---

## 12. Research Progress

### Completed

- [x] Initial Taiwan bankruptcy classification experiments
- [x] Preliminary XGBoost and LightGBM implementation
- [x] Class imbalance and decision threshold exploration
- [x] Identification of limitations in heuristic structural features
- [x] Preliminary LoPucki database exploration
- [x] Initial SEC CompanyFacts API testing
- [x] Exploratory financial analysis of A123 Systems
- [x] Formulation of research questions and hypotheses
- [x] Identification of point-in-time data requirements

### In Progress / Planned

- [ ] Final U.S. corporate sample construction
- [ ] Representative nonbankrupt control selection
- [ ] Historical market-data acquisition
- [ ] Point-in-time financial panel construction
- [ ] Validated Merton Distance to Default estimation
- [ ] Accounting and market-based baseline estimation
- [ ] Chronological out-of-sample model comparison
- [ ] Probability calibration and threshold validation
- [ ] Model interpretation and robustness analysis
- [ ] Working-paper preparation

---

## 13. Expected Research Contributions

The project aims to:

- Evaluate the incremental predictive value of market-based indicators beyond accounting fundamentals.
- Examine whether structural credit risk measures provide additional information beyond conventional market indicators.
- Develop a point-in-time financial dataset for corporate bankruptcy prediction.
- Investigate rare-event classification and asymmetric screening trade-offs.
- Establish a reproducible framework for financial event prediction.

These are intended research contributions rather than completed empirical findings.

The originality of the final contribution will be assessed against existing academic literature.

---

## 14. Limitations

- Incomplete bankruptcy-event coverage.
- Potential sample-selection bias in bankruptcy databases.
- Challenges in constructing representative nonbankrupt controls.
- Historical market-data availability and delisted-company coverage.
- Inconsistent or missing accounting data.
- Differences between structural default and legal bankruptcy.
- Sensitivity to Merton model assumptions and estimation procedures.
- Low bankruptcy-event frequency.
- Potential survivorship and look-ahead bias.
- Limited generalizability across industries, countries, and economic periods.

The preliminary Taiwan classification results should not be interpreted as evidence of predictive performance in the proposed U.S. bankruptcy sample.

---

## 15. Technologies and Data

- **Programming Language:** Python
- **Research Environment:** Jupyter Notebook
- **Data Analysis:** pandas, NumPy
- **Statistical Learning:** scikit-learn
- **Machine Learning:** XGBoost, LightGBM
- **Numerical Estimation:** SciPy (planned)
- **Model Interpretation:** SHAP (planned)
- **Financial Data:** SEC EDGAR, LoPucki Bankruptcy Research Database, historical market-data providers

---

## 16. Key References

Altman, E. I. (1968). Financial Ratios, Discriminant Analysis and the Prediction of Corporate Bankruptcy. *The Journal of Finance*.

Merton, R. C. (1974). On the Pricing of Corporate Debt: The Risk Structure of Interest Rates. *The Journal of Finance*.

Shumway, T. (2001). Forecasting Bankruptcy More Accurately: A Simple Hazard Model. *The Journal of Business*.

Bharath, S. T., & Shumway, T. (2008). Forecasting Default with the Merton Distance to Default Model. *The Review of Financial Studies*.

Campbell, J. Y., Hilscher, J., & Szilagyi, J. (2008). In Search of Distress Risk. *The Journal of Finance*.

---

## 17. Related Research

This project forms part of an independent quantitative finance research portfolio covering:

- **Project 01:** Multi-Asset Portfolio Stress Testing & Macro Risk Analysis
- **Project 02:** Hybrid Credit Risk Modeling & Corporate Bankruptcy Prediction
- **Project 03:** Private Company IPO Likelihood Prediction (planned research)

The projects share an interest in financial risk assessment, empirical modeling, and data-driven investment research.

---

*This repository documents an ongoing independent research project. Preliminary experiments and exploratory observations are distinguished from validated empirical findings. No final conclusions regarding the incremental predictive value of structural credit risk indicators are claimed at this stage.*
