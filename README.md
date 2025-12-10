---

# Fraud Detection Using Machine Learning (94% Accuracy)

This repository contains a complete end-to-end **Fraud Detection System**. The goal of the project is to identify fraudulent financial transactions using a machine learning classification model.

The project covers the full data science pipeline—from raw data preprocessing to feature engineering, model building, hyperparameter tuning, and final model evaluation. The final model achieved an impressive **94% accuracy** in detecting fraud cases.

This project is ideal for anyone who wants to understand how machine learning is applied in real-world fraud detection scenarios.

---

## Key Features

* Complete fraud detection ML pipeline implemented from scratch
* Achieved **94% accuracy** on test data
* Robust preprocessing workflow
* Exploratory Data Analysis (EDA) to understand data patterns
* Feature engineering for improved model performance
* Model building using Scikit-learn
* Evaluation using accuracy, precision, recall, F1-score, and confusion matrix
* Visualizations using Matplotlib & Seaborn
* Clean, modular, and easy-to-understand Python code

---

## Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib / Seaborn**
* **Scikit-learn**
* **Jupyter Notebook**

---

## Dataset

The dataset used in this project is publicly available on Kaggle:

**Dataset Source:**
[https://www.kaggle.com/datasets/amanalisiddiqui/fraud-detection-dataset?resource=download](https://www.kaggle.com/datasets/amanalisiddiqui/fraud-detection-dataset?resource=download)

All data rights belong to the original creator. This project only uses the dataset for educational and research purposes.

---

## Project Workflow

### 1. Load & Inspect Data

* Read CSV file using Pandas
* Check missing values, data imbalance, and overall structure

### 2. Data Preprocessing

* Handle missing values
* Detect and remove outliers (if needed)
* Feature scaling using StandardScaler
* Encode categorical variables

### 3. Exploratory Data Analysis (EDA)

* Fraud vs. non-fraud distribution
* Correlation analysis
* Visualization of key features

### 4. Feature Engineering

* Selected important numerical and categorical features
* Removed irrelevant or highly correlated columns
* Built additional derived features when meaningful

### 5. Model Selection & Training

* Tested multiple ML models including Logistic Regression, RandomForest, and Gradient Boosting
* Selected the best performing algorithm
* Performed hyperparameter tuning

### 6. Model Evaluation

* Achieved **94% accuracy**
* Evaluated:

  * Precision
  * Recall
  * F1-Score
  * Confusion Matrix
* Visualized performance metrics

---

## Results (Summary)

* Final model accuracy: **94%**
* Shows strong ability to detect fraudulent transactions
* Balanced performance across precision and recall

This demonstrates that machine learning models, when built with proper preprocessing and tuning, can significantly improve fraud detection systems.

---

## Project Structure

```
Fraud-Detection-ML/
│
├── data/                        
│   └── fraud_dataset.csv        # Kaggle dataset (not included)
│
├── notebook/
│   └── fraud_detection.ipynb    # Full Jupyter Notebook with code
│
├── src/
│   ├── preprocessing.py
│   ├── model_training.py
│   └── evaluation.py
│
├── README.md
└── requirements.txt
```

---

## How to Run the Project

1. Clone the repository:

```
git clone https://github.com/yourusername/Fraud-Detection-ML.git
```

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Run the Jupyter Notebook:

```
jupyter notebook
```

4. Open `fraud_detection.ipynb` to explore the full workflow.

---

## Author

This project was **entirely built and implemented by me**, from data preprocessing to model development and evaluation.

If you have suggestions or want to collaborate, feel free to reach out.

---

## License

This project is for educational and research purposes only.

