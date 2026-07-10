# 💬 Sentiment Studio — Large CSV-Friendly Sentiment Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red?logo=streamlit)
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](http://www.apache.org/licenses/LICENSE-2.0)

A scalable **Sentiment Analysis** web application built with **Python, Scikit-learn, NLP, and Streamlit**. The application efficiently trains and predicts **Positive, Negative, and Neutral** sentiments from review datasets while supporting **large CSV files**, **incremental learning**, and **model persistence**.

---

## 🚀 Features

### 📂 Built-in Dataset Support
- Automatically loads `Reviews.csv` from the project directory
- No manual upload required
- Deployment-ready for Streamlit Cloud and Hugging Face Spaces

### 📊 Large CSV Processing
Supports datasets ranging from a few MB to over **1 GB**.

Two training modes:

- **Sample Mode**
  - Fast training using a subset of data
  - TF-IDF Vectorizer
  - SGD Classifier

- **Streaming Mode**
  - Memory-efficient chunk processing
  - Hashing Vectorizer
  - Incremental training using `partial_fit()`
  - Suitable for very large datasets

### 🤖 Real-Time Prediction
- Predict sentiment instantly from custom text input
- Clean and responsive user interface

### 💾 Model Management
- Save trained models as `.pkl`
- Save vectorizers separately
- Reload previously trained models

### 🧹 Automated Text Cleaning
- URL removal
- HTML tag removal
- Lowercasing
- Punctuation removal
- Whitespace normalization
- NLP-friendly preprocessing

---

# 📁 Project Structure

```text
Sentiment-Studio/
│
├── streamlit_sentiment_large.py
├── Reviews.csv
├── large_sent_model.pkl
├── large_sent_vectorizer.pkl
├── requirements.txt
└── README.md
```

---

# ⚙️ How It Works

## Step 1 — Load Dataset

The application automatically loads:

```
Reviews.csv
```

Place the dataset in the project folder.

You can also specify a custom local CSV path if needed.

---

## Step 2 — Choose Training Mode

### ⚡ Sample Mode

- Uses a subset of the dataset
- Faster training
- TF-IDF + SGDClassifier
- Ideal for experimentation

---

### 🚀 Streaming Mode

- Reads CSV in chunks
- Uses HashingVectorizer
- Incremental learning with `partial_fit()`
- Designed for datasets larger than **500 MB**

---

# 📦 Installation

Clone the repository

```bash
git clone https://github.com/Arzoo-Sarwari-18/Sentiment-Studio.git
```

Navigate into the project

```bash
cd Sentiment-Studio
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
streamlit run streamlit_sentiment_large.py
```

---

# 🌐 Deployment

This project can be deployed on:

- Streamlit Community Cloud
- Hugging Face Spaces
- Render
- Railway

Simply upload the repository with `Reviews.csv`, and the application is ready to use.

---

# 📈 Output

After training, the application provides:

- ✅ Validation Accuracy
- ✅ Classification Report
- ✅ Saved Model (`.pkl`)
- ✅ Saved Vectorizer
- ✅ Real-Time Sentiment Prediction

---

# 🛠 Tech Stack

- Python
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- TF-IDF Vectorizer
- Hashing Vectorizer
- SGDClassifier

---

# 📌 Future Improvements

- Interactive sentiment distribution charts
- Deep Learning models (LSTM, BERT)
- Multi-language sentiment analysis
- Batch CSV prediction
- Export predictions to CSV/Excel
- Explainable AI (SHAP/LIME)
- REST API integration

---

# 👩‍💻 Author

**Arzoo Sarwari** AI Student | Data Scientist | ML Enthusiast

---

⭐ If you found this project helpful, consider giving it a **Star**!