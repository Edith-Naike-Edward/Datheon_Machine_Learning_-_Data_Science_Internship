# Task 4: NLP Sentiment Classification

## Project Overview

This project focuses on developing a Natural Language Processing (NLP) pipeline to classify customer product reviews into three sentiment categories: positive, negative, and neutral.

The project was completed as part of the DATHEON Machine Learning & Data Science Internship. It demonstrates text preprocessing, feature extraction, supervised machine learning, model evaluation, and live sentiment prediction using Python.

## Dataset

The project uses the customer sentiment reviews dataset provided by DATHEON.

**Dataset URL:** https://www.datheon.in/datasets/sentiment_reviews.csv

The dataset contains three columns:

- `review_id`: Unique identifier for each review.
- `review_text`: Customer review text.
- `sentiment`: Sentiment label (positive, negative, or neutral).

The dataset contains 10 customer reviews.

## Technologies and Libraries

- **Python:** Programming language.
- **Pandas:** Data manipulation and analysis.
- **NumPy:** Numerical operations.
- **NLTK:** Text preprocessing, tokenization, stopword removal, and lemmatization.
- **Scikit-Learn:** TF-IDF vectorization, machine-learning pipelines, model training, and evaluation.
- **Matplotlib:** Data visualization.

## Project Workflow

### 1. Data Loading and Exploration

- Loaded the customer reviews dataset.
- Inspected the dataset structure and data types.
- Checked for missing values and duplicate records.
- Examined the distribution of positive, negative, and neutral reviews.

### 2. Text Preprocessing

The review text was cleaned and prepared for machine learning through:

- Lowercasing text.
- Removing HTML tags.
- Removing punctuation and special characters.
- Tokenization using NLTK.
- Stopword removal while preserving negation words such as "not", "no", "nor", and "never".
- Lemmatization using WordNetLemmatizer.

### 3. Feature Extraction

TF-IDF (Term Frequency–Inverse Document Frequency) was used to convert the cleaned text into numerical features.

The vectorizer was configured with:

`TfidfVectorizer(max_features=5000)`

The fitted vectorizer was incorporated into Scikit-Learn Pipelines to ensure consistent feature extraction during training and prediction.

### 4. Model Development

Two supervised machine-learning algorithms were implemented:

**Multinomial Naive Bayes**

A probabilistic classification algorithm commonly used for text classification tasks.

**Logistic Regression**

A supervised classification algorithm that estimates class probabilities using learned relationships between input features and target labels.

Both models were trained using the same training and testing split.

### 5. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Classification reports
- Confusion matrices

ROC curve evaluation was also considered. However, it was not reported as a valid performance measure because the test set contained only two negative examples and no positive or neutral examples.

### 6. Live Sentiment Prediction

A reusable `predict_sentiment()` function was developed to classify new customer reviews.

The function:

1. Accepts a customer review as input.
2. Applies the same preprocessing steps used during model training.
3. Passes the processed text through the trained Naive Bayes and Logistic Regression pipelines.
4. Returns the predicted sentiment from both models.

This allows users to test custom reviews without manually preprocessing the text.

## Model Performance

Both models achieved 0% accuracy on the two available test observations.

| Evaluation Metric | Multinomial Naive Bayes | Logistic Regression |
|---|---:|---:|
| Accuracy | 0.00 | 0.00 |
| Precision (weighted) | 0.00 | 0.00 |
| Recall (weighted) | 0.00 | 0.00 |
| F1-score (weighted) | 0.00 | 0.00 |

Both models incorrectly classified the two negative test reviews as positive.

## Dataset Limitations

The dataset contains only 10 reviews, with five positive, four negative, and one neutral example.

After the train-test split, eight observations were used for training and two for testing.

These limitations affect the reliability of model evaluation:

- The small training set provides insufficient examples for learning generalizable sentiment patterns.
- The neutral class is represented by only one observation.
- The test set contains only negative examples.
- The evaluation results are highly sensitive to individual predictions.
- Meaningful ROC-AUC evaluation cannot be performed with the available test set.

Consequently, the reported metrics should be interpreted cautiously and should not be considered evidence of reliable real-world classification performance.

## Recommendations for Improvement

- Use a larger and more representative labelled sentiment dataset.
- Increase the number of examples for all three sentiment classes.
- Apply stratified splitting when sufficient examples are available.
- Explore additional text preprocessing and feature extraction techniques.
- Perform cross-validation and more comprehensive model evaluation.
- Reassess ROC-AUC performance using a representative test set containing all sentiment classes.

## Conclusion

This project demonstrated the implementation of an end-to-end NLP sentiment classification workflow, from raw customer reviews to automated sentiment predictions.

Through text preprocessing, TF-IDF feature extraction, and the implementation of Multinomial Naive Bayes and Logistic Regression, the project provided practical experience in applying machine learning to unstructured text data.

A reusable live prediction function was also developed to classify custom customer reviews using both trained models.

Although the models achieved 0% accuracy on the available test set, the project highlighted the importance of dataset size, class representation, and appropriate evaluation when developing reliable NLP classification systems.

## How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project folder

```bash
cd Datheon_Machine_Learning_\\&_Data_Science_Internship/Task_4_NLP_Sentiment_Classification
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib scikit-learn nltk jupyterlab
```

### 4. Download required NLTK resources

Run the following in a Python notebook:

```python
import nltk

nltk.download('punkt')
nltk.download('punkt_tab')
nltk.download('stopwords')
nltk.download('wordnet')
nltk.download('omw-1.4')
```

### 5. Launch JupyterLab

```bash
jupyter lab
```

Open `NLP_Sentiment_Classification.ipynb` and execute the notebook cells sequentially.

## Skills Demonstrated

- Python programming
- Natural Language Processing
- Text preprocessing
- Tokenization and lemmatization
- TF-IDF feature extraction
- Multinomial Naive Bayes
- Logistic Regression
- Machine-learning pipelines
- Model evaluation
- Sentiment classification
