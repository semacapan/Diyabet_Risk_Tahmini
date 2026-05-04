# Machine Learning Classification Pipeline

This repository contains a comprehensive Machine Learning pipeline designed for classification tasks. The notebook demonstrates the end-to-end process from data preprocessing to model evaluation.

## 🚀 Features
- **Data Preprocessing**: Outlier detection, handling missing values using `SimpleImputer`, and feature scaling using `RobustScaler`.
- **Model Training**: Evaluates multiple machine learning models including:
  - Random Forest
  - XGBoost
  - LightGBM
  - Support Vector Classifier (SVC)
  - AdaBoost & Gradient Boosting
  - K-Nearest Neighbors (KNN)
  - Decision Trees & Naive Bayes
- **Hyperparameter Tuning**: Utilizes `GridSearchCV` to find the optimal parameters for models like Random Forest and XGBoost.
- **Model Evaluation**: Compares models using accuracy, precision, recall, F1-Score, and ROC-AUC scores. Visualization includes confusion matrices, ROC curves, and cross-validation comparisons.

## 📁 Files
- `proje_tam.ipynb`: The main Jupyter Notebook containing all the source code for the machine learning pipeline, data visualization, and evaluation metrics.

## 🛠️ Built With
- **Python 3**
- **Pandas** & **NumPy** for Data Manipulation
- **Scikit-Learn** for Machine Learning modeling
- **XGBoost** & **LightGBM** for advanced ensemble methods
- **Matplotlib** & **Seaborn** for Data Visualization

## ⚙️ Setup and Usage
1. Clone this repository to your local machine.
2. Install the necessary dependencies:
   ```bash
   pip install pandas numpy scikit-learn xgboost lightgbm matplotlib seaborn
   ```
3. Open `proje_tam.ipynb` in Jupyter Notebook or VS Code to run the cells sequentially and view the analysis.
