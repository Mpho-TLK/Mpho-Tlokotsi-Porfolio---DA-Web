
# Adult Income — Predictive Modelling & Algorithmic Fairness Analysis

**Developer:** Mpho Tlokotsi  
**Project Category:** Data Analytics, Statistical Modelling & Data Ethics  

---

## Project Overview

This project investigates the relationship between predictive performance and algorithmic fairness using the UCI Adult Income Dataset.

A logistic regression model was developed to predict whether an individual's annual income exceeds $50,000 based on socioeconomic and employment-related characteristics.

The primary objective was to investigate whether an accuracy-optimised machine learning model can produce unequal outcomes across demographic groups, even when sensitive attributes such as sex and race are excluded from its predictors.

The project combines data quality assessment, statistical analysis, predictive modelling, feature importance analysis and demographic fairness evaluation within a reproducible analytical workflow.

The model achieved a test accuracy of **84.69%** and a ROC-AUC score of **0.8992**. However, the fairness analysis identified substantial disparities across several demographic groups.

## Project Objectives

- Conduct exploratory data analysis on socioeconomic and demographic data.
- Assess dataset quality, completeness and representativeness.
- Develop and optimise a logistic regression classification model.
- Evaluate predictive performance using statistical classification metrics.
- Identify influential variables contributing to model predictions.
- Assess algorithmic fairness across sex and race groups.
- Investigate the potential influence of proxy variables on demographic disparities.
- Evaluate the stability and reliability of findings through supplementary statistical experiments.
- Communicate findings through analytical visualisations and technical documentation.

## Dataset

The project uses the publicly available Adult Income Dataset from the UCI Machine Learning Repository.

| Dataset Characteristic | Description |
|---|---|
| Original records | 32,561 |
| Original variables | 15 |
| Duplicate records removed | 24 |
| Records with missing values removed | 2,398 |
| Cleaned dataset | 30,139 |
| Training records | 24,111 |
| Testing records | 6,028 |
| Training and testing split | 80:20 |
| Target variable | Annual income category |
| Classification type | Binary classification |

### Socioeconomic Variables

The dataset includes information relating to:

- Age
- Education level
- Employment classification
- Occupation
- Marital status
- Household relationships
- Working hours
- Capital gains and losses
- Country of origin
- Race and sex

Race and sex were retained separately for fairness evaluation but excluded from the model's predictors. The sampling-weight variable (`fnlwgt`) was also excluded.

**Dataset source:** [UCI Adult Income Dataset](https://doi.org/10.24432/C5XW20)

## Technology Stack

| Technology | Application |
|---|---|
| Python | Programming and analytical workflow |
| pandas | Data manipulation and statistical reporting |
| NumPy | Numerical computing and statistical calculations |
| Scikit-learn | Preprocessing, predictive modelling and evaluation |
| Matplotlib | Statistical and analytical visualisation |
| Jupyter Notebook | Development and research documentation |

## Project Methodology

### 1. Data Quality Assessment

The initial dataset was assessed to identify structural and quality-related issues.

The data preparation process included:

- Dataset structure and variable inspection.
- Missing-value identification.
- Duplicate record detection and removal.
- Target class distribution analysis.
- Identification of numerical and categorical variables.
- Validation of alignment between demographic attributes, predictors and target labels.

Following data cleaning, 30,139 records were retained for analysis.

A supplementary analysis compared retained and excluded records to investigate whether missing-value removal disproportionately affected particular demographic groups.

### 2. Data Preprocessing

A structured preprocessing pipeline was developed using Scikit-learn.

The pipeline incorporated:

- Standardisation of numerical variables using StandardScaler.
- One-hot encoding of categorical variables.
- Handling of previously unseen categorical values.
- Stratified training and testing splits.
- Exclusion of sensitive demographic attributes from model predictors.
- A fixed random seed of 42 for reproducibility.

Preprocessing was fitted within the model pipeline to prevent information leakage between training and testing datasets.

### 3. Predictive Model Development

A logistic regression model was developed to predict whether annual income exceeds $50,000.

Hyperparameter optimisation was conducted using GridSearchCV with five-fold cross-validation.

| Parameter | Configuration |
|---|---|
| Model | Logistic Regression |
| Cross-validation | 5-fold |
| Optimisation metric | Accuracy |
| Regularisation values evaluated | 0.01, 0.1, 1, 10 |
| Optimal regularisation parameter | C = 1 |
| Maximum iterations | 1,000 |
| Random seed | 42 |

The model was deliberately optimised for predictive accuracy without incorporating fairness constraints.

This allowed the analysis to investigate whether demographic disparities could emerge despite excluding sensitive attributes from model training.

### 4. Predictive Performance Evaluation

The trained model was evaluated using a held-out test dataset.

Evaluation metrics included:

- Classification accuracy.
- Precision.
- Recall.
- F1-score.
- ROC-AUC.
- Receiver Operating Characteristic curve.
- Confusion matrix.
- Class-specific classification performance.

### 5. Feature Importance Analysis

Logistic regression coefficients were examined to identify influential predictors.

A supplementary permutation importance analysis was conducted to evaluate the contribution of original variables to predictive performance.

The analysis also examined category frequencies and observed income distributions to provide additional context when interpreting influential features.

### 6. Demographic Fairness Evaluation

Model predictions were evaluated separately across sex and race groups.

The following fairness metrics were calculated:

- Selection rate.
- True positive rate.
- False positive rate.
- Disparate impact ratio.
- Statistical parity difference.
- Equal opportunity difference.

Male and White demographic groups were used as reference groups for the respective comparisons.

A disparate impact ratio of 0.80 was used as an exploratory reference threshold based on the four-fifths rule.

This threshold was used as a screening indicator rather than definitive proof of unlawful discrimination.

### 7. Statistical Reliability and Sensitivity Analysis

Supplementary experiments were conducted to strengthen the reliability and interpretation of the findings.

These included:

- Bootstrap 95% confidence intervals for disparate impact ratios.
- Comparison of observed income distributions across demographic groups.
- Permutation-based feature importance analysis.
- Analysis of retained and excluded records.
- Proxy-variable sensitivity analysis.
- Model stability testing across ten random training and testing splits.

## Predictive Performance

### Overall Model Results

| Metric | Result |
|---|---:|
| Cross-validated training accuracy | 84.75% |
| Held-out test accuracy | **84.69%** |
| ROC-AUC | **0.8992** |
| Precision — Income above $50,000 | 0.73 |
| Recall — Income above $50,000 | 0.60 |
| F1-score — Income above $50,000 | 0.66 |

The model demonstrated strong overall predictive performance. However, performance metrics alone did not adequately describe how predictions were distributed across demographic groups.

## Feature Importance Results

The permutation importance analysis identified the following variables as the most influential predictors.

| Variable | Mean Decrease in Accuracy |
|---|---:|
| Marital status | 4.98 percentage points |
| Capital gain | 3.62 percentage points |
| Education level (numerical) | 3.33 percentage points |
| Occupation | 1.27 percentage points |
| Household relationship | 0.66 percentage points |
| Hours worked per week | 0.53 percentage points |
| Age | 0.46 percentage points |

These findings informed the subsequent investigation into potential proxy variables.

Feature importance indicates predictive contribution and should not be interpreted as evidence of causation.

## Algorithmic Fairness Results

### Fairness Analysis by Sex

| Demographic Group | Positive Prediction Rate | Disparate Impact Ratio |
|---|---:|---:|
| Male | 26.06% | 1.0000 |
| Female | 9.05% | 0.3473 |

The female demographic group received positive income predictions at approximately 34.73% of the rate observed for the male reference group.

The corresponding 95% bootstrap confidence interval was approximately 0.298–0.401.

### Fairness Analysis by Race

| Demographic Group | Disparate Impact Ratio | 95% Bootstrap CI |
|---|---:|---:|
| White (reference group) | 1.0000 | — |
| Black | 0.4787 | 0.365–0.599 |
| Other | 0.2927 | 0.000–0.643 |
| Amer-Indian-Eskimo | 0.3640 | 0.084–0.702 |
| Asian-Pac-Islander | 1.1860 | 0.894–1.510 |

Several demographic groups exhibited disparate impact ratios below the 0.80 reference threshold.

These disparities were observed despite the exclusion of race and sex from the model's predictors.

The demographic labels above are retained from the original dataset for consistency with the analysis.

## Proxy-Variable Sensitivity Analysis

Selected socioeconomic variables were removed from the model to investigate their potential influence on predictive performance and demographic disparities.

| Model Configuration | Accuracy | Female Disparate Impact |
|---|---:|---:|
| Full model | 84.69% | 0.3473 |
| Without relationship | 84.75% | 0.2648 |
| Without marital status | 84.79% | 0.3483 |
| Without relationship and marital status | 81.29% | 0.5045 |
| Without relationship, marital status and occupation | 80.87% | 0.4848 |

Removing both relationship and marital status improved the female disparate impact ratio from 0.3473 to 0.5045, while reducing predictive accuracy by 3.40 percentage points.

However, removing individual variables did not consistently improve fairness across all demographic groups.

These findings demonstrate the complexity of the relationship between predictive accuracy, socioeconomic variables and algorithmic fairness.

## Data Quality and Representativeness

A supplementary missing-value analysis identified differences between excluded and retained records.

| Dataset Group | Observed Income Above $50,000 |
|---|---:|
| Records excluded due to missing values | 13.89% |
| Retained records | 24.90% |

This indicates that removing incomplete records may influence the representativeness of the analytical dataset.

The findings highlight the importance of evaluating the potential consequences of data cleaning decisions rather than treating missing-value removal as a purely technical procedure.

## Model Stability Analysis

The model was evaluated across ten different random training and testing splits.

| Metric | Mean | Standard Deviation |
|---|---:|---:|
| Test accuracy | 84.62% | 0.34 percentage points |
| ROC-AUC | 0.9023 | 0.0041 |
| Female disparate impact ratio | 0.3131 | 0.0229 |
| Black disparate impact ratio | 0.4279 | 0.0316 |

Predictive performance remained relatively stable across the different experimental splits.

Demographic disparities also persisted across multiple splits, suggesting that the main findings were not solely attributable to the original random seed.

## Key Findings

- Strong predictive accuracy does not necessarily indicate equitable model outcomes.
- Excluding sensitive demographic attributes does not automatically eliminate demographic disparities.
- Socioeconomic variables may act as proxies for sensitive attributes.
- Data cleaning decisions can affect dataset representativeness.
- Removing influential variables may improve some fairness metrics while reducing predictive accuracy or worsening other disparities.
- Statistical uncertainty and demographic sample sizes must be considered when interpreting fairness metrics.
- Responsible predictive modelling requires evaluation beyond conventional accuracy measures.

## Analytical Visualisations

The Jupyter Notebook includes visualisations covering:

- Receiver Operating Characteristic curve.
- Overall confusion matrix.
- Logistic regression feature importance.
- Disparate impact ratios by sex.
- Disparate impact ratios by race.

The notebook also exports fairness evaluation tables in CSV format for further analysis and reporting.

## Technical Competencies Demonstrated

### Data Management and Processing

- Data cleaning and validation
- Missing-value analysis
- Duplicate detection
- Data quality assurance
- Demographic data analysis
- Structured preprocessing pipelines

### Statistical Analysis

- Descriptive statistics
- Confidence interval estimation
- Bootstrap resampling
- Comparative statistical analysis
- Cross-validation
- Sensitivity analysis
- Model stability assessment

### Machine Learning

- Logistic regression
- Binary classification
- Hyperparameter optimisation
- Feature importance analysis
- Predictive performance evaluation
- Reproducible experimentation

### Data Ethics and Governance

- Algorithmic fairness assessment
- Demographic disparity analysis
- Proxy-variable investigation
- Data representativeness assessment
- Responsible interpretation of predictive models

### Reporting and Documentation

- Statistical visualisation
- Technical report writing
- Analytical interpretation
- Research documentation
- Communication of statistical findings

## Source Code

The complete analytical workflow, implementation, statistical experiments and recorded results are available in the Jupyter Notebook.

**[View Source Code and Analysis](./Adult_Income_Bias_Analysis.ipynb)**

## Running the Project

### Prerequisites

- Python
- Jupyter Notebook or JupyterLab
- Required Python libraries
- UCI Adult Income dataset

### Install Dependencies

```bash
pip install numpy pandas scikit-learn matplotlib jupyter
```

### Dataset Preparation

Download the `adult.data` file from the UCI Machine Learning Repository and place it in the same directory as the Jupyter Notebook.

The notebook expects the following filename:

`adult.data`

The dataset is available at:

https://archive.ics.uci.edu/dataset/2/adult

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Adult_Income_Bias_Analysis.ipynb` and execute the notebook cells sequentially.

The original notebook records the software versions used during experimentation. Results may vary slightly across different software environments.

## Project Limitations

- The Adult Income Dataset contains historical United States socioeconomic data and may not represent contemporary populations or South African socioeconomic conditions.
- The analysis is based on observational data and does not establish causal relationships.
- Smaller demographic groups have wider confidence intervals and greater statistical uncertainty.
- Complete-case analysis may introduce selection bias through the exclusion of incomplete records.
- The sampling-weight variable was excluded, and the results should not be interpreted as weighted population estimates.
- Logistic regression coefficients and permutation importance do not independently establish that a variable causes demographic disparities.
- The model was optimised for accuracy rather than fairness.
- The four-fifths rule is an exploratory reference indicator and does not independently establish unlawful discrimination.
- The model is intended for research and educational analysis rather than real-world automated decision-making.

## Future Improvements

- Compare logistic regression with alternative classification models.
- Investigate fairness-aware machine learning techniques.
- Evaluate alternative missing-value handling strategies.
- Conduct intersectional fairness analysis across combined demographic characteristics.
- Investigate the impact of sampling weights on analytical findings.
- Explore fairness and predictive performance using contemporary socioeconomic datasets.
- Develop an interactive dashboard for demographic and statistical analysis.

## References

- Becker, B. and Kohavi, R. (1996). Adult Dataset. UCI Machine Learning Repository.
- Barocas, S. and Selbst, A.D. (2016). Big Data's Disparate Impact.
- Efron, B. and Tibshirani, R.J. (1993). An Introduction to the Bootstrap.
- Fawcett, T. (2006). An Introduction to ROC Analysis.
- Hardt, M., Price, E. and Srebro, N. (2016). Equality of Opportunity in Supervised Learning.
- Hastie, T., Tibshirani, R. and Friedman, J. (2009). The Elements of Statistical Learning.
- Kaufman, S. et al. (2012). Leakage in Data Mining: Formulation, Detection, and Avoidance.
- Peng, R.D. (2011). Reproducible Research in Computational Science.

Additional academic references are included in the Jupyter Notebook.

---

**Developer:** Mpho Tlokotsi

[Return to Main Portfolio](../README.md)
