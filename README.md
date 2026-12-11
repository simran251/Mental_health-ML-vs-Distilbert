# Mental Health Detection: Classical ML vs DistilBERT

## 1. Project Overview

This project uses Natural Language Processing (NLP) and Machine Learning
to classify text into five mental health-related categories.

The project compares traditional machine learning algorithms with
DistilBERT, a transformer-based language model.

## 2. Objectives

- Classify text into five categories.
- Apply text preprocessing and feature extraction.
- Implement classical machine learning algorithms.
- Fine-tune and evaluate DistilBERT.
- Compare model performance using accuracy and classification metrics.
- Explore an ensemble approach using majority voting.

## 3. Categories

The project uses the following five classes:

1. Anxiety
2. Depression
3. Loneliness
4. Normal
5. Suicidal

## 4. Dataset

- Total records: 28,518
- Training records: 22,814
- Testing records: 5,704
- Number of categories: 5

The dataset contains text samples and their corresponding category labels.
Add the original dataset source and license here before publishing.

## 5. Models Implemented

### Classical Machine Learning

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)
- Multinomial Naive Bayes

### Ensemble Learning

A Hard Voting Ensemble combines predictions from Logistic Regression,
Random Forest, and Naive Bayes.

### Deep Learning / Transformer

- DistilBERT: A pretrained transformer model fine-tuned for
  five-class text classification.


### ROC-AUC Comparison

| Model | Macro ROC-AUC |
|---|---:|
| DistilBERT | 93.20% |
| Logistic Regression | 91.04% |
| Naive Bayes | 89.51% |
| SVM | 89.18% |
| Random Forest | 88.09% |

DistilBERT achieved the highest Macro ROC-AUC score of 93.20%.

## 7. Project Structure

```text
Mental_health-ML-vs-Distilbert/
|
|-- notebooks/
|   |-- Notebook1.ipynb
|   |-- Notebook2.ipynb
|   |-- Transformer.ipynb
|   |-- improvements.ipynb
|
|-- models/
|   |-- mental_health_ml_models.pkl
|   |-- distilbert_mental_health_model.zip
|
|-- results/
|   |-- fig3_confusion_matrices.png
|   |-- model_accuracy_comparison.png
|   |-- model_comparison.csv
|   |-- roc_auc_comparison.csv
|   |-- roc_auc_comparison.png
|   |-- v6_classification_metrics.png
|-- screenshots/
|-- docs/
|-- src/
|
|-- README.md
|-- requirements.txt
|-- .gitignore
|-- .gitattributes
```

## 8. Technologies Used

- Python
- Google Colab
- Pandas and NumPy
- Scikit-learn
- NLTK
- Hugging Face Transformers
- PyTorch
- TF-IDF Vectorization
- Git and GitHub
- Git LFS

## 9. How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Open the notebooks folder.
4. Run the notebooks in Google Colab or Jupyter Notebook.
5. Make sure the dataset is available at the path expected by the notebook.
6. Follow the notebook cells to preprocess data, train models, and evaluate results.

Large model files are stored using Git LFS. Download them with:

```bash
git lfs install
git lfs pull
```

## 10. Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC-AUC (Macro One-vs-Rest)

## 11. Limitations

- Model predictions depend on the dataset and training process.
- Text may contain context or expressions that are difficult to classify.
- Accuracy does not represent every aspect of model performance.
- Results may differ with different data and configurations.

## 12. Future Improvements

- Improve classification of difficult categories.
- Experiment with additional transformer models.
- Develop a user-friendly web interface.
- Add more diverse and representative training data.
- Perform further model evaluation and error analysis.

## 13. Disclaimer

This project is developed for educational and research purposes.
It is not a clinical diagnostic system and must not be used as a
replacement for professional mental health assessment or support.

## 14. Author

**Project:** Mental Health Detection – Classical ML vs DistilBERT
