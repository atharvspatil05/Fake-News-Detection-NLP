# Fake News Detection using Natural Language Processing

## Project Overview
Fake news has become a major challenge in the digital information ecosystem.  
This project applies **Natural Language Processing (NLP)** and **Machine Learning techniques** to automatically classify news articles as **real or fake**.

The objective is to explore both classical machine learning approaches and deep learning methods for detecting misinformation in textual news content.

---

## Methodology

The project follows a typical NLP pipeline:

1. **Data preprocessing**
   - Removing punctuation and stopwords
   - Tokenization
   - Text normalization

2. **Feature extraction**
   - Bag-of-Words representation
   - TF-IDF vectorization
   - Word embeddings for deep learning models

3. **Model training**

Two approaches are explored:

### Classical Machine Learning
- Naive Bayes classifier
- TF-IDF vector representation of news articles

### Deep Learning Approach
- Convolutional Neural Network (CNN)
- Trainable word-embedding layer

---

## Implementation

The computational experiments are implemented in:

fake_news_classification.ipynb


The notebook demonstrates:

- dataset preprocessing
- feature extraction
- model training
- performance comparison between models

---

## Results

The models were evaluated using standard classification metrics such as:

- Accuracy
- Precision
- Recall
- F1-score

The deep learning model achieved significantly higher performance compared to the classical baseline model.

---

## Technologies Used

- Python
- TensorFlow / Keras
- Scikit-learn
- Pandas
- NumPy
- Natural Language Processing

---

## Future Work

Possible improvements include:

- Implementing **transformer-based models such as BERT**
- Expanding the dataset with larger news corpora
- Deploying the model as a **real-time fake news detection API**

---

## Author

Atharv Patil  
