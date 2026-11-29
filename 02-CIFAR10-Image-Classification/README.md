
# CIFAR-10 — Image Classification & Statistical Analysis

**Developer:** Mpho Tlokotsi  
**Project Affiliation:** Social Proof Agency  
**Project Category:** Data Analytics, Statistical Analysis & Machine Learning  

---

## Project Overview

This project implements an end-to-end image classification and statistical analysis workflow using the CIFAR-10 dataset, Apache PySpark and Convolutional Neural Networks (CNNs).

The project focuses on data quality assessment, exploratory data analysis, data preprocessing, predictive modelling, statistical evaluation and model optimisation.

Two CNN architectures were developed and evaluated to investigate the effectiveness of data augmentation, batch normalisation, regularisation and learning-rate optimisation in improving classification performance.

The improved model achieved a test accuracy of **80.82%**, representing an improvement of **16.42 percentage points** over the original baseline model.

## Project Objectives

- Conduct exploratory data analysis and data quality assessments using PySpark.
- Identify missing values, duplicate records, class imbalances and potential data quality issues.
- Implement a structured data preprocessing and validation pipeline.
- Develop and evaluate baseline and improved CNN architectures.
- Apply statistical methods to assess model performance.
- Communicate analytical findings through visualisations and technical documentation.
- Establish a reproducible machine learning workflow.

## Dataset

The project uses the publicly available CIFAR-10 dataset.

| Dataset Characteristic | Description |
|---|---|
| Total images | 60,000 |
| Original training images | 50,000 |
| Training subset | 40,000 |
| Validation subset | 10,000 |
| Held-out test images | 10,000 |
| Image dimensions | 32 × 32 pixels |
| Colour channels | 3 (RGB) |
| Number of classes | 10 |
| Images per class | 6,000 |

The dataset contains the following image categories:

- Airplane
- Automobile
- Bird
- Cat
- Deer
- Dog
- Frog
- Horse
- Ship
- Truck

**Dataset source:** [CIFAR-10 — University of Toronto](https://www.cs.toronto.edu/~kriz/cifar.html)

## Technology Stack

| Technology | Application |
|---|---|
| Python | Programming and analytical workflow |
| Apache PySpark | Data processing and exploratory analysis |
| TensorFlow | Deep learning model development |
| Keras | CNN architecture and training |
| NumPy | Numerical computing and image processing |
| pandas | Data manipulation and analytical reporting |
| Scikit-learn | Data splitting and performance evaluation |
| SciPy | Statistical significance testing |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Jupyter Notebook | Development and technical documentation |

## Project Methodology

### 1. Data Quality Assessment

A structured data audit was conducted using PySpark to evaluate per-image metadata and dataset integrity.

The assessment included:

- Dataset structure and completeness.
- Missing and invalid values.
- Class distribution and balance.
- Image dimensions and colour channels.
- Pixel intensity and brightness distributions.
- Image contrast analysis.
- Exact duplicate detection using SHA-256 hashing.
- Training and test dataset overlap checks.

The audit identified no missing values or exact duplicates requiring removal.

### 2. Exploratory Data Analysis

Exploratory analysis was conducted to understand the characteristics and distribution of the dataset.

Key analytical activities included:

- Class frequency analysis.
- Image brightness and contrast comparisons.
- Pixel intensity distributions.
- Colour channel analysis.
- Training and test distribution comparisons.
- Visual inspection of representative images.

PySpark was used to aggregate and analyse image metadata, while NumPy was used for pixel-level processing.

### 3. Data Preprocessing

The preprocessing pipeline included:

- Pixel normalisation to a range of 0–1.
- Stratified training and validation splitting.
- Preservation of image spatial structure.
- Data quality validation.
- Separation of training, validation and test datasets.
- Reproducibility through a fixed random seed of 42.

The held-out test dataset was excluded from model training and selection.

### 4. Baseline CNN Development

A baseline Convolutional Neural Network was developed to establish a reference point for model performance.

The architecture incorporated:

- Convolutional layers.
- ReLU activation functions.
- Max pooling.
- Global average pooling.
- Dense classification layers.
- Adam optimisation.

### 5. Improved CNN Development

An improved CNN architecture was developed using additional optimisation and regularisation techniques.

These included:

- Additional convolutional layers.
- Batch normalisation.
- Dropout regularisation.
- Image augmentation.
- Random horizontal flipping.
- Image translation and rotation.
- Adaptive learning-rate scheduling.

The objective was to improve classification accuracy and generalisation performance.

### 6. Statistical Evaluation

Model performance was evaluated using:

- Classification accuracy.
- Validation and test loss.
- Macro-averaged precision.
- Macro-averaged recall.
- Macro F1-score.
- Confusion matrices.
- Per-class classification metrics.
- 95% confidence intervals.
- McNemar's statistical significance test.
- Confidence calibration diagnostics.

A supplementary matched-training-budget experiment and ablation analysis were also conducted to investigate the model improvements.

## Model Performance

### Validation Results

| Metric | Baseline CNN | Improved CNN |
|---|---:|---:|
| Validation accuracy | 64.31% | 81.36% |
| Validation loss | 1.0091 | 0.5541 |

The improved CNN was selected based on validation performance before final test evaluation.

### Held-Out Test Results

| Metric | Baseline CNN | Improved CNN |
|---|---:|---:|
| Test accuracy | 64.40% | **80.82%** |
| Test loss | 0.9999 | **0.5639** |
| Macro precision | 0.6484 | **0.8168** |
| Macro recall | 0.6440 | **0.8082** |
| Macro F1-score | 0.6356 | **0.8073** |

### Key Results

- Achieved a final test accuracy of **80.82%**.
- Improved accuracy by **16.42 percentage points** over the original baseline.
- Improved macro F1-score from 0.6356 to 0.8073.
- Reduced test loss by approximately 43.6%.
- Demonstrated statistically significant improvement using McNemar's test.

The improved model achieved a 95% test accuracy confidence interval of approximately 80.05%–81.59%.

### Supplementary Matched-Budget Comparison

The original baseline and improved models used different training schedules. A supplementary baseline experiment was conducted using a more comparable training schedule.

| Model | Test Accuracy |
|---|---:|
| Original baseline | 64.40% |
| Matched-schedule baseline | 68.67% |
| Improved CNN | 80.82% |

The improved model retained a 12.15 percentage-point advantage over the matched-schedule baseline.

These supplementary results are exploratory and do not alter the original validation-based model selection.

## Key Findings

- The dataset was structurally consistent and balanced across all ten classes.
- The improved CNN substantially outperformed the original baseline.
- Additional architectural and training techniques improved classification performance.
- Visually similar animal categories presented greater classification challenges.
- Statistical evaluation provided additional evidence of model improvement beyond accuracy alone.
- Data quality assessment and structured preprocessing supported a reproducible analytical workflow.

## Technical Competencies Demonstrated

### Data Management and Processing

- Data quality assurance
- Data validation and preprocessing
- Duplicate detection
- Exploratory data analysis
- PySpark data processing
- Structured analytical workflows

### Statistical Analysis

- Hypothesis testing
- Confidence interval estimation
- Statistical significance testing
- Performance evaluation
- Descriptive statistics
- Comparative analysis

### Software Development and Machine Learning

- Python programming
- Convolutional Neural Networks
- Deep learning model development
- Hyperparameter optimisation
- Model regularisation
- Reproducible experimentation

### Reporting and Documentation

- Technical report writing
- Data visualisation
- Interpretation of statistical findings
- Analytical documentation
- Communication of technical results

## Source Code

The complete analytical workflow, implementation, visualisations and recorded experimental results are available in the Jupyter Notebook.

**[View Source Code and Analysis](./Image_Recognition_CIFAR10.ipynb)**

## Running the Project

### Prerequisites

- Python 3.10–3.12
- Java 17 or 21
- Jupyter Notebook or JupyterLab
- Internet connection for the initial dataset download

### Install Dependencies

Run the following command in your terminal:

```bash
pip install "tensorflow>=2.16" "pyspark>=3.5" numpy pandas scikit-learn matplotlib seaborn scipy jupyter
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Image_Recognition_CIFAR10.ipynb` and execute the notebook cells sequentially.

The CIFAR-10 dataset is downloaded automatically through Keras.

Previously trained models are reused when available in the `outputs/` directory. If the saved models are unavailable, the notebook trains new models.

Results may vary slightly when models are retrained due to differences in hardware, software environments and training randomness.

## Project Limitations

- The dataset consists of low-resolution images, limiting fine-grained visual recognition.
- The primary experimental results are based on a single random seed and training-validation split.
- Exact duplicates were assessed, but near-duplicate images were not comprehensively audited.
- PySpark was applied to image metadata rather than distributed pixel-level processing.
- Model confidence scores should not be interpreted as fully calibrated probabilities.
- Benchmark performance does not establish suitability for production image recognition systems.

## Future Improvements

- Evaluate model performance across multiple random seeds.
- Investigate residual neural network architectures.
- Conduct further controlled hyperparameter experiments.
- Improve model confidence calibration.
- Develop an interactive image classification and analytical dashboard.
- Deploy the model through a web-based application.

## References

- Krizhevsky, A. (2009). Learning Multiple Layers of Features from Tiny Images.
- Dietterich, T.G. (1998). Approximate Statistical Tests for Comparing Supervised Classification Learning Algorithms.
- Ioffe, S. and Szegedy, C. (2015). Batch Normalization.
- Srivastava, N. et al. (2014). Dropout: A Simple Way to Prevent Neural Networks from Overfitting.
- Barz, B. and Denzler, J. (2020). Do We Train on Test Data? Purging CIFAR of Near-Duplicates.
- [TensorFlow Documentation](https://www.tensorflow.org/)
- [Apache Spark Documentation](https://spark.apache.org/docs/latest/)
- [Scikit-learn Documentation](https://scikit-learn.org/)

Additional technical references are included in the Jupyter Notebook.

---

**Developer:** Mpho Tlokotsi  
**Project Affiliation:** Social Proof Agency  

[Return to Main Portfolio](../README.md)
