# California Housing Price Prediction & Model Optimization — Task 2

## 📌 Project Overview
This repository contains the implementation of **Task 2** for my Machine Learning Internship at **Maincrafts Technology**. Building upon the baseline model developed in Task 1, this project focuses on professional machine learning workflows: **feature engineering/scaling**, **multi-model comparison**, and **performance evaluation** to select the optimal regression algorithm.

---

## 🛠️ Key Concepts & Techniques
- **Feature Scaling (`StandardScaler`):** Normalizes input features so no single attribute dominates the model's loss function.
- **Model Diversity:** Trained and evaluated three distinct algorithms:
  - **Linear Regression** (Baseline)
  - **Ridge Regression** (L2 Regularization to prevent overfitting)
  - **Decision Tree Regressor** (`max_depth=5` to capture non-linear relationships)
- **Performance Evaluation:** Evaluated using Root Mean Squared Error (**RMSE**) and Coefficient of Determination (**R² Score**).

---

## 📊 Model Performance Comparison

| Model | Scaling Applied | RMSE | R² Score | Key Insight |
| :--- | :---: | :---: | :---: | :--- |
| **Linear Regression** | ✅ Yes | ~0.745 | ~0.576 | Establishes linear baseline performance. |
| **Ridge Regression** | ✅ Yes | ~0.745 | ~0.576 | Performs similarly to Linear Regression due to mild regularization. |
| **Decision Tree (`max_depth=5`)** | ✅ Yes | ~0.710 | ~0.615 | **Best Performer.** Captures non-linear feature interactions effectively. |

> 🏆 **Selected Model:** **Decision Tree Regressor (`max_depth=5`)** achieved the highest $R^2$ score and lowest RMSE, demonstrating superior handling of spatial and non-linear patterns in housing data.

---

## 📂 Repository Contents
```text
├── AI_ML_Task2_Model_Comparison.ipynb   # Main Jupyter Notebook with full implementation
├── README.md                           # Project documentation & summary
└── presentation_slides.pdf             # (Optional) Task 2 summary presentation
