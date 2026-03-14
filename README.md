# Cirrhosis Patient Survival Prediction

An ensemble machine learning model to predict the survival state of patients with liver cirrhosis using clinical features from the Mayo Clinic PBC dataset.

## Overview

This project builds and evaluates multiple classification models to predict patient outcomes in primary biliary cirrhosis (PBC) of the liver. The target variable represents three survival states:

| Label | Description |
|-------|-------------|
| **C** | Censored (alive at end of study) |
| **CL** | Censored due to liver transplantation |
| **D** | Death |

An ensemble model combining Multinomial Logistic Regression, Random Forest, and SVM (majority voting) is constructed to leverage the strengths of each individual classifier.

## Dataset

- **Source:** [UCI Machine Learning Repository — Cirrhosis Patient Survival Prediction](https://archive.ics.uci.edu/dataset/878/cirrhosis+patient+survival+prediction+dataset-1)
- **Origin:** Mayo Clinic study on PBC (1974–1984)
- **Records:** 418 patients
- **Features:** 17 clinical attributes including bilirubin, albumin, cholesterol, copper, platelets, prothrombin time, and more

## Methodology

The project follows the **CRISP-DM** framework:

1. **Data Acquisition** — Downloaded and loaded from the UCI repository
2. **Exploratory Data Analysis** — Distribution plots, outlier detection (IQR method), correlation heatmaps, and chi-squared tests for categorical features
3. **Data Cleaning & Preprocessing** — Missing value imputation (mean), one-hot encoding, min-max normalization, and square root transformation for skewed features
4. **Model Construction** — Three classifiers trained on an 80/20 train-validation split
5. **Model Evaluation** — Holdout validation and 10-fold cross-validation
6. **Hyperparameter Tuning** — Grid search with cross-validation for each model
7. **Ensemble Modeling** — Majority voting across all three classifiers

## Models & Results

| Model | Accuracy | Kappa |
|-------|----------|-------|
| Multinomial Logistic Regression | 78.69% | 0.577 |
| Random Forest | 83.61% | 0.676 |
| Support Vector Machine (SVM) | 86.89% | 0.743 |
| **Ensemble (Majority Voting)** | **85.25%** | **0.707** |

- **SVM** achieved the highest individual accuracy (86.89%)
- **Ensemble** provided the most balanced performance across classes C and D
- All models struggled with **Class CL** due to significant class imbalance

## Project Structure

```
cirrhosis-survival-prediction/
├── README.md
├── cirrhosis_analysis.Rmd        # R Markdown source code
├── cirrhosis_analysis.html       # Rendered report with outputs and plots
└── data/
    └── cirrhosis.csv             # Dataset
```

## How to Reproduce

### Prerequisites
- **R** (≥ 4.0)
- **RStudio** (recommended)

### Required R Packages
```r
install.packages(c(
  "ggplot2", "corrplot", "moments", "dplyr", "tidyr",
  "reshape2", "fastDummies", "caret", "nnet",
  "randomForest", "e1071", "kernlab", "glmnet"
))
```

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/Tanvi899/cirrhosis-survival-prediction.git
   ```
2. Open `cirrhosis_analysis.Rmd` in RStudio
3. Click **Knit** to run the full analysis and generate the HTML report

> **Note:** The dataset is automatically downloaded from the UCI repository when the code runs. A local copy is also available in the `data/` folder.

## Key Findings

- **Bilirubin**, **Prothrombin**, and **Copper** were identified as the most important predictors (via Random Forest variable importance)
- Features like **Ascites**, **Edema**, and **Stage** showed statistically significant associations with survival status (chi-squared test, p < 0.05)
- Class imbalance remains a challenge — future work could explore SMOTE or cost-sensitive learning to improve Class CL predictions

## Future Improvements

- Apply oversampling techniques (e.g., SMOTE) to address class imbalance
- Experiment with additional models such as XGBoost or neural networks
- Implement probability-based ensemble weighting instead of simple majority voting

## Author

**Tanvi Deshpande**
Graduate Student, Northeastern University

## License

This project is for academic and educational purposes. The dataset is publicly available from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/878/cirrhosis+patient+survival+prediction+dataset-1).