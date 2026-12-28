# Data Science Guidebook

Study materials, curated links, and worked examples for the EPAM Data Science
track — a module-by-module path from exploratory analysis through classical
machine learning to deep learning.

## About

This repository collects the course materials for each module: theory readings,
reference links, and example work. The materials live in [`data-science/`](data-science/).

## Modules

| Module | Focus |
|--------|-------|
| [Module 1 — EDA and Regression](data-science/module-1-eda-and-regression.md) | Exploratory data analysis, data preparation, linear and KNN regression, regression metrics, core ML concepts |
| [Module 2 — Classification](data-science/module-2-classification.md) | SVM, logistic regression, KNN; classification metrics; binary, multiclass and multilabel cases; dimensionality reduction |
| [Module 3 — Trees and Ensembles](data-science/module-3-trees-and-ensembles.md) | Decision trees, random forests, gradient boosting, model explainability |
| [Module 4 — Deep Learning](data-science/module-4-deep-learning.md) | Neural network foundations, CNNs, RNNs, training dynamics, business and advanced DS overview |

## Getting started

```bash
# Clone the repository
git clone <repo-url>
cd data-science-guidebook

# (Recommended) create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate      # on Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## Repository structure

```
data-science-guidebook/
├── data/           # raw and processed datasets (not tracked by git)
├── notebooks/      # Jupyter notebooks with worked examples
├── data-science/   # course study materials and curated links
└── README.md
```




