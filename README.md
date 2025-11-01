# 🏥 Hospital Length of Stay Prediction

## 📘 Overview
This project predicts **how long a patient is likely to stay in a hospital** based on key factors such as illness severity, admission type, hospital facilities, and patient details.  
The goal is to help hospitals optimize bed management, resource allocation, and improve overall patient care efficiency.

---

## 🧠 Project Objective
- Analyze hospital data to uncover factors that influence patient length of stay.  
- Build a **Machine Learning model** (Random Forest Classifier) to predict the stay duration category.  
- Identify the **most important features** driving hospital stay time.

---

## 📂 Dataset
The dataset contains multiple hospital and patient attributes, including:

| Feature | Description |
|----------|-------------|
| Hospital_code | Unique code for each hospital |
| Department | Department where patient was admitted |
| Severity of Illness | Categorical measure (Mild, Moderate, Extreme) |
| Bed Grade | Indicates the quality of hospital beds |
| Visitors with Patient | Number of visitors accompanying the patient |
| Admission_Deposit | Amount deposited during admission |
| Stay | Target variable (0–10 days, 11–20 days, etc.) |

**Files included:**
- `hospital_length_of_stay_analysis.ipynb` → Jupyter Notebook with data cleaning, EDA, and ML model  
- `train1.xlsx` → Training dataset (sample)  
- `test.csv` → Test dataset  
- `sample_submission.csv` → Submission format  
- `train_data_dict.csv` → Data dictionary  

---

## ⚙️ Steps Performed
1. **Data Loading and Cleaning**
   - Handled missing values in `Bed Grade` and `City_Code_Patient`
   - Encoded categorical variables  
2. **Exploratory Data Analysis (EDA)**
   - Correlation matrix of numerical features  
   - Distribution of severity, age, and admission types  
3. **Model Building**
   - Implemented Random Forest Classifier using `scikit-learn`
   - Achieved ~**38% accuracy** (multi-class classification)  
4. **Model Evaluation**
   - Classification Report (Precision, Recall, F1-score)
   - Confusion Matrix visualization  
5. **Feature Importance**
   - Identified top influencing features:
     - Admission_Deposit 💰  
     - Visitors with Patient 👥  
     - Available Extra Rooms 🏨  
     - Bed Grade 🛏️  

---

## 📊 Key Results
| Metric | Value |
|--------|--------|
| Accuracy | **0.38** |
| Macro Avg F1-Score | **0.26** |
| Top Feature | **Admission_Deposit** |

---

## 🧩 Tools & Technologies
- **Language:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn  
- **IDE:** Jupyter Notebook  
- **Version Control:** Git & GitHub  

---

## 🌟 Insights
- Financial factors (`Admission_Deposit`) and hospital environment variables (`Visitors with Patient`, `Bed Grade`) significantly affect the stay duration.  
- Machine Learning can help predict patient flow, allowing hospitals to optimize operations and manage beds more effectively.  

---
