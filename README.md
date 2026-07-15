# Search Engine using TF-IDF and Cosine Similarity

A classical **Information Retrieval (IR)** project built from scratch
using **Python, NLTK, Scikit-learn, TF-IDF, and Cosine Similarity**.
This project indexes a collection of textual passages and retrieves the
most relevant passages for a user query based on lexical similarity.

------------------------------------------------------------------------

## Project Overview

This notebook demonstrates the complete lifecycle of building a search
engine without using embeddings or LLMs.

Pipeline:

``` text
Dataset
   │
   ▼
Sentence Tokenization
   │
   ▼
Text Preprocessing
   │
   ├── Remove special characters
   ├── Lowercase
   ├── Stopword removal
   ├── POS Tagging
   └── POS-aware Lemmatization
   │
   ▼
Clean Corpus
   │
   ▼
TF-IDF Vectorization
   │
   ▼
TF-IDF Matrix
   │
──────────────────────────────────────────────
              Search Phase
──────────────────────────────────────────────
   │
   ▼
User Query
   │
   ▼
Same Preprocessing
   │
   ▼
TF-IDF Transform
   │
   ▼
Cosine Similarity
   │
   ▼
Rank Documents
   │
   ▼
Top-K Results
```

------------------------------------------------------------------------

# Features

-   Sentence tokenization
-   Text cleaning using Regular Expressions
-   Stopword removal
-   POS-aware Lemmatization (WordNet)
-   TF-IDF Vectorizer
-   Cosine Similarity based retrieval
-   Ranked search results
-   Modular preprocessing pipeline
-   Query preprocessing identical to corpus preprocessing

------------------------------------------------------------------------

# Technologies Used

-   Python
-   NLTK
-   Scikit-learn
-   NumPy
-   Regular Expressions (re)

------------------------------------------------------------------------

# Preprocessing Pipeline

Each document undergoes the following preprocessing steps:

1.  Remove non-alphabetic characters
2.  Convert to lowercase
3.  Tokenize into words
4.  Remove stopwords
5.  POS Tagging
6.  POS-aware Lemmatization
7.  Reconstruct cleaned sentence

This ensures both the dataset and user queries are represented
consistently.

------------------------------------------------------------------------

# Why POS-aware Lemmatization?

Instead of plain lemmatization, the project first predicts the
Part-of-Speech of each word and then performs lemmatization.

Example:

  Word      POS         Lemma
  --------- ----------- -------
  better    Adjective   good
  running   Verb        run

This improves normalization compared to standard lemmatization.

------------------------------------------------------------------------

# TF-IDF Representation

Each cleaned document is converted into a TF-IDF vector.

The notebook uses:

-   Unigrams + Bigrams
-   Sparse matrix representation
-   Shared vocabulary for both corpus and query

Example:

``` python
tf = TfidfVectorizer(ngram_range=(1,2))
```

------------------------------------------------------------------------

# Search Workflow

``` text
User Query
      │
      ▼
Preprocess
      │
      ▼
TF-IDF Transform
      │
      ▼
Cosine Similarity
      │
      ▼
Similarity Scores
      │
      ▼
Sort Scores
      │
      ▼
Return Top-K Documents
```

------------------------------------------------------------------------

# Repository Structure

``` text
.
├── Search_Engine_using_TF_IDF_and_Cosine_Similarity.ipynb
├── README.md
└── requirements.txt (optional)
```

------------------------------------------------------------------------

# Installation

Clone the repository

``` bash
git clone <repository-url>
cd <repository-folder>
```

Install dependencies

``` bash
pip install nltk scikit-learn numpy
```

Download NLTK resources

``` python
import nltk

nltk.download("punkt_tab")
nltk.download("stopwords")
nltk.download("wordnet")
nltk.download("averaged_perceptron_tagger_eng")
```

------------------------------------------------------------------------

# Running the Project

Open the notebook and execute cells sequentially.

The workflow is:

1.  Load dataset
2.  Tokenize into sentences
3.  Build cleaned corpus
4.  Create TF-IDF vectors
5.  Enter a search query
6.  Retrieve Top-K similar passages

------------------------------------------------------------------------

# Example Query

    How can I control my anger?

The query is preprocessed before comparison with every document in the
corpus.

------------------------------------------------------------------------

# Learning Outcomes

This project demonstrates:

-   Classical Information Retrieval
-   TF-IDF mathematics in practice
-   Sparse vector representations
-   Cosine Similarity
-   Text preprocessing
-   Lexical search
-   Document ranking

------------------------------------------------------------------------

# Limitations

This is a **lexical search engine**.

It retrieves documents based on shared words.

It **does not understand semantic meaning**.

Example:

Query:

    How can I control my anger?

may retrieve a passage containing the word **anger** multiple times,
even if it does not discuss controlling anger.

Modern embedding-based search engines overcome this limitation.

------------------------------------------------------------------------

# Future Improvements

-   Sentence Transformers
-   BERT Embeddings
-   FAISS Vector Database
-   Semantic Search
-   Hybrid Search
-   Streamlit Interface
-   RAG Pipeline

------------------------------------------------------------------------

# Author

Developed as a learning project to understand the complete pipeline of
building a classical search engine using TF-IDF and Cosine Similarity
from scratch.

If you found this project useful, feel free to ⭐ the repository.
