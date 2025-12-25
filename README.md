# Financial Sentiment Analysis for Automated Market Intelligence

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## 📌 Project Overview
This project implements a **Multinomial Naive Bayes (MNB)** classifier to automate the sentiment analysis of financial text. The system processes unstructured data (earnings reports, news headlines) to detect **Positive**, **Negative**, or **Neutral** market signals with **70.4% accuracy**.

## 📂 Repository Structure
```text
├── data/          # Raw financial text dataset
├── notebooks/     # Feature engineering & modeling code
├── reports/       # IEEE Technical Report (PDF)
├── requirements.txt
└── README.md
⚙️ Methodology
Preprocessing: Tokenization, Case Folding, Stopword Removal.

Vectorization: Bag-of-Words (BoW) feature extraction.

Modeling: Probabilistic classification using Naive Bayes.

🚀 How to Run
Clone the repo:

Bash

git clone [https://github.com/YOUR_USERNAME/Financial-Sentiment-Analysis.git](https://github.com/YOUR_USERNAME/Financial-Sentiment-Analysis.git)
Install libraries:

Bash

pip install -r requirements.txt
Run the notebook:

Bash

jupyter notebook notebooks/financial_sentiment_analysis.ipynb
👨‍💻 Author
Md. Fardin Tayeebi Sami Dept. of Computer Science, AIUB