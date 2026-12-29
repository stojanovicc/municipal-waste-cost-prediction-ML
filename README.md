# Municipal Waste Management Cost Prediction

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange)
![JupyterLab](https://img.shields.io/badge/JupyterLab-Notebook-orange)
![Status](https://img.shields.io/badge/Status-Completed-green)

## Project Overview

This project investigates the application of supervised machine learning
algorithms to predict municipal waste management costs per capita in
Italian municipalities.

The main objective is to develop, evaluate and compare individual
regression models and ensemble methods using demographic, geographic,
economic, environmental and infrastructural characteristics.

Particular attention is given to generalization to previously unseen
provinces, data leakage prevention, dimensionality reduction,
statistical evaluation and model interpretability.

## Academic Context

- University: University of Niš
- Faculty: Faculty of Electronic Engineering
- Study level: Master's studies
- Study programme: Artificial Intelligence and Machine Learning
- Course: Machine Learning
- Project: Project I
- Academic year: 2026/2027
- Author: Anđela Stojanović

## Dataset

| Characteristic | Description |
|---|---|
| Dataset | Municipal Waste Management Cost Prediction |
| Number of instances | 4,341 |
| Original number of columns | 39 |
| Selected input features | 28 |
| File format | CSV |
| Geographic coverage | Italy |
| Kaggle category | Cities and Urban Areas |
| Target variable | `tc` |
| Target unit | EUR per capita |
| Problem type | Supervised regression |

Each observation represents an Italian municipality.

### Data Sources

- [Kaggle Dataset](https://www.kaggle.com/datasets/shashwatwork/municipal-waste-management-cost-prediction)
- [Original Research Dataset — Giacomo Di Foggia](https://doi.org/10.17632/w5f9kg7743.1)

The original dataset is excluded from version control.
Download the CSV file from Kaggle and place it in the following location.

`data/raw/public_data_waste_fee.csv`

## Methodology

The project is organized into eight main stages.

1. Problem definition and feature selection.
2. Group-based training and test data splitting.
3. Exploratory data analysis and preprocessing.
4. Model and evaluation metric selection.
5. Model training, cross-validation and hyperparameter optimization.
6. Dimensionality reduction and feature selection.
7. Final evaluation and statistical comparison.
8. Model interpretation, error analysis and discussion.

### Validation Strategy

Municipalities are grouped by province to evaluate the ability of the
models to generalize to previously unseen geographic areas.

| Dataset | Municipalities | Provinces |
|---|---:|---:|
| Training set | 3,474 | 81 |
| Test set | 867 | 21 |
| Total | 4,341 | 102 |

- GroupShuffleSplit for the independent test set.
- Five-fold GroupKFold cross-validation.
- Three-fold group-based internal cross-validation for stacking.
- Out-of-fold predictions for meta-learner training.
- Pipeline-based preprocessing and dimensionality reduction.

No province is shared between the training and test sets.

### Machine Learning Models

- Dummy Regressor
- Linear Regression
- Ridge Regression
- K-Nearest Neighbors
- Support Vector Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- Stacking Regressor

### Dimensionality Reduction

Four approaches are evaluated using identical validation splits.

- SelectKBest
- Recursive Feature Elimination (RFE)
- LASSO-based feature selection
- Principal Component Analysis (PCA)

### Evaluation Metrics

The primary evaluation metric is Mean Absolute Error (MAE),
expressed in EUR per capita.

Additional evaluation metrics include Root Mean Squared Error (RMSE)
and the coefficient of determination (R²).

## Final Models

### Model A — SVR RFE 27

Support Vector Regression with an RBF kernel and 27 selected
features obtained through Recursive Feature Elimination.

### Model B — Stacking S2

The stacking ensemble combines three base models.

- SVR with 27 selected features
- Gradient Boosting with 20 selected features
- Random Forest without dimensionality reduction

A Linear Regression meta-learner combines the predictions of the
base models.

## Results

Both final models were selected using training-set cross-validation
and evaluated on the same independent test set.

| Model | CV MAE | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|---:|
| SVR RFE 27 | 31.4758 | **35.7456** | 52.9425 | 0.5937 |
| Stacking S2 | **31.3501** | 36.0541 | **52.6976** | **0.5974** |

MAE and RMSE are expressed in EUR per capita.

### Statistical Comparison

A paired cluster bootstrap procedure was applied at the province
level to estimate the uncertainty of the difference in test MAE.

| Statistic | Value |
|---|---:|
| Bootstrap repetitions | 20,000 |
| MAE difference (S2 − SVR) | 0.3085 |
| 95% confidence interval | [−0.6630, 1.2881] |

The confidence interval includes zero. No statistically significant
difference in MAE was identified between the two final models.

## Model Interpretability

Model interpretation and error analysis include:

- Permutation Feature Importance
- SHAP-based local explanations
- Residual analysis
- Analysis of extreme prediction errors
- Geographic analysis of model performance across provinces

Municipal waste generation per capita emerged as an important
predictive feature for both final models.

## Key Findings

- Both final models reduced cross-validation MAE by more than 33%
  compared with the median-based Dummy Regressor.
- RFE reduced the number of input columns by more than 50% for
  SVR, Ridge and Gradient Boosting, with a relative MAE change
  below 1% compared with their corresponding unreduced configurations.
- Both final models achieved a test MAE of approximately
  36 EUR per capita.
- Prediction errors varied considerably across provinces.
- The small difference in validation performance makes SVR RFE 27
  a practical choice when model simplicity and maintainability
  are priorities.

## Technology Stack

- Python 3.12
- NumPy
- pandas
- Matplotlib
- Seaborn
- SciPy
- scikit-learn
- SHAP
- Joblib
- JupyterLab
- Conda
- Git and GitHub

## Project Structure

```text
municipal-waste-cost-prediction-ML/
├── data/
│   ├── raw/
│   │   └── public_data_waste_fee.csv
│   └── processed/
│       └── data_split.csv
├── notebooks/
│   └── 01_municipal_waste_cost_prediction.ipynb
├── .gitignore
├── environment.yml
└── README.md
```

The data directory is created locally. Raw and processed data
files are excluded from version control.

## Installation and Reproducibility

### 1. Clone the repository

```bash
git clone https://github.com/stojanovicc/municipal-waste-cost-prediction-ML.git
cd municipal-waste-cost-prediction-ML
```

### 2. Download the dataset

Download the dataset from the Kaggle link provided above.

Create the `data/raw/` directory and place the CSV file at:

```text
data/raw/public_data_waste_fee.csv
```

### 3. Create the Conda environment

```bash
conda env create -f environment.yml
```

### 4. Activate the environment

```bash
conda activate ml-waste
```

### 5. Register the Jupyter kernel

```bash
python -m ipykernel install --user --name ml-waste --display-name "Python (ml-waste)"
```

### 6. Launch JupyterLab

```bash
jupyter lab
```

### 7. Execute the notebook

Open the following notebook:

[01_municipal_waste_cost_prediction.ipynb](notebooks/01_municipal_waste_cost_prediction.ipynb)

Select the `Python (ml-waste)` kernel and execute all cells
sequentially using **Restart Kernel and Run All Cells**.

The notebook automatically creates the processed data directory
and saves the training, test and cross-validation assignments.

Hyperparameter optimization, dimensionality reduction, stacking
and SHAP analysis may require considerable execution time,
depending on the available hardware.

The notebook contains saved outputs, tables and visualizations
for inspection without re-executing the experiments.
