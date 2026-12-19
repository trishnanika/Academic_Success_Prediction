# Student Academic Success Prediction Using Machine Learning

## Project Overview

This project explores student academic data to predict academic outcomes using machine learning. It aims to identify patterns in students' academic and demographic information and classify their outcomes into three categories: **Dropout, Enrolled, and Graduate**.

Both supervised and unsupervised machine learning techniques are applied to analyze the dataset, predict student outcomes, and discover groups with similar characteristics.

## Dataset

- **Dataset:** Academic Success Dataset
- **Original records:** 4,424
- **Features:** 24 input features after preprocessing
- **Target variable:** `Target`
- **Target classes:** Dropout, Enrolled, Graduate
- **Problem type:** Multiclass Classification and Unsupervised Clustering

## Data Preprocessing

The following preprocessing techniques were applied:

- Removed columns containing entirely missing values.
- Handled missing target values.
- Applied median imputation and standard scaling to numerical features.
- Applied most-frequent imputation and one-hot encoding to categorical features.
- Used a stratified 80/20 train-test split.

## Machine Learning Models

### Supervised Learning
Four classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree
3. K-Nearest Neighbors (KNN)
4. Neural Network (MLP Classifier)

### Unsupervised Learning
- **K-Means Clustering:** Applied to discover student groups based on their characteristics.
- Used silhouette scores to compare different cluster numbers and selected K = 2.

## Model Performance

| Model | Accuracy | Weighted F1 | Macro F1 | Macro AUC |
|---|---:|---:|---:|---:|
| Logistic Regression | 55.22% | **57.01%** | **52.33%** | **0.7484** |
| Decision Tree | 52.33% | 52.33% | 46.41% | 0.6035 |
| Neural Network | **62.77%** | 56.11% | 44.76% | 0.7437 |
| KNN | 53.33% | 51.52% | 44.25% | 0.6467 |

**Key Findings:**
- Neural Network achieved the highest accuracy of 62.77%.
- Logistic Regression achieved the highest Macro F1 and Macro AUC scores.
- The Neural Network struggled to identify the Enrolled category.
- K-Means produced a relatively low silhouette score, indicating weak cluster separation.

## Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Macro F1-score
- Confusion Matrix
- ROC Curve and AUC Score
- Silhouette Score for K-Means clustering

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/your-repository-name.git
   ```

2. Navigate to the project directory:

   ```bash
   cd your-repository-name
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

4. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open and run the project notebook.

## Conclusion

This project demonstrates how machine learning can be used to analyze student academic data and predict academic outcomes. While the Neural Network achieved the highest accuracy, Logistic Regression provided more balanced performance across the three classes. The project also highlights the challenges of missing data, categorical encoding, and class imbalance, emphasizing the importance of evaluating models using multiple performance metrics.

---

**Course:** CSE422 – Artificial Intelligence

**Project Type:** Machine Learning | Academic Data Analysis | Classification & Clustering
