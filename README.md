# 📧 Email Spam Detection Using Logistic Regression

A Machine Learning project that classifies emails as **Spam** or **Not Spam** using Natural Language Processing (NLP) techniques. The project uses **TF-IDF Vectorization**, **Logistic Regression**, and **SGDClassifier** with **custom threshold optimization** for binary email classification.

---

## 🚀 Features

- Data preprocessing 
- Duplicate record removal
- Label Encoding
- TF-IDF feature extraction
- Logistic Regression model
- SGDClassifier (Logistic Regression using Stochastic Gradient Descent)
- Custom threshold optimization using F1-score
- Performance evaluation using:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
  - Confusion Matrix
  - Classification Report
- Predicts whether a new email is Spam or Not Spam

---

## 📂 Dataset

The dataset contains two columns:

| Column | Description |
|--------|-------------|
| email | Email text |
| category | Spam / Not Spam |

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

---

## 📌 Project Workflow

1. Load Dataset
2. Remove Duplicate Records
3. Label Encoding
4. TF-IDF Vectorization
5. Train-Test Split
6. Train Logistic Regression
7. Train SGDClassifier
8. Optimize Decision Threshold
9. Evaluate the Model
10. Predict New Emails

---

## 📊 Machine Learning Models

- Logistic Regression
- SGDClassifier (Logistic Regression with Log Loss)

---

## 📈 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report


## 📸 Sample Prediction

Input

```
Congratulations! You have won a free iPhone. Click here to claim your prize.
```

Output

```
Prediction : Spam
Spam Probability : 0.97
```

Input

```
Same. Wanna plan a trip sometime then?
```

Output

```
Prediction : Not Spam
Spam Probability : 0.03
```

## 👨‍💻 Author

**Abhinav Kumar**

GitHub: https://github.com/abhinavkumar001