# 📰 Fake News Detection System using Machine Learning

## 📌 Project Overview

Fake news has become a serious issue in today's digital world. With the rapid spread of information through social media and online platforms, it has become difficult to distinguish between real and fake news.

This project builds a **Machine Learning-based Fake News Detection System** that classifies news articles as **Fake** or **Real** using **Natural Language Processing (NLP)** techniques.

The system uses **TF-IDF (Term Frequency–Inverse Document Frequency)** for feature extraction and a **Logistic Regression classifier** for prediction.

This project demonstrates a complete end-to-end machine learning pipeline, from data preprocessing to model evaluation and testing.

---

## ▶️ Open in Google Colab

You can open and run this project directly in Google Colab:

https://colab.research.google.com/drive/1lCqR_NE0IQwWUYcZpAqQ4Wpz2_bnTsjZ?usp=sharing

---

## 🎯 Objectives

- Understand and preprocess textual news data  
- Convert text into numerical features using TF-IDF  
- Train a Machine Learning classification model  
- Evaluate model performance using standard metrics  
- Predict whether a news article is Fake or Real  

---

## 🛠️ Technologies Used

- Python  
- Google Colab  
- NumPy  
- Pandas  
- Scikit-learn  
- NLTK  
- Matplotlib  
- Seaborn  

---

## 📂 Project Structure
```
fake-news-detection-ml/
│
├── Fake_News_Detection_System.ipynb # Main project notebook
├── requirements.txt # Required Python libraries
├── .gitignore # Git ignore configuration
└── README.md # Project documentation
```

---

## 📥 Dataset Source

The dataset used in this project is publicly available on Kaggle:

Fake and Real News Dataset:  
https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset

Download the following files from the dataset:

- Fake.csv  
- True.csv  

Upload these files to the same directory as the notebook before running the project.

---

## ⚙️ How to Run the Project

### Step 1: Install Requirements

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

### Step 2: Download Dataset

Download the dataset files:

- Fake.csv

- True.csv

Upload them to the same directory as the notebook.

### Step 3: Run the Notebook

Open the notebook:

**Fake_News_Detection_System.ipynb**

Run all cells from top to bottom.

---

## 🔄 Project Workflow

1. Import required libraries

2. Load and combine the dataset

3. Perform exploratory data analysis (EDA)

4. Clean and preprocess text data

5. Convert text into numerical features using TF-IDF

6. Train Logistic Regression model

7. Evaluate model performance

8. Test model on custom news articles

---

## 🤖 Model Details

- Feature Extraction: TF-IDF

- Algorithm: Logistic Regression

- Task: Binary Classification (Fake vs Real)

- Input: News article text

- Output: Fake or Real prediction

---

## 📊 Model Performance

The model achieved high accuracy on the test dataset and demonstrated strong performance in classifying fake and real news.

Evaluation metrics used:

- Accuracy Score

- Classification Report

- Confusion Matrix

---

## ⚠️ Limitations

- The model learns patterns in writing style, not factual truth.

- Performance may decrease on very short headlines.

- The dataset mainly contains political news.

- It does not verify factual correctness from external sources.

---

## 🚀 Future Improvements

- Train on more diverse and global datasets

- Use advanced deep learning models such as LSTM or BERT

- Improve feature engineering techniques

- Deploy the model as a web-based application

---

## 👨‍💻 Author

Machine Learning Project

Developed as part of AI/ML Internship

---

## 📌 Final Note

This project demonstrates a complete and structured Machine Learning pipeline for fake news detection using open-source tools and Natural Language Processing techniques.

---
