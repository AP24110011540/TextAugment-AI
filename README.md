# 🤖 TextAugment AI – AI-Powered Text Augmentation and Content Moderation

## 📌 Project Overview

TextAugment AI is a Natural Language Processing (NLP) project that generates meaningful paraphrases while preserving the original semantic meaning of text.

The project combines transformer-based text generation, synonym replacement, semantic similarity filtering and multi-label classification to support toxic comment detection and content moderation.

## 🎯 Objectives

- Generate alternative versions of existing text.
- Preserve semantic meaning during text augmentation.
- Filter paraphrases using semantic similarity.
- Identify toxic and inappropriate comments.
- Improve training data using text augmentation.
- Compare baseline and augmented classification models.

## 📊 Dataset

**Dataset:** Jigsaw Toxic Comments Dataset

The dataset contains six classification labels:

1. Toxic
2. Severe Toxic
3. Obscene
4. Threat
5. Insult
6. Identity Hate

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- PyTorch
- Hugging Face Transformers
- Scikit-learn
- NLTK
- Sentence Transformers
- Gradio
- Matplotlib

## 🔄 Project Workflow

### 1. Data Preprocessing
- Handle missing values.
- Remove empty comments.
- Clean and normalize text.
- Prepare multi-label target variables.

### 2. Text Augmentation

**T5-Based Paraphrasing**

Uses `humarin/chatgpt_paraphraser_on_T5_base` to generate alternative sentences.

**Synonym Replacement**

Uses NLTK WordNet to replace selected words with suitable synonyms.

### 3. Semantic Similarity Filtering

Uses `sentence-transformers/all-MiniLM-L6-v2` to calculate cosine similarity between original and generated sentences.

Similarity filtering:
- Minimum: 0.80
- Maximum: 0.98

### 4. Manual Review

Generated paraphrases are saved for human review and approval before being included in augmented training data.

### 5. Multi-Label Classification

The project uses:
- TF-IDF Vectorization
- One-vs-Rest Classification
- Logistic Regression

### 6. Model Evaluation

Baseline and augmented models are compared using:
- Micro F1-score
- Macro F1-score
- Precision
- Recall
- Classification Report

## 🤖 Models Used

| Model / Technique | Purpose |
|---|---|
| T5 Paraphraser | Text generation |
| WordNet | Synonym replacement |
| MiniLM | Semantic similarity |
| TF-IDF | Text feature extraction |
| Logistic Regression | Multi-label classification |

## 🌐 Interactive Interface

The project includes a Gradio interface called TextAugment AI.

It allows users to:
- Enter text comments.
- Generate paraphrases.
- View semantic similarity.
- Obtain content moderation predictions.

## 📂 Project Structure

```text
TextAugment-AI/
│
├── Copy_of_genai_2.ipynb
├── README.md
├── requirements.txt
├── data/
│
└── images/
```

## ▶️ How to Run

1. Clone or download the repository.
2. Open Google Colab.
3. Upload the notebook.
4. Install the required dependencies.
5. Load the dataset.
6. Execute the notebook cells sequentially.
7. Generate and filter paraphrases.
8. Review augmented samples.
9. Train and evaluate the classification models.
10. Launch the Gradio interface.

## 🔮 Future Enhancements

- Improve paraphrase generation quality.
- Explore advanced transformer-based classifiers.
- Improve moderation performance.
- Automate human review.
- Deploy the application as a web-based service.

## ⚠️ Disclaimer

This project is developed for educational and academic purposes. Automated content moderation predictions may contain errors and should not be treated as definitive judgments.

## 👩‍💻 Project Information

**Project Name:** TextAugment AI

**Domain:** Artificial Intelligence and Natural Language Processing

**Platform:** Google Colab

**Programming Language:** Python

---

⭐ Explore the notebook to understand the complete implementation.

**TextAugment AI – Generating Better Text, Supporting Safer Conversations!** 🤖
