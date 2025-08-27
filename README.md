# Credit Card Fraud Detection using Machine Learning

## 📌 Project Overview
Credit card fraud is a major issue worldwide, with fraudsters using various tactics to exploit security weaknesses. This project aims to build a **Machine Learning-based fraud detection system** that classifies transactions as **fraudulent or non-fraudulent** based on key transaction attributes.

## 📂 Dataset
- **Name**: `card_transdata.csv` 
- **Total Records**: ~1M+ 
- **Attributes**:
  - `distance_from_home`: Distance from the cardholder's home where the transaction happened.
  - `distance_from_last_transaction`: Distance from the previous transaction location.
  - `ratio_to_median_purchase_price`: Ratio of the transaction amount to the median purchase price.
  - `repeat_retailer`: 1 if the transaction occurred at a previously used retailer, else 0.
  - `used_chip`: 1 if the transaction was chip-based, else 0.
  - `used_pin_number`: 1 if a PIN was used, else 0.
  - `online_order`: 1 if the transaction was an online order, else 0.
  - `fraud`: 1 if fraudulent, else 0 (**Target Variable**).

## 🛠 Installation & Setup
```bash
# Clone the repository
https://github.com/praveenpitchika/Credit_Card_Frauddetection/edit/main/

```

## 📊 Methodology
### 1️⃣ Data Preprocessing & Feature Engineering
- Normalize numerical features using **ScandardScalar**
- Checking for class imbalance
- Used SMOTETomek for handling class imbalance

### 2️⃣ Model Selection & Training
- **Baseline Model:** Logistic Regression
- **Other Models:**
  - Decison Tree
  - KNeighborsClassifier
### 3️⃣ Evaluation Metrics
- **Precision** 
- **Accuracy** 


## 🚀 Results
| Model | Precision | Accuracy | Recall | F1 Measure|
|--------|-----------|---------|---------|---------|
| Logistic Regression | 95.0% | 93.4% | 58.0% | 72.0% |
| Decision Tree | 99.2% | 99.30% | 94.0 % | 96.5% |
| KNeighborsClassifier | 99.83% | 99.80% | 98.39% | 99.09 |




