# 🚀 NLP Preprocessing App

An interactive web application built with **Streamlit** to demonstrate and visualize fundamental Natural Language Processing (NLP) techniques. This tool allows users to input raw text and observe how different preprocessing steps transform the data for machine learning models.

## 📋 Table of Contents
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [System Architecture](#-system-architecture)
- [Installation & Setup](#-installation--setup)
- [Usage](#-usage)
- [Project Structure](#-project-structure)

## ✨ Features
* **Tokenization:** Splits text into sentences, words, and characters.
* **Text Cleaning:** Automated pipeline to remove punctuation, numbers, and stopwords using **spaCy**.
* **Stemming Comparison:** Side-by-side comparison of **Porter** vs. **Lancaster** stemming algorithms.
* **Lemmatization:** Advanced morphological analysis using **spaCy** to find the base root of words (with POS tags).
* **Bag of Words (BoW):** Visualizes word frequency distributions using **Scikit-learn** and **Matplotlib**.

## 🛠 Tech Stack

| Component | Technology Used | Purpose |
| :--- | :--- | :--- |
| **Frontend/UI** | [Streamlit](https://streamlit.io/) | Interactive web interface |
| **Language** | Python 3.10+ | Core logic |
| **NLP Core** | [NLTK](https://www.nltk.org/) | Tokenization and Stemming |
| **NLP Advanced** | [spaCy](https://spacy.io/) | Lemmatization and Stopword removal |
| **ML Utilities** | [Scikit-learn](https://scikit-learn.org/) | CountVectorizer (Bag of Words) |
| **Data Handling** | Pandas | Dataframe manipulation and display |
| **Visualization** | Matplotlib | Pie charts for word frequency |

## 🏗 System Architecture

The application follows a **Streamlit Monolithic Architecture**. It processes data in real-time based on user interaction without a separate backend API.

```mermaid
graph TD
    A[User Input] -->|Enter Text| B(Streamlit Interface)
    B -->|Select Technique| C{Processing Logic}
    
    C -->|Tokenization| D[NLTK Tokenizer]
    C -->|Text Cleaning| E[spaCy Stopwords/String Ops]
    C -->|Stemming| F[NLTK Porter/Lancaster]
    C -->|Lemmatization| G[spaCy Model en_core_web_sm]
    C -->|Bag of Words| H[Sklearn CountVectorizer]
    
    D --> I[Output Layer]
    E --> I
    F --> I
    G --> I
    H --> I
    
    I -->|Render| J[Dataframes, Charts & Text]