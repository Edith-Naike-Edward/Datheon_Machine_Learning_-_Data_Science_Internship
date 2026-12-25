# DATHEON Machine Learning & Data Science Internship

## Overview

This repository contains projects completed as part of the DATHEON Machine Learning & Data Science Internship.

The projects demonstrate practical applications of data analysis, data preprocessing, machine learning, model development, evaluation, and visualization using Python.

The repository is organized into separate folders for each completed internship task.

## Repository Structure

```text
Datheon_Machine_Learning_&_Data_Science_Internship/
│
├── README.md
│
├── Task_1_Iris_Classification/
│   ├── iris_classification.ipynb
│   └── visualizations/
│
└── Task_4_NLP_Sentiment_Classification/
    ├── NLP_Sentiment_Classification.ipynb
    └── visualizations/
```

## Projects

### Task 1: Iris Flower Classification

**Objective:** Develop a multi-class classification system to predict Iris flower species based on their physical measurements.

**Dataset:** Iris dataset from Seaborn.

**Machine Learning Algorithms:**
- Logistic Regression
- Decision Tree Classifier

**Key Activities:**
- Data loading and exploratory data analysis.
- Data preprocessing and feature scaling.
- Training and testing classification models.
- Model evaluation using accuracy, precision, recall, and F1-score.
- Confusion matrices and decision boundary visualizations.

**Results:**

Both models achieved 93.33% accuracy on the test dataset.

| Evaluation Metric | Logistic Regression | Decision Tree |
|---|---:|---:|
| Accuracy | 93.33% | 93.33% |
| Weighted Precision | 93.33% | 93.33% |
| Weighted Recall | 93.33% | 93.33% |
| Weighted F1-score | 93.33% | 93.33% |

[View Task 1 Project](./Task_1_Iris_Classification/)

### Task 4: NLP Sentiment Classification

**Objective:** Develop a Natural Language Processing pipeline to classify customer reviews into positive, negative, and neutral sentiments.

**Dataset:** DATHEON customer sentiment reviews dataset.

**Machine Learning Algorithms:**
- Multinomial Naive Bayes
- Logistic Regression

**Key Activities:**
- Text cleaning and preprocessing.
- HTML tag and punctuation removal.
- Tokenization, stopword removal, and lemmatization.
- TF-IDF feature extraction.
- Training and evaluation of classification models.
- Confusion matrix analysis.
- Development of a reusable `predict_sentiment()` function for custom reviews.

**Results:**

Both models achieved 0% accuracy on the two available test observations. Both negative reviews were incorrectly classified as positive.

The dataset contained only 10 reviews, limiting the reliability and generalizability of the evaluation. ROC-AUC evaluation was not reported because the test set did not contain examples from all sentiment classes.

[View Task 4 Project](./Task_4_NLP_Sentiment_Classification/)

## Technologies and Libraries

The projects use the following technologies:

- Python
- JupyterLab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- NLTK

## Skills Demonstrated

- Python programming
- Data cleaning and preprocessing
- Exploratory Data Analysis
- Data visualization
- Supervised machine learning
- Multi-class classification
- Natural Language Processing
- Feature extraction using TF-IDF
- Model training and evaluation
- Scikit-Learn Pipelines

## Getting Started

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the repository

```bash
cd Datheon_Machine_Learning_\&_Data_Science_Internship
```

### 3. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn nltk jupyterlab
```

### 4. Launch JupyterLab

```bash
jupyter lab
```

Open the notebook in the relevant project folder and execute the cells sequentially.

**Note:** The NLP notebook also requires the relevant NLTK language resources to be downloaded before running its preprocessing cells.

## Author
Edith Edward: Machine Learning & Data Science Internship Projects  
DATHEON
