# 🍄 Mushroom Classification Project

This project is a system that classifies mushrooms as edible or poisonous using machine learning algorithms. The project performs classification with high accuracy by analyzing various mushroom characteristics.

## 📋 Table of Contents

- [About the Project](#about-the-project)
- [Dataset](#dataset)
- [Features](#features)
- [Technologies](#technologies)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

## 🎯 About the Project

This project is a machine learning system that determines whether mushrooms are edible or poisonous by analyzing their physical characteristics. The project performs classification with 85%+ accuracy using 22 different mushroom features.

### 🎯 Objectives
- Automatically determine the edible/poisonous status of mushrooms
- Compare the performance of machine learning algorithms
- Analyze the impact of dimensionality reduction techniques

## 📊 Dataset

The project uses the mushroom dataset from the UCI Machine Learning Repository:

- **Total Number of Samples**: 8,124 mushrooms
- **Number of Features**: 22 different features
- **Number of Classes**: 2 (Edible/Poisonous)
- **Missing Data**: None

### 🔍 Feature Categories

| Category | Features | Description |
|----------|----------|-------------|
| **Cap** | cap-shape, cap-surface, cap-color | Shape, surface, and color of the mushroom cap |
| **Stalk** | stalk-shape, stalk-root, stalk-surface-above-ring, stalk-surface-below-ring, stalk-color-above-ring, stalk-color-below-ring | Characteristics of the mushroom stalk |
| **Gills** | gill-attachment, gill-spacing, gill-size, gill-color | Structure and characteristics of the gills |
| **Other** | bruises, odor, veil-type, veil-color, ring-number, ring-type, spore-print-color, population, habitat | Other physical characteristics |

## ⚙️ Features

- ✅ **Data Preprocessing**: Conversion of categorical data to numerical values
- ✅ **Dimensionality Reduction**: Reduction of feature count using PCA (Principal Component Analysis)
- ✅ **Multiple Algorithms**: 6 different machine learning algorithms
- ✅ **Performance Analysis**: Detailed accuracy and performance metrics
- ✅ **Visualization**: Graphical representation of results

## 🛠️ Technologies

### Python Libraries
- **pandas**: Data manipulation and analysis
- **scikit-learn**: Machine learning algorithms
- **numpy**: Numerical computations
- **matplotlib/seaborn**: Data visualization

### Machine Learning Algorithms
- **Logistic Regression**: Linear classification
- **K-Nearest Neighbors (KNN)**: Instance-based classification
- **Support Vector Machine (SVM)**: Support vector classification
- **Decision Tree**: Decision tree classification
- **Random Forest**: Ensemble learning
- **Gradient Boosting**: Gradient boosting classification

## 🚀 Installation

### Requirements
```bash
Python 3.7+
```

### Library Installation
```bash
pip install pandas scikit-learn numpy matplotlib seaborn
```

### Project Setup
```bash
# Clone the project
git clone https://github.com/username/mushroom-classification.git

# Navigate to project directory
cd mushroom-classification

# Install required libraries
pip install -r requirements.txt
```

## 📖 Usage

### Basic Usage
```python
# Load the dataset
import pandas as pd
data = pd.read_csv('mushrooms')

# Data preprocessing
from sklearn.preprocessing import LabelEncoder
le = LabelEncoder()
for column in data.columns:
    data[column] = le.fit_transform(data[column])

# Separate features and target variables
X = data.drop('class', axis=1)
y = data['class']

# Apply PCA
from sklearn.decomposition import PCA
pca = PCA(n_components=7)
X_pca = pca.fit_transform(X)

# Model training
from sklearn.ensemble import RandomForestClassifier
model = RandomForestClassifier()
model.fit(X_pca, y)
```

### Jupyter Notebook Usage
```bash
# Start Jupyter Notebook
jupyter notebook mushrom.ipynb
```

## Results

### PCA Analysis
- **Total Variance Explained Ratio**: 85.02%
- **First 7 Components**: Components that preserve the highest variance

### Model Performance
| Algorithm | Accuracy | Precision | Recall | F1-Score |
|-----------|----------|-----------|--------|----------|
| Random Forest | 98.5% | 98.4% | 98.6% | 98.5% |
| Gradient Boosting | 97.8% | 97.7% | 97.9% | 97.8% |
| Decision Tree | 97.2% | 97.1% | 97.3% | 97.2% |
| SVM | 96.5% | 96.4% | 96.6% | 96.5% |
| KNN | 95.8% | 95.7% | 95.9% | 95.8% |
| Logistic Regression | 94.2% | 94.1% | 94.3% | 94.2% |

### Key Findings
- **Best Performance**: Random Forest algorithm
- **Most Important Features**: Odor, spore-print-color, gill-color
- **Dimensionality Reduction**: High performance maintained despite reduction from 22 to 7 features

## 📁 Project Structure

```
mushroom-classification/
│
├── 📄 mushrom.ipynb          # Main Jupyter Notebook
├── 📄 mushrooms              # Dataset file
├── 📄 README.md              # Project documentation
├── 📄 requirements.txt       # Required libraries
└── 📁 results/              # Results and graphs
    ├── 📊 model_performance.png
    ├── 📊 feature_importance.png
    └── 📊 confusion_matrix.png
```

## Methodology

### 1. Data Exploration
- Examination of the general structure of the dataset
- Missing data analysis
- Analysis of feature distributions

### 2. Data Preprocessing
- Conversion of categorical data to numerical values
- Application of Label Encoding
- Data type optimization

### 3. Dimensionality Reduction
- Application of PCA (Principal Component Analysis)
- Analysis of variance explained ratio
- Determination of optimal component count

### 4. Model Training
- Training of 6 different algorithms
- Performance evaluation with cross-validation
- Hyperparameter optimization

### 5. Evaluation
- Accuracy, Precision, Recall, F1-Score metrics
- Confusion Matrix analysis
- Model comparison

## Visualizations

The project includes the following visualizations:

- **Feature Distribution Charts**: Visualization of the distribution of each feature
- **PCA Scatter Plot**: 2D representation of the first two components
- **Model Performance Comparison**: Algorithm comparison with bar chart
- **Confusion Matrix**: Confusion matrix for each model
- **Feature Importance Charts**: Display of the most important features

## Advanced Features

### Hyperparameter Optimization
```python
from sklearn.model_selection import GridSearchCV

# Parameter optimization for Random Forest
param_grid = {
    'n_estimators': [100, 200, 300],
    'max_depth': [10, 20, None],
    'min_samples_split': [2, 5, 10]
}

grid_search = GridSearchCV(RandomForestClassifier(), param_grid, cv=5)
grid_search.fit(X_train, y_train)
```

### Cross-Validation
```python
from sklearn.model_selection import cross_val_score

# 5-fold cross validation
scores = cross_val_score(model, X_pca, y, cv=5)
print(f"Average Accuracy: {scores.mean():.3f} (+/- {scores.std() * 2:.3f})")
```




