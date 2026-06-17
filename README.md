Spam Message Classifier

A Machine Learning project that classifies SMS messages as Spam or Ham (Not Spam) using different Natural Language Processing (NLP) feature extraction techniques:

Bag of Words (BoW)
TF-IDF
Word2Vec
Project Overview

Spam messages are unwanted messages sent in bulk, often containing advertisements, scams, or phishing attempts. This project builds and compares multiple text representation techniques to classify SMS messages accurately.

The objective is to evaluate how different text vectorization methods affect spam detection performance.

Dataset

The project uses the SMS Spam Collection Dataset, which contains labeled SMS messages:

Ham → Legitimate messages
Spam → Unwanted promotional or fraudulent messages
Sample Data
Label	Message
ham	I'll call you later
spam	Congratulations! You've won a free ticket. Call now!
Data Preprocessing

The following preprocessing steps are applied:

Convert text to lowercase
Remove special characters and punctuation
Tokenization
Stopword removal
Lemmatization using NLTK WordNetLemmatizer
Text reconstruction

Example:

Original:
"Congratulations! You've won a FREE ticket."

Processed:
"congratulation free ticket"
Feature Engineering
1. Bag of Words (BoW)

Converts text into a fixed-length vector based on word frequency.

Example:

Vocabulary:
["free", "win", "ticket"]

Message:
"free ticket"

Vector:
[1, 0, 1]
2. TF-IDF

Measures the importance of words based on:

TF (Term Frequency)
×
IDF (Inverse Document Frequency)

Frequently occurring words across all documents receive lower importance, while unique words receive higher importance.

3. Word2Vec

Word embeddings are generated using the Word2Vec model.

For each message:

Convert message into tokens
Obtain vector representation of each word
Compute the average of all word vectors
Use the resulting vector as the document representation

This captures semantic relationships between words.

Models Used

The following machine learning algorithms can be trained on the generated features:

Multinomial Naive Bayes
Random Forest


Project Workflow
Dataset
   │
   ▼
Text Preprocessing
   │
   ▼
Feature Extraction
 ├── Bag of Words
 ├── TF-IDF
 └── Word2Vec
   │
   ▼
Train/Test Split
   │
   ▼
Model Training
   │
   ▼
Prediction
   │
   ▼
Evaluation

Evaluation Metrics

The models are evaluated using:

Accuracy
Precision
Recall
F1 Score
Confusion Matrix

Since spam datasets are often imbalanced, Precision and Recall are important metrics.

Technologies Used
Python
Pandas
NumPy
NLTK
Scikit-Learn
Gensim
Matplotlib
Seaborn
Results

Performance comparison can be made across:

Technique	Accuracy
Bag of Words  97%
TF-IDF	98%
Word2Vec	73%
