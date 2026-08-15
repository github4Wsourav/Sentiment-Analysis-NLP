# 🧠 Natural Language Processing (NLP) for Sentiment Analysis

## 📌 Project Overview

This project is an end-to-end **Natural Language Processing (NLP)** application that classifies customer reviews and social media comments into **Positive**, **Negative**, or **Neutral** sentiments using Machine Learning.

The project demonstrates the complete NLP workflow, including text preprocessing, feature extraction, model training, evaluation, and deployment through a Streamlit web application.

This project was developed as part of a **Data Science Internship at Navodita Infotech**.

---

# 🎯 Objectives

- Build an NLP-based sentiment analysis system.
- Perform text preprocessing using NLTK.
- Convert text into numerical features using TF-IDF.
- Train a Machine Learning model for sentiment classification.
- Evaluate the model using standard performance metrics.
- Deploy the trained model using Streamlit.

---

# ✨ Features

- Classifies text into:
  - 😊 Positive
  - 😐 Neutral
  - 😞 Negative

- Text preprocessing pipeline
- TF-IDF Feature Extraction
- Logistic Regression Classifier
- Prediction Confidence Scores
- Interactive Streamlit Web Application
- Clean and modular project structure

---

# 📂 Project Structure

```
Sentiment-Analysis-Project/
│
├── app/
│   └── app.py
│
├── data/
│   └── sentiment.csv
│
├── models/
│   ├── sentiment_model.pkl
│   └── tfidf_vectorizer.pkl
│
├── notebook/
│   └── Sentiment_Analysis.ipynb
│
├── screenshots/
│
├── requirements.txt
├── README.md
└── Project_Report.docx
```

---

# 🗂 Dataset

A synthetic dataset was created specifically for this project.

### Dataset Details

| Feature | Value |
|----------|-------|
| Total Reviews | 30,000 |
| Positive Reviews | 10,000 |
| Negative Reviews | 10,000 |
| Neutral Reviews | 10,000 |

Dataset Columns

| Column | Description |
|---------|-------------|
| review | Customer review or social media comment |
| sentiment | Positive, Negative or Neutral |

---

# ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- Joblib
- Streamlit

---

# 🧹 NLP Preprocessing

The following preprocessing steps were applied:

- Convert text to lowercase
- Remove HTML tags
- Remove URLs
- Remove punctuation
- Remove numbers
- Remove extra spaces
- Remove stopwords
- Apply Lemmatization

---

# 📊 Feature Engineering

TF-IDF (Term Frequency–Inverse Document Frequency) was used to convert cleaned text into numerical feature vectors suitable for Machine Learning.

```python
TfidfVectorizer(max_features=5000)
```

---

# 🤖 Machine Learning Model

**Algorithm Used**

- Logistic Regression

### Why Logistic Regression?

- High accuracy for text classification
- Fast training
- Supports multiclass classification
- Works well with TF-IDF vectors

---

# 📈 Model Performance

| Metric | Score |
|---------|------:|
| Accuracy | 99.92% |
| Precision | 1.00 |
| Recall | 1.00 |
| F1 Score | 1.00 |

---

# 🔄 Project Workflow

```
Dataset
    │
    ▼
Data Cleaning
    │
    ▼
Text Preprocessing
    │
    ▼
TF-IDF Vectorization
    │
    ▼
Train-Test Split
    │
    ▼
Logistic Regression
    │
    ▼
Model Evaluation
    │
    ▼
Save Model
    │
    ▼
Streamlit Application
```

---

# 🏗 System Architecture

```
                User
                  │
                  ▼
        Streamlit Web App
                  │
                  ▼
      Text Preprocessing (NLP)
                  │
                  ▼
       TF-IDF Feature Extraction
                  │
                  ▼
      Logistic Regression Model
                  │
                  ▼
 Positive / Neutral / Negative
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/your-username/Sentiment-Analysis-Project.git
```

Move into the project folder

```bash
cd Sentiment-Analysis-Project
```

Install the required packages

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Application

```bash
streamlit run app/app.py
```

The application will open in your browser at:

```
http://localhost:8501
```

---

# 📷 Screenshots

Add screenshots in the `screenshots` folder.

Recommended screenshots:

- Project Folder Structure
- Dataset Preview
- Sentiment Distribution
- Data Preprocessing
- TF-IDF Feature Extraction
- Model Accuracy
- Classification Report
- Confusion Matrix
- Streamlit Home Screen
- Positive Prediction
- Neutral Prediction
- Negative Prediction

---

# 📌 Future Improvements

- Train on real-world customer reviews
- Support multiple languages
- Deep Learning models (LSTM, GRU)
- Transformer models (BERT)
- Cloud deployment
- REST API integration
- Emotion Detection
- Sarcasm Detection

---

# 👨‍💻 Author

**Sourav Sharma**

Data Science Intern

Navodita Infotech

---

# 📜 License

This project was developed for educational and internship purposes.