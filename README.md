# 📊 Sentiment Analysis using NLP & Machine Learning

A real-world Natural Language Processing project to classify Twitter text into Positive, Neutral, and Negative sentiments using Machine Learning techniques.


# Summary

This project focuses on analyzing textual data and classifying sentiment into **Positive, Neutral, and Negative** categories using Natural Language Processing (NLP) and Machine Learning techniques.

The objective is to extract meaningful insights from Twitter-based text data and build a classification model that can understand sentiment patterns in real-world scenarios.

---

## 🎯 Problem Statement

With the growing amount of user-generated content on social media platforms, it becomes important to automatically understand public sentiment.  
This project aims to solve this problem by building a machine learning model that classifies text into sentiment categories.

---

## 📂 Dataset Information

- Dataset: Twitter Sentiment Dataset  
- Features:
  - `clean_text` → Preprocessed tweet text  
  - `category` → Sentiment label  

### Label Mapping:
- `1.0` → Positive  
- `0.0` → Neutral  
- `-1.0` → Negative  

---

## 🛠️ Workflow

### 1. Data Preprocessing
- Removal of URLs, special characters, and numbers  
- Conversion to lowercase  
- Stopwords removal using NLTK  
- Handling missing and empty values  

### 2. Feature Extraction
- TF-IDF Vectorization used to convert text into numerical form  
- Top features selected for training  

### 3. Model Training
- Algorithm: Logistic Regression  
- Train-test split (80/20) applied  
- Model trained on TF-IDF features  

### 4. Model Evaluation
- Accuracy Score  
- Classification Report  
- Confusion Matrix  

---

## 📊 Visualizations

- Sentiment distribution bar chart  
- WordCloud for positive sentiment  
- WordCloud for negative sentiment  
- Confusion matrix heatmap  

---

## 📈 Results

The model performs well on multi-class sentiment classification and provides a strong baseline for NLP tasks.  
Logistic Regression works efficiently with TF-IDF text features.

---

## 🧠 Key Learnings

- End-to-end NLP pipeline implementation  
- Text preprocessing techniques  
- Feature extraction using TF-IDF  
- Machine learning classification workflow  
- Model evaluation and visualization  

---

## 🚀 Future Improvements

- Use deep learning models like LSTM or BERT  
- Improve text preprocessing using lemmatization  
- Hyperparameter tuning for better accuracy  
- Deploy model using Streamlit or Flask  
- Add real-time sentiment prediction system  

---

## 📁 Project Structure
Task-4-Sentiment-Analysis/
│
├── dataset/
│ └── Twitter_Data.csv
│
├── sentiment_analysis.ipynb
├── README.md



---

## ⚙️ Installation

Install required libraries:

```bash
pip install nltk pandas numpy matplotlib seaborn scikit-learn wordcloud


👩‍💻 Author

Pallavi Jha
B.Tech CSE (AI & ML)
Machine Learning & Data Science Enthusiast

📌 Note

This project was completed as part of an internship task to demonstrate practical skills in NLP and machine learning.