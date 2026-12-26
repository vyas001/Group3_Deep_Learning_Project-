# Online Shoppers Purchasing Intention Prediction using ANN


## Project Overview

This project aims to predict whether an online shopping session will result in a purchase using an Artificial Neural Network (ANN). The model analyses customer browsing behaviour, website engagement and session characteristics to identify purchasing intention.

## Dataset

**Source:** [UCI Machine Learning Repository — Online Shoppers Purchasing Intention Dataset](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset)

| Attribute | Details |
|---|---|
| Records | 12,330 |
| Columns | 18 |
| Numerical features | 10 |
| Categorical features | 7 |
| Target variable | Revenue |
| Missing values | 0 |
| Duplicate records | 125 |
| Problem type | Binary Classification |

The target variable `Revenue` indicates whether a session resulted in a purchase. The dataset is imbalanced, with 15.47% purchasing sessions and 84.53% non-purchasing sessions.

## Team Members & Module Allocation

| Module | Responsibility | Contributor |
|---|---|---|
| 1 | Data Preparation & Exploratory Analysis | Devika |
| 2 | Base Neural Network Creation & Training | Felicia |
| 3 | Model Experimentation | Vyas |
| 4 | Evaluation Analysis & Data Visualization | Al Ameen |
| 5 | Model Persistence & GitHub Integration | Nikhil |

## Project Modules

### Module 1 — Data Preparation

- Data cleaning and exploratory data analysis.
- Categorical encoding and feature scaling.
- Class imbalance analysis.
- Training, validation and testing dataset preparation.

### Module 2 — Base Neural Network Creation & Training

- Design and train the baseline ANN.
- Configure layers, neurons, activation functions, optimizer and loss function.
- Implement dropout and early stopping.
- Record baseline evaluation metrics.

### Module 3 — Model Experimentation

- Experiment with different hidden layers and neuron counts.
- Compare activation functions and loss functions.
- Record and compare model performance across experiments.

### Module 4 — Evaluation Analysis & Data Visualization

- Compare baseline and experimental model performance.
- Visualize evaluation metrics and dataset characteristics.
- Identify the most relevant evaluation metric.
- Document findings and conclusions.

### Module 5 — Model Persistence & GitHub Integration

- Save and reload the trained model.
- Verify predictions using the saved model.
- Coordinate individual branches and resolve merge conflicts.
- Integrate all modules into the final Colab notebook.

Each module includes practical implementation and corresponding theoretical questions.



## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- PR-AUC
- Confusion Matrix

## GitHub Collaboration

Each contributor works on their respective branch. All modules will be merged into the `main` branch, preserving individual contributions and theoretical explanations in the final notebook.



---

Developed collaboratively by **Devika, Felicia, Vyas, Al Ameen and Nikhil** as part of the ICTAK Deep Learning programme.
