
# Municipal Waste Management Cost Prediction

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange)
![JupyterLab](https://img.shields.io/badge/JupyterLab-Notebook-orange)
![Status](https://img.shields.io/badge/Status-Planning-yellow)

## Project Overview

This project investigates the application of supervised machine
learning algorithms to predict municipal waste management costs
per capita in Italian municipalities.

The main objective is to develop, evaluate, and compare individual
regression models and ensemble methods using demographic,
geographic, economic, environmental, and infrastructural features.

The project emphasizes methodological correctness, reproducibility,
data leakage prevention, statistical evaluation, and model
interpretability.

## Academic Context

- University: University of Niš
- Faculty: Faculty of Electronic Engineering
- Study level: Master's studies
- Study programme: Artificial Intelligence and Machine Learning
- Course: Machine Learning
- Project: Project I
- Academic year: 2026/2027

## Dataset

- Name: Municipal Waste Management Cost Prediction
- Number of instances: 4,341
- Number of columns: 39
- File format: CSV
- Kaggle category: Cities and Urban Areas
- Target variable: `tc`
- Target unit: EUR per capita
- Problem type: Supervised regression

### Data Sources

- [Kaggle Dataset](https://www.kaggle.com/datasets/shashwatwork/municipal-waste-management-cost-prediction)
- [Original Research Dataset — Mendeley Data](https://doi.org/10.17632/w5f9kg7743.1)

The original dataset is stored locally and excluded from version
control. Download the CSV file from Kaggle and place it in:

`data/raw/public_data_waste_fee.csv`

## Planned Methodology

1. Problem definition and feature analysis
2. Independent training and test set preparation
3. Exploratory data analysis and preprocessing
4. Baseline and machine learning model selection
5. Cross-validation and hyperparameter optimization
6. Boosting and stacking ensemble methods
7. Dimensionality reduction and comparative experiments
8. Final model evaluation and statistical comparison
9. Model interpretation and error analysis

All data-dependent preprocessing steps will be fitted exclusively
on training data to prevent data leakage.

## Technology Stack

- Python 3.12
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Joblib
- JupyterLab
- Conda
- Git and GitHub

## Planned Project Structure

```text
municipal-waste-cost-prediction/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
├── src/
├── reports/
│   └── figures/
├── references/
├── .gitignore
├── environment.yml
└── README.md
```

## Environment Setup

Create the Conda environment:

```bash
conda env create -f environment.yml
```

Activate the environment:

```bash
conda activate ml-waste
```

Register the Jupyter kernel:

```bash
python -m ipykernel install --user --name ml-waste --display-name "Python (ml-waste)"
```

Launch JupyterLab from the project root:

```bash
jupyter lab
```

## Project Progress

- [x] Project requirements analysis
- [x] Dataset selection and preliminary screening
- [x] Development environment setup
- [x] Git repository initialization
- [ ] Supervisor approval
- [ ] Final problem definition
- [ ] Exploratory data analysis
- [ ] Data preprocessing
- [ ] Baseline model
- [ ] Individual regression models
- [ ] Boosting ensemble
- [ ] Stacking ensemble
- [ ] Hyperparameter optimization
- [ ] Dimensionality reduction
- [ ] Final evaluation and statistical comparison
- [ ] Model interpretation and error analysis
- [ ] Final documentation

## Results

Experimental results will be added after model development
and evaluation.

## References

Di Foggia, G. (2022).
Municipal waste management cost and fee schemes.
Mendeley Data, V1.

https://doi.org/10.17632/w5f9kg7743.1

## Project Status

Planning and environment preparation.

Full implementation will begin after supervisor approval.
