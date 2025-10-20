# 🎓 Student Performance Prediction using Deep Learning (MLP)

## 📘 Overview

This project analyzes and predicts student academic performance using the **Student Performance Dataset** from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/320/student+performance).
Through **Exploratory Data Analysis (EDA)**, feature engineering, and a **Multi-Layer Perceptron (MLP)** regression model, the study identifies key behavioral and academic factors influencing students’ final grades.

The goal is to demonstrate end-to-end data analysis — from raw data exploration to model development and visualization — within the domain of **Educational Data Mining (EDM)**.

---

## 🧠 Project Objectives

* Perform **Exploratory Data Analysis (EDA)** on student demographics, academic habits, and parental involvement.
* Preprocess data with encoding, scaling, and feature selection techniques.
* Train and evaluate a **Deep Learning Regression Model (MLP)** to predict final grade (`G3`).
* Visualize trends, correlations, and model performance metrics.
* Generate insights to help educators identify at-risk students early.

---

## 📊 Dataset Description

**Source:** UCI Machine Learning Repository  
**URL:** [Student Performance Dataset](https://archive.ics.uci.edu/dataset/320/student+performance)

**Dataset Summary:**

* Records: 649
* Features: 33
* Target Variable: `G3` (Final Grade, 0–20 scale)
* Schools: GP and MS (two Portuguese secondary schools)

**Feature Categories:**

| Category    | Examples                                               |
| ----------- | ------------------------------------------------------ |
| Demographic | `sex`, `age`, `address`, `famsize`                     |
| Social      | `Medu`, `Fedu`, `famsup`, `Pstatus`, `goout`, `health` |
| Academic    | `studytime`, `failures`, `absences`, `G1`, `G2`, `G3`  |

---

## 🧩 Methodology

### 1. **Data Preprocessing**

* Verified and removed duplicates.
* Applied **One-Hot Encoding** for categorical variables.
* Standardized numerical attributes using **StandardScaler**.
* Outlier detection using **IQR method** for numeric fields.
* Split dataset into **70% train**, **15% validation**, and **15% test** subsets.

### 2. **Exploratory Data Analysis**

* **Histograms & Boxplots** – grade distribution, gender differences.
* **Heatmap** – correlations between grades and behavioral metrics.
* **Scatterplots** – G1 vs G3 and studytime vs final grade.
* Identified that **G1, G2, studytime, and absences** were strong predictors of academic performance.

---

## 🧮 Deep Learning Model

### **Architecture**

| Layer          | Neurons | Activation | Purpose                                           |
| -------------- | ------- | ---------- | ------------------------------------------------- |
| Input          | 48      | ReLU       | Accepts preprocessed numeric/categorical features |
| Hidden Layer 1 | 128     | ReLU       | Non-linear feature extraction                     |
| Hidden Layer 2 | 64      | ReLU       | Hierarchical pattern learning                     |
| Dropout        | 10%     | —          | Prevents overfitting                              |
| Hidden Layer 3 | 32      | ReLU       | Higher-order feature abstraction                  |
| Output         | 1       | Linear     | Predicts continuous grade value                   |

### **Training Parameters**

| Parameter        | Value                    | Explanation                                 |
| ---------------- | ------------------------ | ------------------------------------------- |
| Optimizer        | Adam                     | Adaptive learning for efficient convergence |
| Learning Rate    | 0.001                    | Balances speed and stability                |
| Loss Function    | Mean Squared Error (MSE) | Regression loss                             |
| Metrics          | MAE, R²                  | Error magnitude and variance explanation    |
| Epochs           | 80                       | Ensures model convergence                   |
| Batch Size       | 32                       | Stable gradient updates                     |
| Validation Split | 10%                      | For generalization monitoring               |

---

## 📈 Results

| Metric | Value  | Description               |
| ------ | ------ | ------------------------- |
| RMSE   | ≈ 2.8  | Low prediction error      |
| MAE    | ≈ 1.9  | Small average deviation   |
| R²     | ≈ 0.78 | Explains ~78% of variance |

**Visual Insights**

* 📉 *Loss vs Epochs*: smooth downward trend, stable training.
* 📊 *Predicted vs Actual*: tight alignment near y = x line.
* 🔍 *Residual Analysis*: centered near zero → unbiased predictions.

**Interpretation:**
The model effectively learns relationships between academic behavior and outcomes. Strong indicators include **G1**, **G2**, **studytime**, and **absences**.
Results confirm that deep learning can model complex, nonlinear educational data efficiently.

---

## 🧪 Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow joblib
```

---

## 🚀 How to Run

1. Clone or download the repository.
2. Extract and open the file:

   ```bash
   jupyter notebook EDA_assignment_2.ipynb
   ```
3. Run each cell sequentially to reproduce:

   * Data loading
   * Cleaning and visualization
   * Model building and evaluation
4. Review output plots and metrics for insights.

---

## 📚 Insights & Learnings

* Behavioral metrics and early grades are powerful predictors.
* Regular attendance and study time directly improve performance.
* Deep Learning (MLP) handles non-linear educational data better than simple linear regressors.
* Feature engineering and scaling significantly affect model quality.

---

## 🧭 Future Work

* Incorporate **psychological variables** (motivation, stress levels).
* Compare with **ensemble models** (XGBoost, Random Forest).
* Build **interactive dashboards** for real-time student monitoring.
* Apply **Explainable AI (SHAP/LIME)** for transparent predictions.
* Extend to multi-school datasets for improved generalization.

---

## 👨‍💻 Author

**Magibalan S**  
B.Tech – Artificial Intelligence and Data Science  
KPR Institute of Engineering and Technology  
📧 *[optional: your email if you want to add]*

---

## 🏁 References

* UCI Machine Learning Repository – Student Performance Dataset
* Géron, A. (2019). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow.*
* Chollet, F. (2018). *Deep Learning with Python.*
* Raschka, S., & Mirjalili, V. (2019). *Python Machine Learning.*
* McKinney, W. (2017). *Python for Data Analysis.*
* Pedregosa, F. et al. (2011). *Scikit-learn: Machine Learning in Python.*
* Hunter, J. D. (2007). *Matplotlib: A 2D Graphics Environment.*

