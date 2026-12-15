# Machine Learning Tasks 🤖📊

Welcome to the **Machine Learning Tasks** repository! This repository contains a collection of lab tasks, data preprocessing workflows, exploratory data analysis (EDA), and machine learning model implementations completed for Semester 5 Machine Learning Lab.

---

## 📁 Repository Structure

```
Machine-Learning-Tasks/
│
├── Lab_01/
│   └── Lab_01.ipynb      # Data Preprocessing, Cleaning & Scaling (Titanic Dataset)
│
├── Lab_02/
│   └── Lab_02.ipynb      # Simple & Multivariate Linear Regression
│
├── Lab_03/
│   └── Lab_03.ipynb      # Logistic Regression (Breast Cancer Dataset)
│
├── Lab_04/
│   └── Lab_04.ipynb      # Decision Tree Classification & Hyperparameter Tuning (Iris Dataset)
│
├── Lab_05/
│   └── Lab_05.ipynb      # Ensemble Learning: Random Forest vs. Decision Tree (Breast Cancer Dataset)
│
├── Lab_06/
│   └── Lab-06.ipynb      # Support Vector Machines (SVM) & Hyperparameter Tuning (Titanic Dataset)
│
├── Lab_08/
│   └── Lab_08.ipynb      # K-Nearest Neighbors (KNN) Classification (Iris Dataset)
│
├── Lab_09/
│   └── Lab_09.ipynb      # Gaussian Naive Bayes Classification (Iris Dataset)
│
├── Lab_10/
│   └── Lab_10.ipynb      # K-Means Clustering & Customer Segmentation (Mall Customers)
│
├── Lab_11/
│   └── Lab_11.ipynb      # Hierarchical Agglomerative Clustering (Iris Dataset)
│
├── Lab_12/
│   └── Lab_12.ipynb      # Real-Time Object Detection (YOLOv8 + OpenCV)
│
├── Lab_13/
│   └── Lab_13.ipynb      # Hand Gesture Recognition (MediaPipe HandLandmarker)
│
├── ML-Lab-Manual.pdf     # Official Course Lab Manual & Task Guidelines
├── .gitignore            # Git exclusion settings
└── README.md             # Project documentation
```

---

## 🧪 Labs Summary

### 📌 Lab 01: Data Preprocessing & Feature Engineering
* **Notebook**: [`Lab_01/Lab_01.ipynb`](./Lab_01/Lab_01.ipynb)
* **Dataset**: Titanic Dataset (`seaborn`)
* **Key Tasks Completed**:
  - **Data Loading & Inspection**: Inspected dataset structure using Pandas and Seaborn.
  - **Handling Missing Values**: Imputed missing age values with mean imputation (`fillna()`) and dropped rows with missing embarkation values (`dropna()`).
  - **Categorical Feature Encoding**:
    - Binary mapping for `sex` feature (`male: 0`, `female: 1`).
    - One-Hot Encoding for multi-class categorical features (`embarked`) via `pd.get_dummies()`.
  - **Feature Scaling**: Applied `StandardScaler` to normalize continuous features (`age`, `fare`, `sex`, `pclass`).
  - **Dataset Splitting**: Split data into training and testing sets (70% train, 30% test) using `train_test_split`.

### 📌 Lab 02: Simple & Multivariate Linear Regression
* **Notebook**: [`Lab_02/Lab_02.ipynb`](./Lab_02/Lab_02.ipynb)
* **Key Tasks Completed**:
  - **Exploratory Data Analysis**: Visualized feature correlations using Seaborn heatmaps and pairplots.
  - **Simple Linear Regression**: Built single-variable linear regression model to predict continuous targets.
  - **Multivariate Linear Regression**: Trained multi-feature linear regression model using Scikit-Learn.
  - **Model Evaluation & Residual Analysis**: Analyzed model performance using R² score, Root Mean Squared Error (RMSE), and residual distribution plots.

### 📌 Lab 03: Logistic Regression & Binary Classification
* **Notebook**: [`Lab_03/Lab_03.ipynb`](./Lab_03/Lab_03.ipynb)
* **Dataset**: Breast Cancer Wisconsin Dataset (`sklearn.datasets`)
* **Key Tasks Completed**:
  - **Exploratory Analysis**: Visualized class distribution with count plots and feature distributions with histograms.
  - **Feature Scaling**: Standardized features using `StandardScaler`.
  - **Logistic Regression**: Trained binary classification model on scaled features.
  - **Performance Metrics**: Evaluated classification performance using Accuracy, Precision, Recall, and F1-Score.

### 📌 Lab 04: Decision Tree Classification & Hyperparameter Tuning
* **Notebook**: [`Lab_04/Lab_04.ipynb`](./Lab_04/Lab_04.ipynb)
* **Dataset**: Iris Dataset (`sklearn.datasets`)
* **Key Tasks Completed**:
  - **Exploratory Analysis**: Analyzed feature relationships with pairplots and correlation heatmaps.
  - **Decision Tree Classifier**: Built baseline `DecisionTreeClassifier`.
  - **Splitting Criteria Comparison**: Compared Gini Impurity vs. Entropy criteria.
  - **Hyperparameter Pruning**: Tuned parameters (`max_depth`, `min_samples_split`) to mitigate overfitting.
  - **Model Evaluation**: Visualized performance with Confusion Matrix heatmaps and Classification Reports.

### 📌 Lab 05: Ensemble Learning – Random Forest vs. Decision Tree
* **Notebook**: [`Lab_05/Lab_05.ipynb`](./Lab_05/Lab_05.ipynb)
* **Dataset**: Breast Cancer Dataset (`sklearn.datasets`)
* **Key Tasks Completed**:
  - **Ensemble Classifier**: Implemented `RandomForestClassifier` for robust classification.
  - **Comparative Analysis**: Trained single `DecisionTreeClassifier` on the same split for direct comparison.
  - **Evaluation & Visualization**: Compared models across Accuracy, Precision, Recall, and F1-Score; rendered heatmaps for confusion matrices.

### 📌 Lab 06: Support Vector Machines (SVM) & Hyperparameter Tuning
* **Notebook**: [`Lab_06/Lab-06.ipynb`](./Lab_06/Lab-06.ipynb)
* **Dataset**: Titanic Dataset (`seaborn`)
* **Key Tasks Completed**:
  - **Feature Preprocessing**: Cleaned data, handled missing values, selected key features (`pclass`, `sex`, `age`, `sibsp`, `parch`, `fare`, `embarked`), and applied `StandardScaler`.
  - **Support Vector Classifier (SVC)**: Built SVM classification model.
  - **Hyperparameter Optimization**: Conducted `GridSearchCV` cross-validation to select optimal hyperparameters.
  - **Model Evaluation**: Evaluated tuned model using Accuracy, Precision, Recall, F1-Score, and Confusion Matrix heatmaps.

### 📌 Lab 08: K-Nearest Neighbors (KNN) Classification
* **Notebook**: [`Lab_08/Lab_08.ipynb`](./Lab_08/Lab_08.ipynb)
* **Dataset**: Iris Dataset (`sklearn.datasets`)
* **Key Tasks Completed**:
  - **Data Preparation & Scaling**: Split dataset (80% train, 20% test, stratified) and standardized features using `StandardScaler`.
  - **KNN Model Training**: Trained `KNeighborsClassifier` for `K = 3, 5, 7` and evaluated Accuracy, Precision, Recall, and F1-Score.
  - **K-Value Analysis**: Evaluated accuracy across `K = 1` to `15` and plotted K vs. Accuracy to identify optimal `K`.

### 📌 Lab 09: Gaussian Naive Bayes Classification
* **Notebook**: [`Lab_09/Lab_09.ipynb`](./Lab_09/Lab_09.ipynb)
* **Dataset**: Iris Dataset (`sklearn.datasets`)
* **Key Tasks Completed**:
  - **Model Training**: Built and trained `GaussianNB` classifier on stratified 80/20 train-test split.
  - **Model Evaluation**: Evaluated using Accuracy, weighted Precision, Recall, F1-Score, and full `classification_report`.
  - **Inference & Probabilities**: Predicted species and class probabilities (`predict_proba`) on unseen sample inputs.

### 📌 Lab 10: K-Means Clustering & Customer Segmentation
* **Notebook**: [`Lab_10/Lab_10.ipynb`](./Lab_10/Lab_10.ipynb)
* **Dataset**: Mall Customers Dataset (`kagglehub`)
* **Key Tasks Completed**:
  - **Feature Selection & Scaling**: Selected `Annual Income (k$)` and `Spending Score (1-100)` and scaled with `StandardScaler`.
  - **Optimal K Selection**: Applied the Elbow Method (WCSS/Inertia across `K = 1` to `10`) to determine `K = 5`.
  - **Clustering & Evaluation**: Fitted `KMeans`, visualized customer segments with centroids, and evaluated with `silhouette_score`.

### 📌 Lab 11: Hierarchical (Agglomerative) Clustering
* **Notebook**: [`Lab_11/Lab_11.ipynb`](./Lab_11/Lab_11.ipynb)
* **Dataset**: Iris Dataset (`sklearn.datasets`)
* **Key Tasks Completed**:
  - **Dendrogram Analysis**: Standardized features and plotted a Ward linkage dendrogram using `scipy.cluster.hierarchy`.
  - **Agglomerative Clustering**: Applied `AgglomerativeClustering` (`n_clusters=3`, `linkage='ward'`) and plotted cluster scatter plots.
  - **Cluster Evaluation**: Measured clustering alignment against true labels using Adjusted Rand Index (ARI) and crosstabulation.

### 📌 Lab 12: Real-Time Object Detection (YOLOv8)
* **Notebook**: [`Lab_12/Lab_12.ipynb`](./Lab_12/Lab_12.ipynb)
* **Model**: Pretrained YOLOv8 Nano (`yolov8n.pt`) via `ultralytics`
* **Key Tasks Completed**:
  - **Model Loading**: Loaded the lightweight pretrained `YOLO` model for inference.
  - **Real-Time Detection**: Captured live webcam frames with OpenCV and ran object detection on every frame.
  - **Visualization & Output**: Drew bounding boxes and class labels on frames and saved the last detection result as `lab12_detection_output.png`.

### 📌 Lab 13: Hand Gesture Recognition (MediaPipe)
* **Notebook**: [`Lab_13/Lab_13.ipynb`](./Lab_13/Lab_13.ipynb)
* **Model**: MediaPipe `HandLandmarker` (`hand_landmarker.task`)
* **Key Tasks Completed**:
  - **Hand Landmark Detection**: Detected 21 hand landmarks per hand using MediaPipe Tasks API.
  - **Gesture Classification**: Built a rule-based classifier using landmark distances to recognize `OK`, `Goodbye (open palm)`, `Peace`, and `Thumbs Up`.
  - **Webcam Capture & Output**: Captured gesture photos with OpenCV, drew bounding boxes, landmarks, and predicted labels, and saved the results (`output_ok.jpg`, `output_goodbye.jpg`, `output_thumbsup.jpg`).

---

## 🛠️ Prerequisites & Setup

To run the Jupyter notebooks locally, make sure you have Python 3 installed along with the required libraries.

### 1. Install Dependencies
```bash
pip install pandas numpy seaborn matplotlib scikit-learn scipy kagglehub jupyterlab ultralytics opencv-python mediapipe
```

### 2. Launch Jupyter Notebook
```bash
jupyter notebook
```

---

## 👤 Author

* **Muhammad Amaan** - [@MuhammadAmaan178](https://github.com/MuhammadAmaan178)