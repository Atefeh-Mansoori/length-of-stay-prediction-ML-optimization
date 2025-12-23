# Hospital Length of Stay Prediction using Machine Learning and Genetic Algorithms

## 📌 Project Overview
This repository contains the code for my **Master’s thesis**, focused on predicting **hospital length of stay (LOS)** using machine learning models based on administrative healthcare data.

A key contribution of this work is the **optimization of XGBoost hyperparameters using a Genetic Algorithm (GA)** and the comparison of the optimized model with several baseline approaches.

📄 This research has been **published in a peer-reviewed journal**.

---

## 🧠 Methodology
The project includes implementation and comparison of the following models:

- Classical Regression Models  
- k-Nearest Neighbors (KNN)  
- Decision Tree  
- Random Forest  
- Artificial Neural Network (ANN)  
- XGBoost  
- **GA-Optimized XGBoost**  

All models follow a consistent preprocessing and evaluation pipeline.

---

## 🧬 Genetic Algorithm Optimization
A Genetic Algorithm was used to optimize key XGBoost hyperparameters, including:

- Tree depth  
- Learning rate  
- Number of estimators  
- Subsampling parameters  

The optimized XGBoost model demonstrated superior predictive performance compared to non-optimized and baseline models.

---

## 📊 Evaluation Metrics
Model performance was evaluated using **absolute error statistics**, including:

- Mean Absolute Error  
- Median Absolute Error  
- Interquartile Range (IQR)  
- Standard Deviation  
- Minimum and Maximum Absolute Error  

These metrics provide a comprehensive view of prediction accuracy and stability.

---

## 🛠 Tools & Technologies
- Python
- scikit-learn
- XGBoost
- Genetic Algorithms
- NumPy / Pandas

---

## 🔒 Data Availability
Due to **ethical and privacy constraints**, the dataset used in this study cannot be shared publicly.

To support reproducibility:
- All preprocessing and modeling steps are documented
- Model architectures and optimization logic are fully available
- Code is modular and reusable with similar administrative healthcare datasets

---

## 📄 Publication
The published paper associated with this project is included in the `paper/` directory.

---

## 📁 Repository Structure
- src/ → Source code (models, optimization, evaluation)
- results/ → Figures and performance summaries
- paper/ → Published article

---

## 📌 Notes
This project demonstrates:
- Applied machine learning for healthcare operations
- Metaheuristic optimization using Genetic Algorithms
- Rigorous model comparison and error analysis
- Research-grade experimental design

