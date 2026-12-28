# Module 2: Classification

**Period:** Nov 23 - Nov 29, 2026

## Contents
- Classification problem
- Models: SVM, Logistic Regression, KNN
- Classification metrics and loss functions
- Binary, Multiclass and Multilabel cases
- Dimensionality reduction

---

## Example of work on the previous module

- [Regression-1-answer.ipynb](https://learn.epam.com/static/files/12ea0d0c-3b86-40eb-97d9-d4a3543bc204) (3.46 MB)

---

## Survey

- [Module EDA, Data Preparation and Regression - survey](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=0HIbtJ9OJkyKaflJ82fJHSFVAdYy-uxGo2ZoedqwcYJUNktOOEQ2QVI1VzhBQldXOUU5RjNJUU1QUi4u)

---

## Theory: Classification (4 hours)

### 1. Classification task

- [Classification in Machine Learning: An Introduction](https://www.datacamp.com/blog/classification-machine-learning) [30 min]
- [Getting started with Classification](https://www.geeksforgeeks.org/machine-learning/getting-started-with-classification/) [10 mins]
- [video] [Intro to Classification Problems](https://www.youtube.com/watch?v=ju3J7iRy6xI&list=PLoROMvodv4rOzrYsAxzQyHb8n_RWNuS1e&index=16) [10 mins]

### 2. Binary Classification

- [SpotIntelligence: Practical Guide to Binary Classification](https://spotintelligence.com/2023/10/09/binary-classification/) [30 mins]

### 3. Core Models

#### 3.1 Logistic Regression

- [Logistic Regression: Definition, Use Cases, Implementation](https://www.v7labs.com/blog/logistic-regression) [20 mins]
- [A Deep Understanding of Logistic Regression](https://medium.com/@premvardhankumar/a-deep-understanding-of-logistic-regression-with-geometric-probabilistic-and-loss-minimization-2ced042bdcc7) [30 mins]
- Videos: [StatQuest - Logistic Regression](https://www.youtube.com/watch?v=yIYKR4sgzI8) [9 mins], [Logistic Regression](https://www.youtube.com/watch?v=kr_Be9NVXOM&list=PLoROMvodv4rOzrYsAxzQyHb8n_RWNuS1e&index=16) [9 mins]
- [Scikit-learn: LogisticRegression Docs](https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression) [10 mins]

#### 3.2 Support Vector Machines (SVM)

- [SVM Clearly Explained: A Python Tutorial for Classification Problems](https://towardsdatascience.com/support-vector-machines-svm-clearly-explained-a-python-tutorial-for-classification-problems-29c539f3ad8/) [12 mins]
- Videos StatQuest: [SVMs Explained](https://www.youtube.com/watch?v=efR1C6CvhmE) [20 mins] + [part2](https://www.youtube.com/watch?v=Toet3EiSFcM) [7 min] + [part3](https://www.youtube.com/watch?v=Qc5IyLW_hns) [15 min]
- Videos: [Optimal Hyperplanes for Decision](https://www.youtube.com/watch?v=Op0OyOuDjcQ&list=PLoROMvodv4rOzrYsAxzQyHb8n_RWNuS1e&index=62) [12 mins], [Feature Expansion i.e. Kernel Trick](https://www.youtube.com/watch?v=02icdqOJsH4&list=PLoROMvodv4rOzrYsAxzQyHb8n_RWNuS1e&index=64) [15 mins]
- [Scikit-learn: SVM Guide](https://scikit-learn.org/stable/modules/svm.html) [20 mins]

#### 3.3 k-Nearest Neighbors (KNN)

- [What is the KNN algorithm?](https://www.ibm.com/think/topics/knn) [20 mins]
- Videos: [StatQuest KNN](https://www.youtube.com/watch?v=HVXime0nQeI) [5 min], [Comparing machine learning models in scikit-learn](https://www.youtube.com/watch?v=0pP4EwWJgIU) [25 mins]
- [Scikit-learn: KNN Classifier](https://scikit-learn.org/stable/modules/neighbors.html#classification) [15 mins]

#### 3.4 Naive Bayes Classifier

- [Naive Bayes Classifier](https://towardsdatascience.com/naive-bayes-classifier-81d512f50a7c) [4 mins]
- Video: [Naive Bayes, Clearly Explained!!!](https://www.youtube.com/watch?v=O2L2Uv9pdDA) [15 mins]
- [Scikit-learn: Naive Bayes Overview](https://scikit-learn.org/stable/modules/naive_bayes.html) [10 mins]

### 4. Loss Functions

- [What Is Cross-Entropy Loss Function?](https://365datascience.com/tutorials/machine-learning-tutorials/cross-entropy-loss/) [5 min]
- [How did Binary Cross-Entropy Loss Come into Existence](https://towardsai.com/p/l/how-did-binary-cross-entropy-loss-come-into-existence) [10 mins]
- [Binary Cross-Entropy / Log Loss - video](https://www.youtube.com/watch?v=DPSXVJF5jIs) [5 mins]
- [Classification Loss Functions in Machine Learning](https://www.geeksforgeeks.org/machine-learning/ml-common-loss-functions/#classification-loss-functions-in-machine-learning) [15 mins]
- [Kaggle: loss functions visualization](https://www.kaggle.com/code/nghihuynh/understanding-loss-functions-for-classification/notebook) [15 mins]

### 5. Evaluation Metrics

#### 5.0 Classification threshold

- [Tuning the decision threshold for class prediction](https://scikit-learn.org/stable/modules/classification_threshold.html) [10 mins]
- [Classification threshold](https://www.iguazio.com/glossary/classification-threshold/) [10 mins]

#### 5.1 Confusion Matrix

- [Scikit-learn: Confusion Matrix Docs](https://scikit-learn.org/stable/modules/model_evaluation.html#confusion-matrix) [5 mins]
- [What is a confusion matrix?](https://www.evidentlyai.com/classification-metrics/confusion-matrix) [30 mins]

#### 5.2 Accuracy, Precision, Recall, F1/F-beta

- [Accuracy vs. precision vs. recall in machine learning: what's the difference?](https://www.evidentlyai.com/classification-metrics/accuracy-precision-recall) [20 mins]
- [F1 and F_beta](https://towardsai.net/p/l/f1-to-f-beta) | [Beyond the F-1 score: A look at the F-beta score](https://medium.com/@douglaspsteen/beyond-the-f-1-score-a-look-at-the-f-beta-score-3743ac2ef6e3) [15 min]
- Scikit-learn: [Classification metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#classification-metrics) [20 mins]

#### 5.3 ROC & AUC

- [Explain the ROC curve and ROC AUC score](https://www.evidentlyai.com/classification-metrics/explain-roc-curve) [30 mins]
- Video: [StatQuest - ROC and AUC Explained](https://www.youtube.com/watch?v=4jRBRDbJemM) [15 min]
- [Scikit-learn ROC Docs](https://scikit-learn.org/stable/auto_examples/model_selection/plot_roc.html) [15 min]

#### 5.4 PR-Curve (Precision-Recall Curve)

- [Precision-Recall Curves](https://medium.com/@douglaspsteen/precision-recall-curves-d32e5b290248) [10 mins]
- [Scikit-learn: Precision-Recall Curves](https://scikit-learn.org/stable/auto_examples/model_selection/plot_precision_recall.html) [10 mins]

### 6. Imbalanced Datasets

- [5 Techniques to Handle Imbalanced Data For a Classification Problem](https://www.analyticsvidhya.com/blog/2021/06/5-techniques-to-handle-imbalanced-data-for-a-classification-problem/) [10 mins]
- [SMOTE for Imbalanced Classification with Python](https://www.analyticsvidhya.com/blog/2020/10/overcoming-class-imbalance-using-smote-techniques/) [20 mins]
- [7 Techniques to Handle Imbalanced Data](https://www.kdnuggets.com/2017/06/7-techniques-handle-imbalanced-data.html) [10 mins]

### 7. Multiclass & Multilabel Classification

- [Scikit-learn: Multiclass and Multilabel Overview](https://scikit-learn.org/stable/modules/multiclass.html) [15 mins]
- [Go Beyond Binary Classification with Multi-Class and Multi-Label Models](https://www.dataknowsall.com/multiclass.html) [10 mins]
- [How to Solve a Multi Class Classification Problem with Python](https://www.projectpro.io/article/multi-class-classification-python-example/547) [30 mins]
- [An introduction to MultiLabel classification](https://www.geeksforgeeks.org/an-introduction-to-multilabel-classification/?ref=gcse) [10 mins]

### 8. Micro vs. Macro Averaging

- [Scikit-learn Metrics Averaging Docs](https://scikit-learn.org/stable/modules/model_evaluation.html#classification-metrics) [10 mins]
- [Accuracy, precision, and recall in multi-class classification](https://www.evidentlyai.com/classification-metrics/multi-class-metrics) [20 mins]

### 9. Probability Calibration

- [Scikit-learn: Probability Calibration Guide](https://scikit-learn.org/stable/modules/calibration.html) [15 mins]
- [Model Calibration Explained: A Visual Guide With Code Examples For Beginners](https://towardsdatascience.com/model-calibration-explained-a-visual-guide-with-code-examples-for-beginners-55f368bafe72/) [20 mins]

---

## Theory: Dimensionality Reduction (DR) (additional, 3 hours)

### Dimensionality reduction (DR)

- [Dimensionality Reduction - video](https://www.youtube.com/watch?v=3uxOyk-SczU) - small video with example
- [Lecture 46 - Dimensionality Reduction - Introduction | Stanford University](https://www.youtube.com/watch?v=yLdOS6xyM_Q)

### PCA

- [StatQuest: Principal Component Analysis (PCA), Step-by-Step](https://www.youtube.com/watch?v=FgakZw6K1QQ)
- [Principal Component Analysis (PCA) - Udacity](https://www.youtube.com/watch?v=g-Hb26agBFg)
- [How to choose the number of components when working with PCA](https://mikulskibartosz.name/pca-how-to-choose-the-number-of-components)

### t-SNE

- [DataCamp blog post about t-SNE](https://www.datacamp.com/community/tutorials/introduction-t-sne)
- [Original research paper](http://www.jmlr.org/papers/volume9/vandermaaten08a/vandermaaten08a.pdf)

### Additional DR

- [Generalization of PCA to categorical and numerical data](https://towardsdatascience.com/famd-how-to-generalize-pca-to-categorical-and-numerical-data-2ddbeb2b9210/)
- [prince](https://github.com/MaxHalford/prince) - python library with many DR techniques

### 1. SVD

- [SVD for DR in Python](https://machinelearningmastery.com/singular-value-decomposition-for-dimensionality-reduction-in-python/)
- [Lecture 47 - Singular Value Decomposition | Stanford University](https://www.youtube.com/watch?v=P5mlg91as1c&t)
- [Singular Value Decomposition (SVD) & Principal Component Analysis (PCA)](https://jonathan-hui.medium.com/machine-learning-singular-value-decomposition-svd-principal-component-analysis-pca-1d45e885e491)
- [SVD video series](https://www.youtube.com/watch?v=gXbThCXjZFM&list=PLMrJAkhIeNNSVjnsviglFoY2nXildDCcv) [7 min]
- [How does Netflix recommend movies? Matrix Factorization](https://www.youtube.com/watch?v=ZspR5PZemcs)

### 2. UMAP

- [UMAP documentation](https://umap-learn.readthedocs.io/en/latest/)
- [UMAP paper](https://arxiv.org/abs/1802.03426)

### 3. NMF

- [eta 50 mins] [Video 1](https://www.youtube.com/watch?v=o4pPTwsd-5M), [video 2](https://www.youtube.com/watch?v=UQGEB3Q5-fQ), [video 3](https://www.youtube.com/watch?v=EKvh4ANUHWM)
- Scikit-learn: [NMF docs](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.NMF.html?highlight=nmf#sklearn.decomposition.NMF), [Topics extraction with NMF & LDA](https://scikit-learn.org/stable/auto_examples/applications/plot_topics_extraction_with_nmf_lda.html#sphx-glr-auto-examples-applications-plot-topics-extraction-with-nmf-lda-py)

---

## Workshop (2 hr 30 min)

- [M3_Classification_lw.pdf](https://learn.epam.com/static/files/28190e42-186f-425b-ac1d-a6c340d6b20f) (2.66 MB)
- Workshop notebook/data: [download here](https://static.cdn.epam.com/uploads/583f9e4a37492715074c531dbd5abad2/ds/M3_workshop_data.zip)

---

## Assignment (5 hours)

### Dataset
- [Dataset link](https://static.cdn.epam.com/uploads/583f9e4a37492715074c531dbd5abad2/ds/data.%20module%203.%20Classification.zip) - weatherAUS dataset, Target: RainTomorrow

### Evaluation Criteria (100% total)

**1. Main part (60%)**

- EDA: Univariate and multivariate analysis with conclusions (5%)
- Data preparation: missing values, normalization, encoding with comments (5%)
- Metrics chosen with reasoning (3%)
- Modeling (max 27%):
  - Logistic Regression (max 10%): training/eval/tuning (5%), coefficients interpretation & feature importance (2%), threshold analysis (3%)
  - KNN (max 7%): training/eval/tuning (5%), effect of different K values (2%)
  - Naive Bayes: training/eval/tuning (5%)
  - SVM: training/eval/tuning (5%)
- ROC curve and AUC for each model (5%)
- Handling Imbalanced Data (max 10%): under-sampling & oversampling (5%), weighting & stratification (5%)
- Comprehensive Model Evaluation (max 5%): model vs model comparison, base vs modified comparison

**2. Points for creativity (20%)**
- Research beyond main criteria, interesting insights, additional methods

**3. General criteria (20%)**
- Clear structure and informative visualizations (5%)
- Best clean-code practices (5%)
- Conclusions and findings for each section (10%)

---

## Check yourself topics
- Classification task, Binary classification
- Models: SVM (decision boundary, kernel trick), Logistic regression (sigmoid func), KNN, Naive Bayes classifier
- Loss function (Cross-entropy, Gini)
- Metrics: confusion matrix, accuracy/precision/recall, F1/F-beta, ROC/ROC-AUC, PR-curve
- Imbalance case: under/over-sampling, weighting
- Multiclass and Multilabel classification
- Micro- and macro-averaging
- Probability calibration
- Dimensionality Reduction (PCA, t-SNE)

---

## Quiz: Classification
- 3 attempts allowed
- Anti-cheating active
