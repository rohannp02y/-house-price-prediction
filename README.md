# 🏠 House Price Prediction using XGBoost

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)
![XGBoost](https://img.shields.io/badge/XGBoost-Regressor-green)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

A machine learning project that predicts house prices in the Boston area using the **XGBoost Regressor** model. The model is trained on the classic Boston Housing dataset and achieves high accuracy in estimating median home values.

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset Features](#-dataset-features)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Results](#-results)
- [Predict Your Own House Price](#-predict-your-own-house-price)
- [License](#-license)

---

## 📌 Project Overview

This project uses the **Boston Housing Dataset** (506 samples, 13 features) to train an XGBoost regression model that predicts the **median value of owner-occupied homes** (in $1000s). The pipeline includes:

- Exploratory Data Analysis (EDA) with a correlation heatmap
- Train/test split (80/20)
- Model training with XGBoost
- Evaluation using R² Score and Mean Absolute Error
- Interactive user input for custom predictions

---

## 📊 Dataset Features

The dataset contains **13 input features** and **1 target variable (MEDV)**:

| Feature | Description |
|---------|-------------|
| **CRIM** | Per capita crime rate by town. Higher values indicate more crime in the area. |
| **ZN** | Proportion of residential land zoned for lots over 25,000 sq ft. Reflects how suburban/spacious a town is. |
| **INDUS** | Proportion of non-retail business acres per town. Higher values mean more industrial presence. |
| **CHAS** | Charles River dummy variable — `1` if the tract bounds the Charles River, `0` otherwise. River-adjacent properties tend to be valued higher. |
| **NOX** | Nitric oxides concentration (parts per 10 million). A measure of air pollution. |
| **RM** | Average number of rooms per dwelling. One of the strongest predictors of house price. |
| **AGE** | Proportion of owner-occupied units built prior to 1940. Higher values indicate older neighbourhoods. |
| **DIS** | Weighted distances to five Boston employment centres. Shorter distances are generally preferred. |
| **RAD** | Index of accessibility to radial highways. Higher values mean better highway access. |
| **TAX** | Full-value property-tax rate per $10,000. Higher taxes can reduce effective property value. |
| **PTRATIO** | Pupil-teacher ratio by town. Lower values indicate better school resources. |
| **B** | `1000(Bk - 0.63)²` where Bk is the proportion of Black residents by town. |
| **LSTAT** | Percentage of lower-status population. Strongly negatively correlated with house price. |
| **MEDV** *(target)* | Median value of owner-occupied homes in $1000s. This is what the model predicts. |

---

## 📁 Project Structure

```
house-price-prediction/
│
├── house_price_prediction.ipynb   # Main Jupyter notebook
├── housing.csv                    # Dataset
├── requirements.txt               # Python dependencies
└── README.md                      # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- pip

### Installation

1. **Clone the repository**
   ```bash
   git clone https://raw.githubusercontent.com/rohannp02y/-house-price-prediction/main/angioneurotic/price_prediction_house_2.1.zip
   cd house-price-prediction
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook house_price_prediction.ipynb
   ```

> **Google Colab users:** Upload `housing.csv` to your Colab session and update the file path in the notebook to `/content/housing.csv`.

---

## 📈 Results

| Metric | Training Set | Test Set |
|--------|-------------|----------|
| R² Score | ~0.99 | ~0.90+ |
| Mean Absolute Error | Low | Low |

The scatter plot of Actual vs Predicted Prices confirms the model learns the data pattern effectively with minimal deviation.

---

## 🔮 Predict Your Own House Price

At the end of the notebook, there is an **interactive input section** where you can fill in your own values for each feature and get an instant price prediction:

```python
input_data = {
    'CRIM':    0.00632,   # Crime rate
    'ZN':      18.0,      # Residential land zone %
    'INDUS':   2.31,      # Industrial acres %
    'CHAS':    0,         # Near Charles River? (1/0)
    'NOX':     0.538,     # Air pollution level
    'RM':      6.575,     # Avg rooms per house
    'AGE':     65.2,      # % old buildings
    'DIS':     4.09,      # Distance to employment
    'RAD':     1,         # Highway accessibility
    'TAX':     296.0,     # Property tax rate
    'PTRATIO': 15.3,      # Pupil-teacher ratio
    'B':       396.9,     # B statistic
    'LSTAT':   4.98       # % lower status population
}
```

Run the cell to see:
```
========================================
  Predicted House Price: $24,000.00
========================================
```

---

## 🛠 Tech Stack

- **Python** — Core language
- **Pandas / NumPy** — Data manipulation
- **Matplotlib / Seaborn** — Visualisation
- **scikit-learn** — Train/test split, evaluation metrics
- **XGBoost** — Gradient boosting regression model

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

> Made with ❤️ | Feel free to fork, star ⭐, and contribute!
# -house-price-prediction
# -house-price-prediction
# -house-price-prediction
