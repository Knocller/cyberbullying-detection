# Cyberbullying Detection Using SVM and LSTM

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Knocller/cyberbullying-detection/blob/main/Cyberbullying_Detection_SVM_LSTM.ipynb)

## Project Overview

This project uses Natural Language Processing (NLP), machine learning, and deep learning to identify different types of cyberbullying in social media text.

It compares Support Vector Machine (SVM) and Long Short-Term Memory (LSTM) models to evaluate their effectiveness in multiclass text classification.

## Objectives

- Detect cyberbullying in online messages.
- Classify messages into different cyberbullying categories.
- Apply text preprocessing and feature extraction techniques.
- Compare traditional machine learning and deep learning approaches.
- Evaluate model performance using multiple classification metrics.

## Dataset

- **Source:** Cyberbullying Classification Dataset — Kaggle
- **Records after cleaning:** 43,844
- **Number of classes:** 6
- **Data type:** Social media text
- **Task:** Multiclass text classification

### Classification Categories

- Age
- Ethnicity
- Gender
- Religion
- Other Cyberbullying
- Not Cyberbullying

## Technologies Used

| Category | Technologies |
|----------|--------------|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Deep Learning | TensorFlow, Keras |
| Text Processing | NLP, TF-IDF, Tokenization |
| Development Environment | Google Colab |

## Project Workflow

1. Dataset loading and inspection
2. Exploratory data analysis (EDA)
3. Data cleaning and duplicate handling
4. Text preprocessing and normalization
5. Class distribution analysis
6. Feature extraction using TF-IDF
7. Text tokenization and sequence padding
8. Training and testing data preparation
9. SVM model training
10. LSTM model training
11. Model evaluation and comparison
12. Results interpretation

## Models Implemented

### 1. Support Vector Machine (SVM)

The SVM model uses TF-IDF features to convert text into numerical representations and classify messages into cyberbullying categories.

TF-IDF assigns importance to words based on their frequency within individual messages and across the dataset.

### 2. Long Short-Term Memory (LSTM)

The LSTM model processes tokenized text sequences to learn patterns and relationships between words.

It explores how sequential deep learning can capture information from social media messages.

## Model Performance

The following results are based on the saved evaluation outputs in the notebook.

| Model | Accuracy | Macro F1-Score |
|-------|----------|----------------|
| **SVM** | **86.85%** | **85.36%** |
| LSTM | 85.71% | 84.32% |

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Macro F1-Score
- Confusion Matrix
- Classification Report

Macro F1-score gives equal importance to each classification category, making it useful for comparing performance across all six classes.

## Key Findings

- SVM achieved the highest accuracy of 86.85%.
- SVM outperformed LSTM by 1.14 percentage points in accuracy.
- SVM achieved a higher Macro F1-score by 1.04 percentage points.
- Both models achieved accuracy above 85%.
- TF-IDF combined with SVM provided a strong baseline for this text classification task.
- The results demonstrate that a traditional machine learning model can outperform a deep learning model under the tested conditions.

## Limitations

- Sarcasm and indirect harassment can be difficult to identify.
- Individual messages may lack important conversational context.
- Slang, abbreviations, and spelling variations can affect predictions.
- Performance may vary across social media platforms and different populations.
- Dataset labels may contain ambiguity or bias.
- The models require further validation before real-world deployment.

## Future Improvements

- Experiment with transformer-based models such as BERT and RoBERTa.
- Perform additional hyperparameter optimization.
- Evaluate performance on external datasets.
- Explore multilingual cyberbullying detection.
- Investigate model explainability using SHAP or LIME.
- Develop an interactive prediction interface using Streamlit or Gradio.
- Evaluate fairness and potential classification bias.

## How to Run

1. Click the **Open in Colab** badge at the top of this README.
2. Download the Cyberbullying Classification dataset from Kaggle.
3. Upload the required CSV file when prompted.
4. Run the notebook cells in sequential order.
5. Review the visualizations, classification reports, and model comparison results.

A GPU runtime is recommended for faster LSTM training.

## Repository Structure

- `Cyberbullying_Detection_SVM_LSTM.ipynb` — Complete analysis, preprocessing, model training, and evaluation.
- `README.md` — Project documentation and results.
- `.gitignore` — Python-related file exclusions.

## Skills Demonstrated

- Natural Language Processing
- Exploratory Data Analysis
- Data Cleaning and Preprocessing
- Feature Engineering
- Text Classification
- Machine Learning
- Deep Learning
- Model Evaluation
- Data Visualization
- Comparative Model Analysis

## Responsible AI

This project is intended for educational and research purposes. Automated cyberbullying detection can produce false positives and false negatives. Human review and contextual understanding are important before taking moderation actions.

## Conclusion

This project demonstrates an end-to-end NLP workflow for cyberbullying detection using traditional machine learning and deep learning techniques.

SVM achieved the best performance in this experiment, with an accuracy of 86.85% and a Macro F1-score of 85.36%. The comparison highlights the importance of evaluating multiple approaches when selecting a model for text classification.

## Author

**Rohan**

Computer Science Undergraduate | Data Science & AI

[GitHub Profile](https://github.com/Knocller)
