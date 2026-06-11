# Intelligent News Topic Discovery and Classification using BERTopic and DistilBERT

## Overview

This project implements a hybrid Natural Language Processing (NLP) system that combines unsupervised topic modeling and supervised text classification to automatically analyze and categorize news articles.

The solution leverages BERTopic for discovering latent topics from large collections of news articles and DistilBERT for high-performance multi-class news classification.

The pipeline enables automatic topic extraction, topic visualization, document clustering, and category prediction across multiple news domains.

## Features

* Unsupervised Topic Modeling using BERTopic
* Transformer-Based Document Embeddings
* Topic Discovery from Raw News Articles
* Topic Merging and Refinement
* Multi-Class News Classification
* DistilBERT Fine-Tuning
* Semantic Text Representation
* Topic Visualization and Analysis
* Confidence-Based Predictions
* End-to-End NLP Pipeline



Raw News Articles
        │
        ▼
Text Preprocessing
        │
 ┌──────┴─────────┐
 ▼                ▼
BERTopic      DistilBERT
(Unsupervised) (Supervised)
 ▼                ▼
Topic Groups   Category Labels
 ▼                ▼
Topic Analysis  Predictions
        │
        ▼
News Intelligence Dashboard



## Unsupervised Topic Modeling

The project uses BERTopic to automatically discover hidden themes and topics from news articles without requiring labeled training data.

Techniques Used:

* BERTopic
* Sentence Transformers (all-MiniLM-L6-v2)
* CountVectorizer
* Maximal Marginal Relevance (MMR)
* Topic Reduction
* Topic Merging
* N-Gram Extraction
* Custom Stop Word Processing

The model generates semantically meaningful topics by clustering transformer embeddings and extracting representative keywords.

## Supervised News Classification

The supervised pipeline fine-tunes DistilBERT for multi-class news classification across 30 news categories.

Categories include:

- Business
- Health
- Technology
- Sports
- Travel
- Climate
- US Politics
- World Politics
- Education
- Wellness
- Entertainment

and many more.

## Technologies Used

### NLP

- BERTopic
- DistilBERT
- Sentence Transformers
- Transformers

### Machine Learning

- Scikit-Learn
- TensorFlow
- Hugging Face

### Data Processing

- Pandas
- NumPy

### Topic Modeling

- BERTopic
- CountVectorizer
- MMR Representation Model
