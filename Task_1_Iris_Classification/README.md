# Iris Flower Classification using Machine Learning

## Project Overview

This project implements a multi-class machine-learning classification system to predict the species of an Iris flower based on its physical measurements.

The project was completed as part of the DATHEON Machine Learning and Data Science Internship. It explores the application of supervised machine learning algorithms, exploratory data analysis, data preprocessing, model training, and performance evaluation.

Two classification algorithms were implemented and compared:

- Logistic Regression
- Decision Tree Classifier

The objective was to train models that could accurately distinguish between three Iris species using their flower measurements.

## Dataset

The project uses the classic Iris dataset available through Seaborn.

The dataset contains three flower species:

- Setosa
- Versicolor
- Virginica

Four numerical features are used for classification:

| Feature | Description |
|---|---|
| Sepal length | Length of the sepal |
| Sepal width | Width of the sepal |
| Petal length | Length of the petal |
| Petal width | Width of the petal |

The dataset contains 150 observations, with 50 samples representing each species.

## Technologies and Libraries

The project was implemented using Python and the following libraries:

- **Pandas:** Data manipulation and analysis.
- **NumPy:** Numerical computations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Exploratory data analysis and statistical visualizations.
- **Scikit-Learn:** Data preprocessing, model training, and evaluation.

## Project Workflow

### 1. Data Loading and Exploration

The Iris dataset was loaded and inspected to understand its structure, features, and target classes.

Exploratory Data Analysis (EDA) was performed using:

- Dataset inspection and descriptive statistics.
- Pairplots to examine relationships between flower measurements.
- Correlation heatmaps to identify relationships among numerical features.

### 2. Data Preprocessing

The dataset was prepared for machine-learning model development.

The preprocessing stage included:

- Separating input features from the target variable.
- Splitting the dataset into training and testing sets using an 80/20 split.
- Applying stratification to preserve class proportions.
- Using StandardScaler within a Scikit-Learn Pipeline for Logistic Regression.

### 3. Model Development

Two supervised learning algorithms were trained:

**Logistic Regression**

A classification algorithm that estimates the probability of an observation belonging to a particular class.

**Decision Tree Classifier**

A tree-based algorithm that learns decision rules from the input features to classify observations.

Both models were trained and evaluated using the same training and testing split.

### 4. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Classification reports
- Confusion matrices

Visualizations were also developed to examine the decision boundaries of the models using petal length and petal width.

## Model Performance

Both models achieved the same performance on the test dataset.

| Evaluation Metric | Logistic Regression | Decision Tree |
|---|---:|---:|
| Accuracy | 93.33% | 93.33% |
| Weighted Precision | 93.33% | 93.33% |
| Weighted Recall | 93.33% | 93.33% |
| Weighted F1-score | 93.33% | 93.33% |

Both models correctly classified 28 out of the 30 test observations.

The classification reports showed the following class-level results:

| Species | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Setosa | 1.00 | 1.00 | 1.00 |
| Versicolor | 0.90 | 0.90 | 0.90 |
| Virginica | 0.90 | 0.90 | 0.90 |

Each class had 10 observations in the test set.

## Visualizations

The project includes:

- Pairplots showing relationships between Iris measurements.
- Correlation heatmap illustrating feature correlations.
- Confusion matrices for both classification algorithms.
- Two-dimensional decision boundary visualizations using petal length and petal width.

## Key Findings

- Both Logistic Regression and Decision Tree achieved 93.33% accuracy on the test dataset.
- Setosa was classified correctly across all 10 test observations.
- Both models achieved 90% recall and F1-score for Versicolor and Virginica.
- Petal measurements provided useful information for distinguishing between the Iris species.
- Both algorithms produced identical predictions on the selected test split.

## Conclusion

This project demonstrated the implementation of a complete supervised machine-learning workflow for multi-class classification.

Through exploratory data analysis, data preprocessing, model development, and evaluation, I gained practical experience in building and comparing machine-learning models using Scikit-Learn.

Both Logistic Regression and Decision Tree achieved 93.33% accuracy, demonstrating their ability to classify Iris species using the selected flower measurements.

The project strengthened my understanding of classification algorithms, model evaluation, feature relationships, and data visualization.

## Limitations and Future Improvements

- The models were evaluated using one train-test split. Further evaluation using cross-validation could provide a more robust estimate of model performance.
- Additional experiments could explore hyperparameter tuning and alternative classification algorithms.
- Further feature analysis could investigate how different combinations of flower measurements influence classification performance.

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Navigate to the project directory:

   ```bash
   cd YOUR_PROJECT_DIRECTORY
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

4. Launch Jupyter Notebook or JupyterLab:

   ```bash
   jupyter lab
   ```

5. Open the Iris classification notebook and run the cells sequentially.

## Skills Demonstrated

- Python programming
- Data cleaning and preprocessing
- Exploratory Data Analysis
- Data visualization
- Supervised machine learning
- Multi-class classification
- Logistic Regression
- Decision Tree Classification
- Model evaluation
- Scikit-Learn Pipelines
