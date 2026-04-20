# 🌳 Random Forest Classification on Iris Dataset

## 📌 Overview

This project implements a **Random Forest Classifier** on the Iris dataset to classify flower species based on their physical measurements.

The workflow includes:

* Data loading and cleaning
* Feature selection
* Model training
* Performance evaluation
* Visualization of results

---

## 📁 Dataset Description

The dataset contains the following features:

* **sepal_length** → Length of sepal (cm)
* **sepal_width** → Width of sepal (cm)
* **petal_length** → Length of petal (cm)
* **petal_width** → Width of petal (cm)
* **species** → Target variable (flower category)

---

## ⚙️ Steps Performed

### 1. Data Preprocessing

* Loaded dataset using Pandas
* Cleaned column names (handled spaces and casing issues)
* Fixed CSV parsing issues (if dataset loaded incorrectly)
* Encoded target variable using Label Encoding

---

### 2. Feature Selection

* Input Features (X): All columns except `species`
* Target Variable (y): `species`

---

### 3. Model Training

* Used **RandomForestClassifier** from `sklearn`
* Split dataset:

  * 80% Training Data
  * 20% Testing Data
* Trained model using `.fit()`

---

### 4. Prediction

* Predicted species using test data
* Compared predicted values with actual values

---

### 5. Performance Evaluation

The model is evaluated using:

* **Accuracy Score**

  * Measures overall correctness of predictions

* **Confusion Matrix**

  * Shows correct and incorrect classifications

* **Classification Report**

  * Includes:

    * Precision
    * Recall
    * F1-score

---

## 📊 Visualization

The following visualizations are included:

1. **Confusion Matrix Plot**

   * Visual representation of classification performance

2. **Feature Importance Graph**

   * Shows which features contribute most to prediction

3. **Accuracy Bar Chart**

   * Displays overall model accuracy

---

## 🚀 How to Run

1. Install required libraries:

   ```
   pip install pandas matplotlib scikit-learn
   ```

2. Place the dataset file in the same directory

3. Run the script:

   ```
   python your_script_name.py
   ```

---

## ⚠️ Limitations

* Uses default Random Forest parameters
* No hyperparameter tuning performed
* Small dataset may lead to overly high accuracy

---

## 🔥 Future Improvements

* Apply hyperparameter tuning (e.g., n_estimators, max_depth)
* Use cross-validation
* Visualize decision boundaries
* Compare with other algorithms (SVM, KNN, Logistic Regression)

---

## 🧠 Conclusion

This project demonstrates a basic implementation of the Random Forest algorithm for classification tasks.

While the model performs well on the Iris dataset, further tuning and validation are required for real-world applications.

---
