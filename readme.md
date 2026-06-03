# 🎬 IMDB Movie Reviews NLP Project

## 📌 Project Overview

This project demonstrates the complete Natural Language Processing (NLP) pipeline using the IMDB Movie Reviews Dataset containing 50,000 movie reviews.

The goal is to understand how textual data is transformed into numerical representations that Machine Learning algorithms can process.

The project covers:

* Text Preprocessing
* Corpus Analysis
* Vocabulary Extraction
* One Hot Encoding
* Bag of Words (BoW)
* Bi-Gram and Tri-Gram Models
* TF-IDF Feature Extraction
* Data Visualization
* Real-World Applications of NLP

---

## 📂 Dataset

Dataset Used:

IMDB Dataset of 50K Movie Reviews

Source:
https://www.kaggle.com/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews

### Dataset Information

* Total Reviews: 50,000
* Positive Reviews: 25,000
* Negative Reviews: 25,000
* Task Type: Binary Sentiment Classification

---

## 🎯 Objectives

The project aims to:

1. Clean and preprocess textual data.
2. Calculate corpus statistics.
3. Understand vocabulary creation.
4. Convert text into machine-readable numerical features.
5. Compare different feature extraction techniques.
6. Visualize textual patterns and vocabulary growth.
7. Understand real-world applications of NLP.

---

# Problem 1: Text Preprocessing

## Techniques Applied

### 1. Lowercasing

Converts all text into lowercase.

Example:

Movie → movie

### 2. HTML Tag Removal

Removes HTML tags from reviews.

Example:

<p>Great Movie</p>

becomes

Great Movie

### 3. URL Removal

Removes hyperlinks and web addresses.

### 4. Punctuation Removal

Removes punctuation marks.

Example:

Amazing!!!

becomes

Amazing

### 5. Stopword Removal

Removes frequently occurring words that contribute little meaning.

Examples:

* the
* is
* are
* was
* were

### 6. Stemming

Reduces words to their root form.

Examples:

* liked → like
* liking → like
* likes → like

---

# Problem 2: Corpus Statistics

The following statistics were calculated:

### Total Number of Words

Represents the total count of all words present in the corpus.

### Vocabulary Size

Represents the number of unique words present in the corpus.

Formula:

Vocabulary = Unique Words in Corpus

---

# Problem 3: One Hot Encoding

One Hot Encoding converts text into binary vectors.

Example:

Vocabulary:

[good, movie, bad]

Sentence:

good movie

Vector:

[1,1,0]

### Advantages

* Easy to implement
* Interpretable

### Limitations

* High dimensionality
* Does not capture context

---

# Problem 4: Bag of Words (BoW)

Bag of Words converts text into word-frequency vectors.

Example:

Sentence:

good movie good acting

Vocabulary:

[good, movie, acting]

Vector:

[2,1,1]

### Advantages

* Captures frequency information
* Widely used baseline model

### Limitations

* Ignores word order
* Ignores semantics

---

# Problem 5: Bi-Gram and Tri-Gram Models

## Bi-Gram

Considers pairs of consecutive words.

Example:

"I love movies"

Bi-Grams:

* I love
* love movies

## Tri-Gram

Considers groups of three consecutive words.

Example:

"I love watching movies"

Tri-Grams:

* I love watching
* love watching movies

### Observation

As the n-gram size increases:

* Context improves
* Vocabulary size grows rapidly
* Memory requirements increase
* Training time increases

---

# Problem 6: TF-IDF

TF-IDF stands for:

Term Frequency – Inverse Document Frequency

Formula:

TF-IDF = TF × IDF

Where:

TF = Frequency of word in a document

IDF = log(Total Documents / Documents Containing Word)

### Advantages

* Gives importance to meaningful words
* Reduces influence of common words
* Improves text classification performance

---

# 📊 Visualizations Included

The notebook contains the following visualizations:

### 1. Sentiment Distribution

Shows the number of positive and negative reviews.

### 2. Word Cloud

Displays the most frequent words in the corpus.

### 3. Top 20 Most Frequent Words

Highlights commonly occurring terms.

### 4. Bag of Words Frequency Analysis

Shows word occurrence counts.

### 5. Vocabulary Growth Comparison

Compares:

* One Hot Encoding
* Bag of Words
* Bi-Gram
* Tri-Gram

### 6. Top TF-IDF Words

Shows words with the highest IDF scores.

---

# 🏢 Real-World Applications

The techniques used in this project are widely applied in:

### Sentiment Analysis

Used by companies such as Netflix, Amazon, IMDb, and YouTube to understand customer opinions.

### Recommendation Systems

Movie and product recommendation engines.

### Customer Feedback Analysis

Understanding customer satisfaction and complaints.

### Review Classification

Automatic classification of positive and negative reviews.

### Spam Detection

Email and message filtering systems.

### Social Media Monitoring

Analyzing public opinions and trends.

### Chatbots and Virtual Assistants

Understanding user intent and generating responses.

---

# 🛠 Technologies Used

* Python
* Pandas
* NumPy
* NLTK
* Scikit-Learn
* Matplotlib
* Seaborn
* WordCloud
* Google Colab

---

# 📈 Key Learnings

After completing this project, you will understand:

* Text preprocessing techniques
* Corpus statistics
* Vocabulary creation
* Feature engineering for NLP
* One Hot Encoding
* Bag of Words
* N-Gram Models
* TF-IDF
* Visualization of text data
* Real-world NLP applications

---

# 🚀 Future Improvements

The project can be extended using:

* Word2Vec
* FastText
* GloVe
* LSTM
* GRU
* BERT
* RoBERTa
* Transformer Models

These approaches capture semantic meaning and achieve significantly better performance than traditional methods.

---

# 👨‍💻 Author

Rahul

B.Tech Computer Science Engineering

NLP Mini Project

2026
