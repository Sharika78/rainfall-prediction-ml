# 🌧️ Rainfall Prediction using Machine Learning

An end-to-end Machine Learning model built with **Python**, **Pandas**, and **Scikit-Learn** that predicts whether it will rain tomorrow in Australia based on daily weather metrics.

---

## 📌 Project Overview
Predicting rainfall is a crucial challenge in meteorology and agriculture. This project leverages historical weather data from Australia to construct a binary classification model. Using features like humidity, atmospheric pressure, temperature, and current rainfall, the model predicts tomorrow's weather with high accuracy.

### 🔑 Key Highlights:
* **Dataset**: Rain in Australia (Kaggle)
* **Algorithm**: Logistic Regression
* **Model Accuracy**: **~83.79%**
* **Evaluation Metrics**: Precision, Recall, F1-Score, Confusion Matrix Analysis

---

## 🛠️ Tech Stack & Libraries
* **Language**: Python 3.x
* **Data Processing & Analysis**: Pandas, NumPy
* **Machine Learning**: Scikit-Learn
* **Visualization**: Matplotlib, Seaborn

---

## 📊 Feature Importance Insights
Through model analysis, the key indicators most strongly influencing tomorrow's rain predictions were identified as:
1. **RainToday**: Strongest positive correlation with next-day rainfall.
2. **Pressure9am**: Morning atmospheric pressure changes.
3. **Humidity3pm**: Relative humidity recorded in the afternoon.

---

## 📂 Project Structure
```text
├── README.md                                 # Project Documentation
├── rainfall_prediction.ipynb                 # Jupyter Notebook / Kaggle Script
└── requirements.txt                          # Python dependencies
```
## 🚀 How to Run Locally
1. Clone the repository
```
git clone (https://github.com/Sharika78/rainfall-prediction-ml.git)
cd rainfall-prediction-ml
```
2. Install dependencies
```
pip install pandas numpy scikit-learn matplotlib seaborn
```
## 📈 Results & Evaluation
| Metric | Score |
| :--- | :--- |
| Accuracy | 83.79% |
| Precision | 0.86 |

## 👩‍💻 Author

**Abida Sultana Sharika**

*Computer Science & Engineering Student*

*Aspiring Machine Learning & AI Engineer*
*Feel free to star ⭐ this repository if you find it helpful!*
