# Module 1: EDA, Data Preparation and Regression

**Period:** Nov 9 - Nov 22, 2026

## Contents
- Exploratory data analysis
- Data preparation
- Regression problem
- Linear regression, KNN models
- Regression metrics and loss functions
- Core ML concepts

---

## Theory: Exploratory Data Analysis (EDA) (6 hours)

### EDA Introduction

- [A quick explanation of an EDA task](https://www.simplilearn.com/tutorials/data-analytics-tutorial/exploratory-data-analysis)
- [optional] [Free course from CognitiveClass.AI](https://cognitiveclass.ai/learn/data-science-with-python)

### Data and Domain Introduction

- Example notebooks with good domain introduction: [kaggle 1](https://www.kaggle.com/code/tanulsingh077/prostate-cancer-in-depth-understanding-eda-model/notebook), [kaggle 2](https://www.kaggle.com/pmarcelino/comprehensive-data-exploration-with-python)

### Data Types: continuous, discrete, ordinal, nominal

- [Understanding Statistical Data Types](https://towardsdatascience.com/understanding-statistical-data-types-2993dafcac86/)
- [Data types description](https://www.mygreatlearning.com/blog/types-of-data/)
- Cardinality and binning [10 mins]: [video 1](https://www.youtube.com/watch?v=NguHPzUqvBc), [video 2](https://www.youtube.com/watch?v=iv_ec0EfXcE)

### Descriptive Statistics

- [Descriptive statistics](https://www.geeksforgeeks.org/descriptive-statistic/)

### Data Visualization

- [Overview of various plot types](https://python-graph-gallery.com/)
- [Data visualization course on Kaggle](https://www.kaggle.com/learn/data-visualization)
- [Storytelling Through Data Visualization course on Dataquest](https://app.dataquest.io/course/storytelling-data-visualization)

### Univariate Analysis

#### 1. Anomalies in data

- [A comprehensive introduction to anomaly detection](https://www.datacamp.com/tutorial/introduction-to-anomaly-detection)
- [Median absolute deviation (MAD)](https://medium.com/james-blogs/outliers-make-us-go-mad-univariate-outlier-detection-b3a72f1ea8c7)

#### 2. Gaps in data

- Code examples with Pandas [40 mins]: [video 1](https://www.youtube.com/watch?v=EaGbS7eWSs0), [video 2](https://www.youtube.com/watch?v=XOxABiMhG2U)
- [Article on handling missing data](http://ceur-ws.org/Vol-2136/10000108.pdf)

### Multivariate Analysis

#### 1. Continuous features: correlation coefficients

- [Pearson's correlation simply explained with Python code examples](https://benalexkeen.com/correlation-in-python/)
- [Pearson's, Cohen's, Spearman's rank, Kendall's rank correlations](https://www.statisticssolutions.com/free-resources/directory-of-statistical-analyses/correlation-pearson-kendall-spearman/)
- [Multicollinearity problem](https://statisticsbyjim.com/regression/multicollinearity-in-regression-analysis/)

#### 2. Discrete features: co-occurrences, crosstabs

- Crosstab explained: [article 1](https://pbpython.com/pandas-crosstab.html), [article 2](https://medium.com/@yangdustin5/quick-guide-to-pandas-pivot-table-crosstab-40798b33e367)

#### 3. Appendix: Data Visualization

- [Florence Nightingale polar area diagram](https://mathwomen.agnesscott.org/women/nightpiechart.htm)
- [John Snow's cholera mapping](https://www.theguardian.com/news/datablog/2013/mar/15/john-snow-cholera-map)
- [Tufte's Visualization principles](https://thedoublethink.com/tuftes-principles-for-visualizing-quantitative-information/)

---

## Theory: Data Preparation (DP) (6 hours)

### Data Preparation Concepts

- [Data Science Methodology 101 - Data Preparation Concepts (video)](https://www.youtube.com/watch?v=BiPzz1xZ0XI)
- [General description of data preparation procedure](https://machinelearningmastery.com/prepare-data-machine-learning-python-scikit-learn/)
- [optional] [Free course from Google AI - data preparation and feature engineering](https://developers.google.com/machine-learning/data-prep)

### Gaps in Data

- [Imputers in sklearn](https://scikit-learn.org/stable/api/sklearn.impute.html)
- [Article about different imputation strategies](https://scikit-learn.org/stable/modules/impute.html)

### Continuous Features (Standardization)

- How, why, and when to standardize data: [video 1](https://www.youtube.com/watch?v=ZRS9xCPfvrY) [2 mins], [article 1](https://humansofdata.atlan.com/2018/12/data-standardization/), [article 2](https://builtin.com/data-science/when-and-why-standardize-your-data), [article 3](https://towardsai.net/p/data-science/how-when-and-why-should-you-normalize-standardize-rescale-your-data-3f083def38ff), [article 4](https://www.analyticsvidhya.com/blog/2020/04/feature-scaling-machine-learning-normalization-standardization/)
- [Standardization (or mean removal and variance scaling)](https://scikit-learn.org/stable/modules/preprocessing.html#standardization-or-mean-removal-and-variance-scaling)

### Discrete Features (Encoding)

- [One-hot encoding vs label encoding](https://www.analyticsvidhya.com/blog/2020/03/one-hot-encoding-vs-label-encoding-using-scikit-learn/)
- [Category encoders library](http://contrib.scikit-learn.org/category_encoders/index.html)
- [Scikit-learn OrdinalEncoder](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.OrdinalEncoder.html#sklearn.preprocessing.OrdinalEncoder)
- [Scikit-learn OneHotEncoder](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.OneHotEncoder.html#sklearn.preprocessing.OneHotEncoder)

### Pipelines (optional)

- [Pipeline in Scikit-learn](https://scikit-learn.org/stable/modules/compose.html#combining-estimators)
- [Example: combining continuous and discrete preprocessing](https://scikit-learn.org/stable/auto_examples/compose/plot_column_transformer_mixed_types.html#sphx-glr-auto-examples-compose-plot-column-transformer-mixed-types-py)
- [Example: textual data preprocessing with Pipeline, FunctionTransformer, ColumnTransformer](https://scikit-learn.org/stable/auto_examples/compose/plot_column_transformer.html#sphx-glr-auto-examples-compose-plot-column-transformer-py)
- [FeatureUnion: composite feature spaces](https://scikit-learn.org/stable/modules/compose.html#featureunion-composite-feature-spaces)

---

## Theory: Regression (5 hr 30 min)

### Regression Overview

- [Regression in Machine Learning: Definition and Examples | Built In](https://builtin.com/data-science/regression-machine-learning)

### Linear Regression

- [Mathematics Hidden Behind Linear Regression](https://towardsdatascience.com/mathematics-hidden-behind-linear-regression-431fe4d11969)
- [Interpretable ML Book - Linear Models](https://christophm.github.io/interpretable-ml-book/limo.html)
- [video 1](https://www.youtube.com/watch?v=PaFPbb66DxQ) [9 min], [video 2](https://www.youtube.com/watch?v=3dhcmeOTZ_Q&t=35s) [4 min]

### Gradient Descent

- [Video 1](https://youtu.be/qg4PchTECck?si=kau7fBI5Lgb0kGo1) [4 mins], [video 2](https://youtu.be/sDv4f4s2SB8?si=WxA38LHuXQf13nF-) [23 mins]
- [d2l.ai - Gradient Descent](https://d2l.ai/chapter_optimization/gd.html)
- Batch GD, stochastic GD, mini-batch GD: [link 1](https://machinelearningmastery.com/gradient-descent-for-machine-learning/), [link 2](https://www.ruder.io/optimizing-gradient-descent/)

### Polynomial Regression

- [All You Need to Know About Polynomial Regression](https://www.analyticsvidhya.com/blog/2021/07/all-you-need-to-know-about-polynomial-regression/)
- [video](https://www.youtube.com/watch?v=QptI-vDle8Y) [9 min]

### K-Nearest Neighbors

- [KNN video](https://youtu.be/sTJApaBjong?si=gycuLY3cCYXMDnH4) [10 mins]

### Metrics

- [MAE, MSE, RMSE](https://machinelearningmastery.com/regression-metrics-for-machine-learning/)
- [R^2 - StatQuest video](https://www.youtube.com/watch?v=2AQKmw14mHM&ab_channel=StatQuestwithJoshStarmer) [11 mins]
- [Adjusted R^2](https://thestatsgeek.com/2013/10/28/r-squared-and-adjusted-r-squared/)
- Residual analysis: [link 1](https://stattrek.com/regression/residual-analysis), [link 2](https://medium.com/@HalderNilimesh/understanding-residual-plots-in-linear-regression-models-a-comprehensive-guide-with-examples-2fb5a60daf26)
- [MAPE](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.mean_absolute_percentage_error.html) | [MAPE wiki](https://en.wikipedia.org/wiki/Mean_absolute_percentage_error)

### Loss Functions

- [link 1](https://www.analyticsvidhya.com/blog/2019/08/detailed-guide-7-loss-functions-machine-learning-python-code/#Difference_Between_Loss_Function_and_Cost_Function), [link 2](https://heartbeat.comet.ml/5-regression-loss-functions-all-machine-learners-should-know-4fb140e9d4b0)
- [video](https://www.youtube.com/watch?v=QBbC3Cjsnjg) [8 min]

### Core ML Concepts

- [Model fitting](https://www.educative.io/answers/definition-model-fitting)
- Split: [train/test split](https://machinelearningmastery.com/train-test-split-for-evaluating-machine-learning-algorithms/), [validation](https://ruveydakardelcetin.medium.com/the-importance-of-splitting-datasets-into-training-validation-and-test-sets-417caaeae91d), [cross-validation](https://www.simplilearn.com/tutorials/machine-learning-tutorial/cross-validation) [25 mins], [leave-one-out](https://statology.org/leave-one-out-cross-validation/), [Time series train test split](https://medium.com/@mouadenna/time-series-splitting-techniques-ensuring-accurate-model-validation-5a3146db3088)
- [Under- and overfitting](https://youtu.be/EuBBz3bI-aA?si=aRSpNvSTcHTMYWGB) [6 mins]
- [Bias/variance tradeoff](https://ruveydakardelcetin.medium.com/the-importance-of-splitting-datasets-into-training-validation-and-test-sets-417caaeae91d)
- [Regularization](https://www.simplilearn.com/tutorials/machine-learning-tutorial/regularization-in-machine-learning) | [Lasso vs Ridge vs Elastic Net](https://www.geeksforgeeks.org/machine-learning/lasso-vs-ridge-vs-elastic-net-ml/)
- Hyperparameter tuning: [link 1](https://www.geeksforgeeks.org/hyperparameter-tuning/), [link 2](https://jakevdp.github.io/PythonDataScienceHandbook/05.03-hyperparameters-and-model-validation.html)
- [Model selection](https://statisticsbyjim.com/regression/model-specification-variable-selection/)

### More Advanced

- GLMs (concept, types): [link 1](https://christophm.github.io/interpretable-ml-book/extend-lm.html), [link 2 (Coursera)](https://www.coursera.org/articles/generalized-linear-models), [video 1](https://www.youtube.com/watch?v=6Nfv0Xr44y8) [5 min], [video 2](https://www.youtube.com/watch?v=i62gffPrZYA) [8 min]
- Robust regression (concept, models): [link 1](https://machinelearningmastery.com/robust-regression-for-machine-learning-in-python/), [link 2](https://scikit-learn.org/stable/modules/linear_model.html#different-scenario-and-useful-concepts), [video 1](https://www.youtube.com/watch?v=ddHpy0ptUvI) [27 min], [video 2](https://www.youtube.com/watch?v=Vf7oJ6z2LCc) [10 min]

---

## Workshop: Basic Engineering & EDA (3 hours)

- Workshop notebook: [Colab link](https://colab.research.google.com/drive/14spzrbtUztEHgBzJqBvHEVGHfSS39zNu#scrollTo=qsXuylkNue10)
- Workshop data: [download here](https://static.cdn.epam.com/uploads/583f9e4a37492715074c531dbd5abad2/ds/M1_workshop_data.zip)
- [M1_DS2023_EDA.pdf](https://learn.epam.com/static/files/713338ec-d8af-4305-86cd-b8aa6ac07ffd) (4.82 MB)

---

## Workshop: Regression (2 hr 30 min)

- [M2_regression_23.pdf](https://learn.epam.com/static/files/f0ed5762-310f-4b2f-908d-dd5a0fac16cb) (2.9 MB)
- Workshop data/notebook: [download here](https://static.cdn.epam.com/uploads/583f9e4a37492715074c531dbd5abad2/ds/M2_workshop_data.zip)

---

## Assignment (6 hours)

### Dataset
- [Dataset link](https://static.cdn.epam.com/uploads/583f9e4a37492715074c531dbd5abad2/ds/data.%20module%202.%20Regression.zip) - Air Quality dataset, Target: C6H6(GT), -200 indicates missing values

### Evaluation Criteria (100% total)

**1. Main part (60%)**

- EDA (20% max):
  - Univariate analysis: distribution, descriptive statistics, anomalies, omissions (5%)
  - Multivariate analysis: feature pairs, new features, correlation (15%)
- Data preparation (15% max):
  - Missing values, outliers handling with explanation (5%)
  - Categorical and numerical data preparation with explanation (5%)
  - Feature engineering with reasoning (5%)
- Modelling (15% max):
  - Baseline model - linear regression without regularization (5%)
  - Polynomial regression (5%)
  - Regularization (5%)
- Evaluation (10%):
  - Metrics chosen with reasoning (5%)
  - Residual analysis with conclusions (2%)
  - Feature importance (3%)

**2. Points for creativity (20%)**
- Research beyond main criteria, interesting insights, additional methods

**3. General criteria (20%)**
- Clear structure and informative visualizations (5%)
- Best clean-code practices (5%)
- Conclusions and findings for each section (10%)

---

## Check yourself topics
- Types of Data, Descriptive Statistics (mean, median, std)
- Data Visualization (matplotlib, plotly, distribution plots, histograms, boxplots, scatter plots)
- Data Preparation (quality, untidy data, missing data, encoding, transformation, scaling)
- Feature Engineering and Selection
- Regression problem (linear, polynomial), Gradient descent, KNN
- Metrics: MAE, MSE, RMSE, R^2, adj R^2, residual analysis, MAPE
- Loss function
- Core ML concepts: model fitting, splitting, cross-validation, under/overfitting, bias/variance, regularization, hyperparameter tuning, model selection

---

## Quizzes
- Quiz: EDA and Data Preparation (3 attempts, anti-cheating active)
- Quiz: Regression (3 attempts, anti-cheating active)
