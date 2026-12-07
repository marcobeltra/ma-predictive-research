# Predictive Modeling of M&A Transactions

*A Comparative Analysis of Traditional Econometric Techniques and Machine Learning with the Integration of Alternative Data*

**Empirical finance · Machine learning · Econometrics · Corporate finance · Asset pricing**

Can information beyond the balance sheet identify future acquisition targets, and can those predictions support investment decisions? This MSc Finance research compares traditional econometric methods and machine learning, progressively expanding the information set to incorporate institutional ownership, corporate filing sentiment and sector-specific alternative data. It evaluates both predictive discrimination and the economics of a probability-ranked equity portfolio.

Marco Beltramin · MSc in Finance thesis, Bocconi University · 2026

**[Read the Research Brief (5 pages + cover)](docs/publications/Marco_Beltramin_Research_Brief_2026.pdf) · [Read the full MSc thesis (131 PDF pages)](docs/publications/Marco_Beltramin_MSc_Thesis_2026.pdf)**

[Research framework](#research-framework) · [Methodological coverage](#methodological-coverage) · [Research capabilities](#research-capabilities) · [Research design](#research-design) · [Selected research figures](#selected-research-figures) · [Research documents](#research-documents) · [Validation and limitations](#validation-and-limitations)

## Research framework

![Empirical research framework: financial information, ownership and filings, sector-specific signals, firm-quarter panel, econometric and nonlinear modelling, out-of-sample scores and predictive and portfolio evaluation](docs/assets/research-framework.png)

[Textual framework](docs/methodology.md#empirical-framework) · [Vector source](docs/assets/research-framework.svg)

Two linked hypotheses connect corporate-finance theory to empirical prediction and investment research. The target is a future acquisition announcement, rather than a completed or already announced transaction. The portfolio experiment therefore differs from conventional post-announcement merger arbitrage.

## Methodological coverage

![Six areas of methodology: M&A economics, information construction, econometric modelling, machine learning, empirical validation and asset pricing and portfolios](docs/assets/methodological-coverage.png)

[Full textual coverage](docs/methodology.md#methodological-coverage) · [Full-resolution image](docs/assets/methodological-coverage.png) · [Vector source](docs/assets/methodological-coverage.svg)

## Research capabilities

![Three levels of research capabilities and evaluation design: data and empirical design, predictive modelling and inference, and investment research and evaluation](docs/assets/research-capabilities.png)

[Detailed research capabilities](docs/methodology.md#research-capabilities) · [Full-resolution image](docs/assets/research-capabilities.png) · [Vector source](docs/assets/research-capabilities.svg)

## Research design

### Information versus model complexity

The study constructs nested information sets for US-listed technology, pharma-biotech and industrial firms. Accounting and market measures form the baseline; ownership and filing sentiment expand it; sector-specific measures of software development, clinical trials and patent activity add a further layer. Economically motivated interactions extend the linear specifications. Ordinary logistic regression provides an interpretable reference, alongside Ridge, Lasso, Elastic Net and XGBoost.

The empirical design distinguishes predictive ranking from probability calibration. ROC-AUC, precision-recall metrics and top-ranked precision address different aspects of rare-event prediction. Expanding annual test windows, a purge aligned with the forward label horizon and within-window tuning support temporal evaluation.

### From predictive scores to portfolios

The investment experiment selects firms using prior-quarter predicted acquisition probabilities. Long-only, equal-weighted cohorts overlap over the forward prediction horizon. Modelled trading costs, market and investable-universe benchmarks, and Fama–French five-factor regressions distinguish portfolio performance from conventional risk exposures. Counterfactual attribution examines the contribution of acquisition-announcement returns; it is not a causal estimate of an independently tradeable premium.

## Selected research figures

The figures below were extracted from the original five-page Research Brief; the same scientific figures appear in the editorial edition v2.1 (five numbered pages plus cover). Figure references use the printed page numbers. They describe the original academic study, not a new experiment or a replication performed for this repository.

### Temporal validation and information availability

Eight expanding annual out-of-sample tests cover 2017–2024. A four-quarter purge separates estimation from each test window so that forward acquisition labels do not extend into the test period. The diagram shows the outer validation design; inner hyperparameter tuning is not shown.

![Walk-forward validation with expanding estimation windows, four-quarter purges and annual test periods from 2017 to 2024](figures/walk-forward-validation.png)

*Source: Research Brief, Figure 1 (p. 2), adapted from thesis Figure 2.1 and Table A2.1.*

### Incremental predictive evidence

Adding institutional ownership and filing sentiment (M1 versus M0) improves pooled ROC-AUC by 4.04 percentage points. The next sector-specific information layer (M2 versus M1) reduces it by 0.46 points; the expanded XGBoost specification improves it by 1.96 points relative to M2+. The error bars are reported 95% confidence intervals from paired resampling of whole quarters (2,000 draws). The XGBoost comparison is between complete model specifications, not an isolated algorithm effect.

![Pooled ROC-AUC differences in percentage points with paired 95% confidence intervals for M1 versus M0, M2 versus M1, and XGBoost versus M2+](figures/incremental-predictive-evidence.png)

*Source: Research Brief, Figure 3 (p. 3); thesis §§2.6.3–2.6.5.*

### Predictive accuracy and investment value

The expanded XGBoost specification leads the pooled predictive comparison (ROC-AUC 0.7061), whereas M1 leads on estimated annualised Fama–French five-factor alpha (7.39%) for the top-100 portfolio design. The chart compares 11 selected specifications. Historical portfolio simulations use modelled trading costs; the specifications are related, not independent samples. Broad-market outperformance is not statistically established, and no alpha result survives the reported multiple-testing corrections. Better prediction is therefore not sufficient evidence of a more effective investment strategy.

![Scatter plot of pooled ROC-AUC against annualised Fama–French five-factor alpha for 11 selected top-100 portfolio specifications, highlighting M0, M1, M2 and XGBoost](figures/prediction-vs-factor-alpha.png)

*Source: Research Brief, Figure 5 (p. 5); thesis Tables 2.4 and 3.3, Figure 4.2. Portfolio evaluation spans 2017Q2–2025Q4.*

[Figure sources and interpretation](docs/selected-figures.md) · [Research methodology](docs/methodology.md) · [Scope and limitations](docs/research-scope.md)

## Research documents

**Full thesis:** *Predictive Modeling of M&A Transactions: A Comparative Analysis of Traditional Econometric Techniques and Machine Learning with the Integration of Alternative Data*. MSc in Finance, Bocconi University, academic year 2025–2026.

**Research Brief:** *Predictive Modeling of M&A Transactions: A Comparative Analysis of Traditional Econometric Techniques and Machine Learning with the Integration of Alternative Data*. Research Brief, editorial edition v2.1 (five numbered pages plus cover).

| Document | Format | Access |
|---|---|---|
| Full MSc thesis — English-language edition | PDF · 131 pages | [Read / download](docs/publications/Marco_Beltramin_MSc_Thesis_2026.pdf) |
| Research Brief | PDF · 5 pages + cover | [Read / download](docs/publications/Marco_Beltramin_Research_Brief_2026.pdf) |

The full thesis and the Research Brief are hosted together in this research portfolio. The English-language edition includes the data-source acknowledgements and third-party rights notice. Cite the underlying thesis as an MSc Finance thesis, not as a peer-reviewed journal article. No DOI has been assigned.

[Methodology and source references](docs/methodology.md) · [Scope and limitations](docs/research-scope.md) · [Citation](CITATION.cff) · [Rights and use](RIGHTS_AND_USE.md)

## Validation and limitations

- **Temporal evaluation.** Expanding-window out-of-sample tests, a four-quarter purge and within-window estimation reduce information leakage; they do not establish its complete absence.
- **Statistical evaluation.** Rare-event corrections, ranking and calibration diagnostics, paired quarter resampling and model interpretation complement the primary comparisons.
- **Economic evaluation.** Risk-factor adjustment, transaction-cost assumptions and multiple-testing corrections matter when interpreting retrospective portfolios. Related model specifications and overlapping holdings constrain inference.
- **Scope.** The original study is an academic historical experiment, not realised investment performance or a trading product. No underlying commercial data or replication code is distributed here.

The portfolio is a research presentation, not an independently reproduced empirical study. Third-party rights and applicable licence terms remain reserved.
