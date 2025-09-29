# Language Detection using Machine Learning

This project is a **Natural Language Processing (NLP) application** that detects the language of a given text input.  
It uses **scikit-learn’s Multinomial Naive Bayes classifier** along with the **Bag-of-Words model (CountVectorizer)** to classify text into different languages.

---

## 📌 Features
- Preprocesses and analyzes a multilingual dataset (`language.csv`)
- Vectorizes text data using **CountVectorizer**
- Splits dataset into training and testing sets
- Trains a **Naive Bayes classifier** for language prediction
- Evaluates the model’s accuracy
- Can be extended to detect more languages with larger datasets

---

## 📂 Project Structure
├── Language_detection.ipynb # Jupyter Notebook with full workflow
├── language.csv # Dataset (multilingual text + labels)
└── README.md # Project documentation

---

## ⚙️ Installation & Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/ruchira2424/language-detection-ml.git
   cd language-detection-ml

Install dependencies:
pip install -r requirements.txt

Open the Jupyter Notebook:
jupyter notebook Language_detection.ipynb
