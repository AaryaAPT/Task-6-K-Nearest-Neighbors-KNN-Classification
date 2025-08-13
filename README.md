# Task 6 — K-Nearest Neighbors (KNN) Classification

## 📌 Objective
Implement and understand KNN for classification problems using the Iris dataset.

## 📂 Files
- `task6_knn.py` — Python script with full KNN implementation.
- `k_vs_accuracy.png` — Accuracy vs K plot.
- `decision_boundary.png` — Decision boundary visualization.

## 🛠 Tools Used
- Python
- Pandas
- Scikit-learn
- Matplotlib

## 📊 Steps Performed
1. **Loaded the Iris Dataset** using `sklearn.datasets`.
2. **Normalized features** using `StandardScaler` (important for KNN).
3. **Split data** into training (80%) and testing (20%).
4. **Experimented** with K values from 1 to 10.
5. Selected the **best K** based on accuracy.
6. Evaluated the final model with:
   - Accuracy score
   - Confusion matrix
   - Classification report
7. Plotted:
   - Accuracy vs K graph
   - Decision boundary (first 2 features)
