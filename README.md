# Wellbeing & Nutrition Data Science Project

A comprehensive data science project that analyzes nutrition and health data to perform predictions and classifications using machine learning models.

## 📋 About the Project

This project uses daily nutrition habits and health status data to perform:
- Detailed analysis of nutrition data
- Prediction of health indicators
- Comparative performance analysis of different machine learning models
- Data visualization and statistical analyses

## 🛠️ Technologies Used

### Data Processing and Analysis
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations and array operations
- **SciPy**: Statistical analyses

### Data Visualization
- **Matplotlib**: Basic plotting and visualization
- **Seaborn**: Statistical data visualization

### Machine Learning
- **Scikit-learn**: 
  - Regression models: Linear Regression, Ridge, Lasso, Random Forest, Gradient Boosting, KNN, SVR
  - Classification models: Decision Tree, KNN, Naive Bayes, SVM, Random Forest, Gradient Boosting
  - Model evaluation metrics and cross-validation
  - Data preprocessing: StandardScaler, SimpleImputer
  - Pipeline structures

- **XGBoost**: Gradient boosting framework
- **LightGBM**: Fast and efficient gradient boosting

### Environment
- **Google Colab**: Cloud-based Jupyter notebook environment

## 📊 Datasets

The project uses the following datasets:
- **Nutrition Dataset**: Daily nutrition data (calories, protein, carbohydrates, fat, fiber, sugar, sodium, cholesterol, etc.)
- **Wellbeing Dataset**: Health and wellness indicators
- **Meals Dataset**: 14-day meal data for 5000 users
- **Wellbeing Dataset**: 14-day health status data for 5000 users

## 🎯 Project Features

### 1. Data Preprocessing
- Missing data analysis and imputation
- Data cleaning and transformation
- Feature engineering
- Data normalization and standardization

### 2. Exploratory Data Analysis (EDA)
- Statistical summaries of datasets
- Correlation analyses
- Distribution and trend analyses
- Data exploration through visualizations

### 3. Machine Learning Models

#### Regression Models
- Linear Regression
- Ridge Regression
- Lasso Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- K-Nearest Neighbors Regressor
- Support Vector Regressor (SVR)
- XGBoost Regressor
- LightGBM Regressor

#### Classification Models
- Decision Tree Classifier
- K-Nearest Neighbors Classifier
- Gaussian Naive Bayes
- Support Vector Classifier (SVC)
- Random Forest Classifier
- Gradient Boosting Classifier
- XGBoost Classifier
- LightGBM Classifier

### 4. Model Evaluation
- Model performance evaluation with cross-validation
- Hyperparameter optimization with GridSearchCV
- Regression metrics: MSE, MAE, R² Score
- Classification metrics: Accuracy, Precision, Recall, F1-Score
- Confusion Matrix analyses

## 📁 Project Structure

```
wellbeing_nutrition_data_science_project/
│
├── wellbeing_nutrition_data_science_project.ipynb  # Main Jupyter notebook
└── README.md                                        # Project documentation
```

## 🚀 Usage

1. Clone or download the project
2. Open it in Google Colab or Jupyter Notebook environment
3. Ensure required libraries are installed:
   ```python
   pip install pandas numpy matplotlib seaborn scikit-learn scipy xgboost lightgbm
   ```
4. Load the datasets (from Google Drive or local files)
5. Run the notebook cell by cell

## 📈 Results

The project compares the performance of different machine learning models to determine the best model and provides detailed analysis results.
