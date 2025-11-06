# 5 Language Identifier Classifier using Public Hugging Face Datasets

## Project Overview
This project aims to build a machine learning model capable of identifying the language of a given text input. It focuses on five languages — **Swahili, English, Spanish, Hindi, and Aragonese** — using natural language processing (NLP) techniques. The goal is to accurately classify each text snippet into its correct language category.

The project leverages the Hugging Face public datasets and applies standard NLP preprocessing, feature extraction, and classification workflows. It serves as a practical example of applying text classification techniques for multilingual tasks, relevant to real-world applications such as language detection in chatbots, translation systems, and social media monitoring.



## Dataset Description
The dataset used in this project was sourced from the **Hugging Face Datasets Library**, which provides text samples for multiple languages. Each record consists of:
- A **text input** (sentence or phrase)
- A **language label** corresponding to one of the five target languages

Key steps performed on the dataset include:
- Loading and exploring language samples
- Cleaning and preprocessing text (tokenization, lowercasing, punctuation removal)
- Splitting into training, validation, and test sets
- Converting text into numerical form using TF-IDF and n-gram vectorization techniques



## Model Architecture
The classification pipeline follows a traditional machine learning approach for NLP:
1. **Text Preprocessing** — Cleaning and tokenizing text to prepare for vectorization.  
2. **Feature Extraction** — Using **TF-IDF** with **n-grams** to capture linguistic features.  
3. **Model Training** — Multiple models were tested, including:
   - Logistic Regression  
   - Multinomial Naïve Bayes  
   - Support Vector Machine (SVM)
4. **Model Evaluation** — The model performance was assessed on a separate test set using accuracy and other classification metrics.

The final model selection was based on overall accuracy and generalization to unseen data.



## Results & Evaluation
The trained model demonstrated strong performance in distinguishing between the five languages, achieving high validation and test accuracy. Evaluation metrics included:

- **Accuracy Score**: The proportion of correctly predicted labels  
- **Confusion Matrix**: To visualize classification strengths and misclassifications  
- **Classification Report**: Including precision, recall, and F1-score for each language  

The results show that TF-IDF combined with a linear classifier (such as Logistic Regression or SVM) is effective for multilingual text classification tasks, even with closely related languages like Spanish and Aragonese.

