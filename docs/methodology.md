# Methodology

Section references below follow the thesis's internal printed pagination, not the physical PDF page index. They describe the original study; the repository contains no replication code or proprietary dataset.

## Empirical framework

Chapter 1 develops the corporate-finance rationale and literature on takeover prediction. Section 2.1 sets two linked hypotheses: predictive information and economic value. Section 2.2 constructs a firm-quarter panel of US-listed technology, pharma-biotech and industrial firms. Entry and delisting are retained, and the forward target is an acquisition announcement over the next four quarters. The labelled sample stops before incomplete forward horizons. Industrial firms provide a comparison sector without a dedicated alternative-data block; this is not a causal design.

Financial information, institutional ownership and filing sentiment, and sector-specific signals feed the panel. Econometric and nonlinear specifications are evaluated through expanding annual tests with a four-quarter purge. Out-of-sample scores are evaluated for predictive quality and used for the historical portfolio experiment. See thesis §§2.1–2.6, Figure 2.1 and Chapter 3; Research Brief pp. 1–4.

## Methodological coverage

- **M&A economics:** acquisition motives, control premia, heterogeneous sector drivers and observable strategic assets (Chapter 1).
- **Information construction:** financial ratios, momentum, volatility, volume, industry-relative measures, M&A intensity, institutional holdings, filing tone and sector-specific activity (thesis §§2.2.3–2.2.4, Appendix 1; Brief p. 2). The broader candidate pool also includes macroeconomic context. Availability dates and reporting lags are documented, alongside entity matching and missingness treatment.
- **Econometric modelling:** ordinary logistic regression, King–Zeng and Firth robustness checks, Pearson/Spearman redundancy assessment and nested feature specifications; Ridge, Lasso and Elastic Net (thesis §§2.3–2.4, Appendix 2).
- **Machine learning:** XGBoost, inner-window hyperparameter selection, alternative information sets and Shapley-value interpretation (thesis §2.5).
- **Empirical validation:** annual expanding-window tests with forward-label purge, ranking and calibration metrics, paired resampling of entire quarters and robustness checks (thesis §§2.3.1, 2.6.1 and Appendix 2; Brief pp. 2–3).
- **Asset pricing and portfolios:** prior-quarter probability rankings, overlapping long-only cohorts, cost assumptions, benchmark returns, factor regressions and attribution (thesis Chapter 3 and Appendix 3; Brief pp. 4–5).

## Research capabilities

### Data and empirical design

The study aligns financial disclosures to the specified availability dates, uses reporting lags for ownership and dates alternative observations by event, study registration or patent grant. Data preparation distinguishes missing values and structurally inapplicable observations. Historical macro availability is treated as specified in Table 2.1; the study does not claim a complete vintage-aware macro archive. See §§2.2.3–2.2.4 and Appendix 1.

### Predictive modelling and inference

Nested specifications M0, M1, M2 and M2+ compare incremental information: baseline accounting/market variables and industry M&A intensity; ownership and filing sentiment; sector-specific alternative information; interactions. Regularisation and boosted trees offer different approaches to model complexity. Mean-window and pooled metrics are distinct; comparisons between complete models do not identify a causal effect of the learning algorithm. See §§2.3–2.6 and Brief pp. 2–3.

### Investment research and evaluation

The long-only portfolios use prior-quarter rankings and equal weighting within each cohort. Holding periods overlap; modelled costs depend on liquidity. The experiment compares multiple selection widths and model specifications, benchmark and factor-adjusted outcomes, and model-based counterfactual attribution. Results must be interpreted in light of related trials and multiple-testing adjustments. See Chapter 3, §4.3, Appendix 3 and Brief pp. 4–5.

## Selected bibliographic foundations

References are drawn from the thesis bibliography (printed pp. 98–100); the complete source list is in the thesis.

- Palepu, K. G. (1986). Predicting Takeover Targets: A Methodological and Empirical Analysis.
- King, G., & Zeng, L. (2001). Logistic Regression in Rare Events Data.
- Hoerl, A. E., & Kennard, R. W. (1970). Ridge Regression: Biased Estimation for Nonorthogonal Problems.
- Tibshirani, R. (1996). Regression Shrinkage and Selection via the Lasso.
- Zou, H., & Hastie, T. (2005). Regularization and Variable Selection via the Elastic Net.
- Chen, T., & Guestrin, C. (2016). XGBoost: A Scalable Tree Boosting System.
- Fama, E. F., & French, K. R. (2015). A Five-Factor Asset Pricing Model.

These references are not links to datasets or a grant of rights to access them.

## Data provenance and acknowledgements

Wharton Research Data Services (WRDS) was used in preparing the underlying MSc thesis. This service and the data available thereon constitute valuable intellectual property and trade secrets of WRDS and/or its third-party suppliers. Financial market data in the original research are based on data from the Center for Research in Security Prices, LLC (CRSP). Other licensed sources include Compustat, SDC Platinum, institutional holdings and SEC Analytics, as documented in Appendix 1 and the thesis attribution note. This companion includes the thesis and Research Brief, which report statistical outputs and historical simulations. It does not distribute the underlying datasets as separate files. The source-specific acknowledgements are included in the thesis.
