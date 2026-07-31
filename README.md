# 🚗 Ford Car Price Predictor

[![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-blue)](https://www.kaggle.com/code/sheharyarsarmad/ford-car-price-prediction)
[![GitHub](https://img.shields.io/badge/GitHub-Repo-green)](https://github.com/Sheharyar-Sarmad/Car-Price-Predictor-Mode)
[![Python](https://img.shields.io/badge/Python-3.8+-yellow)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-red)](LICENSE)

Predicting used Ford car prices with **84.5% accuracy** using Linear Regression — on the first try!

---

## 📊 Overview

This project builds a machine learning model to predict the price of used Ford cars based on features like year, mileage, engine size, and fuel type. The model achieves **84.5% R² score** with no overfitting (Adjusted R²: 84.36%).

### Key Results
| Metric | Score |
|--------|-------|
| **R² Score** | **84.5%** |
| **Adjusted R²** | **84.36%** |
| **Overfitting Difference** | **0.14%** (Excellent!) |
| **Model** | Linear Regression |

> ✨ **Achieved 84.5% on the very first try — no hyperparameter tuning, no trial and error!**

---

## 📁 Dataset

**Source**: [Ford Car Price Prediction Dataset](https://www.kaggle.com/datasets/adhurimquku/ford-car-price-prediction) on Kaggle.

**Features**:
- `model` → Ford car brand (Fiesta, Focus, etc.)
- `year` → Production year
- `price` → Price in $ (Target variable)
- `transmission` → Automatic, Manual, Semi-Auto
- `mileage` → Miles traveled
- `fuelType` → Petrol, Diesel, Hybrid, Electric, Other
- `tax` → Annual road tax
- `mpg` → Miles per gallon
- `engineSize` → Engine displacement

**File**: `ford.csv` (910.94 KB, 9 columns)

---

## 🛠️ Tech Stack

- **Language**: Python 3.8+
- **Libraries**:
  - Pandas, NumPy — Data manipulation
  - Scikit-learn — Machine learning
  - Matplotlib, Seaborn — Visualization (optional)
- **Environment**: Jupyter Notebook / Kaggle

---

## 🚀 How to Run

### 1. Clone the Repository
```bash
git clone https://github.com/Sheharyar-Sarmad/Car-Price-Predictor-Model.git
cd Car-Price-Predictor-Model
