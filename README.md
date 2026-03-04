# Breast Cancer Classification Using Machine Learning

## 💡 Project Overview
This project demonstrates the use of **machine learning models** to classify breast tumors as **malignant** or **benign** using the **Breast Cancer Wisconsin dataset**.  

The purpose is to **build foundational skills in medical AI** and prepare for advanced research in **cancer detection using AI**, such as brain tumor detection and medical imaging analysis.

---

## 🧪 Dataset
- **Dataset Name:** Breast Cancer Wisconsin (Diagnostic)  
- **Source:** [scikit-learn built-in dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_breast_cancer.html)  
- **Samples:** 569  
- **Features:** 30 numeric features (mean, standard error, and worst measurements of tumor properties)  
- **Target variable:**  
  - 0 → Malignant  
  - 1 → Benign  

**Class Distribution:** Slightly imbalanced towards benign tumors.

---

## 📊 Exploratory Data Analysis (EDA)
- Visualized **class distribution** to check dataset balance  
- Correlation heatmap to analyze relationships between features  
- Distribution plots of key features such as `mean radius`, `mean concavity`, `mean texture`  

**Key Observation:**  
Certain features (mean radius, mean concavity, worst concave points) are highly predictive of tumor type.

---

## 🏗️ Data Preprocessing
- Split data into **training (80%)** and **testing (20%)** sets  
- Applied **StandardScaler** to scale features for models sensitive to magnitude (Logistic Regression, SVM)  

---

## 🤖 Models Used
1. **Logistic Regression** – baseline model  
2. **Random Forest Classifier** – handles non-linear relationships  
3. **Support Vector Machine (SVM)** – advanced classifier  

**Evaluation Metrics:**
- Confusion Matrix  
- Accuracy, Precision, Recall, F1 Score  
- ROC Curve & AUC  

**Medical Note:** High **recall** is prioritized to minimize false negatives in cancer detection.

---

## 📈 Results & Feature Importance
- **Best model:** Random Forest with high recall and overall performance  
- **Top features (Random Forest):**
  1. `mean radius`  
  2. `mean concavity`  
  3. `worst concave points`  

Visualizations included:
- Confusion Matrices  
- ROC Curves  
- Feature Importance Barplot  

---

## ⚙️ Optional Enhancements
- **Hyperparameter tuning** using GridSearchCV  
- **Cross-validation** to validate model stability  

---

## 📝 Conclusion
- ML models successfully classify breast tumors with strong performance.  
- Random Forest showed the best balance of recall and accuracy.  
- This project serves as a **foundational step toward medical imaging AI and cancer detection research**.  
- **Future Work:** Extend to **image-based datasets (MRI)** and deep learning (CNNs) for tumor detection and segmentation.

---

## 🔗 Links
- [Kaggle Notebook](https://www.kaggle.com/code/farhankhanmarwat/breast-cancer-classification-using-ml)  
- [Portfolio / LinkedIn](https://www.linkedin.com/in/farhan-ullah-441a85335/)  

---

## 🛠️ Technologies Used
- Python 3  
- scikit-learn  
- pandas & numpy  
- matplotlib & seaborn  
- Kaggle Notebook environment  

---

## 📌 Author
**Farhan Qasim**  
- Aspiring Medical AI researcher  
