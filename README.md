# Sentiment Analysis & Dialogue Summarization

This project was developed as part of the **Data Science** course at *Università Politecnica delle Marche* (A.Y. 2024–2025).  
It explores two distinct but complementary tasks in **Natural Language Processing (NLP):**

- **Sentiment Analysis**: classification of IMDB movie reviews as positive or negative.  
- **Dialogue Summarization**: automatic generation of concise summaries from conversations using the SAMSum dataset.

---

## 📌 Project Overview

The project is organized into two parallel pipelines:

### 1. Sentiment Analysis
- **Dataset**: [IMDB Movie Reviews](https://ai.stanford.edu/~amaas/data/sentiment/) (50,000 reviews, balanced).  
- **Preprocessing**: HTML tag removal, cleaning of noisy characters, normalization.  
- **Representation**: Word2Vec embeddings (100 dimensions).  
- **Model**: Bidirectional LSTM with dropout and L2 regularization.  
- **Training**: up to 15 epochs with early stopping and learning rate scheduling.  
- **Evaluation**: Accuracy, Precision, Recall, F1-score, and confusion matrix.

### 2. Dialogue Summarization
- **Dataset**: [SAMSum](https://huggingface.co/datasets/samsum) (16k human-written dialogues with summaries).  
- **Preprocessing**: dataset already clean and structured.  
- **Model**: Transformer encoder–decoder (T5-small).  
- **Training**: 5 epochs, effective batch size 32, learning rate `2e-5`.  
- **Evaluation**: training/validation loss monitoring and qualitative tests using HuggingFace’s `summarization` pipeline.  

---

## 📊 Results

### Sentiment Analysis
- **Accuracy**: 84%  
- **Precision / Recall / F1**: balanced across positive and negative classes.  
- WordClouds highlighted distinctive terms between positive and negative reviews.  

### Dialogue Summarization
The T5-small model successfully generated short, coherent summaries.  

**Example:**

```text
Dialogue:
Laxmi Kant: what work you planning to give Tom?
Juli: I was hoping to send him on a business trip first.
Laxmi Kant: cool. is there any suitable work for him?
Juli: He did excellent in last quarter. I will assign new project once he is back.

Generated Summary:
Laxmi Kant is planning to send Tom on a business trip first. 
He did excellent last quarter and will be assigned a new project once he returns.
```
---
## 🚧 Limitations

- Sentiment Analysis: struggles with sarcasm and irony.

- Summarization: sometimes omits details in long or complex dialogues.

- Domain shift: models trained on one domain generalize less effectively to others.

---
## 👥 Authors

- Marco Barbarella

- Andrea Faccenda

- Luigi Pepe

Supervisors: Prof. Domenico Ursino, Prof. Christopher Buratti
