# SMS Spam Detection using Machine Learning

A Machine Learning web application that classifies SMS messages as Spam or Not Spam using Natural Language Processing (NLP) and Streamlit.

## Preview

![SMS Spam Detection App](screenshots/homepage.png)

## Features

- Detects Spam and Not Spam SMS
- Text preprocessing using NLTK
- TF-IDF Vectorization
- Multinomial Naive Bayes Classifier
- Interactive Streamlit Web App

## Tech Stack

- Python
- Streamlit
- Scikit-learn
- NLTK
- Pandas
- NumPy

## Dataset

SMS Spam Collection Dataset

## Model Accuracy

95.94%

## Project Structure

```
SMS-Spam-Detection/
│
├── app.py
├── model.pkl
├── vectorizer.pkl
├── spam.csv
├── sms-spam-classifier.ipynb
├── requirements.txt
└── README.md
```

## Installation

```bash
git clone https://github.com/yourusername/SMS-Spam-Detection.git

cd SMS-Spam-Detection

pip install -r requirements.txt

streamlit run app.py
```

## Future Improvements

- Deep Learning (LSTM/BERT)
- Better Spam Detection
- Email Spam Classification
- Modern Spam Dataset