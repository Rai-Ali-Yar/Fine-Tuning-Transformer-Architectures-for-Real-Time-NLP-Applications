# Fine-Tuning-Transformer-Architectures-for-Real-Time-NLP-Applications


## 📘 Project Overview

This project focuses on fine-tuning **three distinct Transformer architectures** — Encoder-only, Decoder-only, and Encoder–Decoder — for real-time NLP tasks. Each model is applied to a different problem: **sentiment classification, code generation, and text summarization**.
A **Streamlit/Gradio interface** was also developed for real-time testing, and performance metrics were compared to evaluate the strengths of each architecture.

---

## 🧩 Architectures Implemented

### **1. Encoder-Only Model: BERT — Customer Feedback Classification**

**Task:** Predict whether customer feedback is *positive*, *negative*, or *neutral.*
**Dataset:** [Customer Feedback Dataset (Kaggle)](https://www.kaggle.com/datasets/vishweshsalodkar/customer-feedback-dataset?select=sentiment-analysis.csv)
**Approach:**

* Preprocessing and tokenization using Hugging Face `BERTTokenizer`
* Fine-tuned **BERT-base** for sentiment classification
* Evaluated using **Accuracy**, **F1-score**, and **Confusion Matrix**

**Deliverables:**
✅ Data preprocessing script
✅ Training and validation pipeline
✅ Evaluation metrics
✅ Example predictions

---

### **2. Decoder-Only Model: GPT-2 — Pseudo-code to Python Code Generation**

**Task:** Translate structured pseudo-code into executable Python code.
**Dataset:** [SPOC Dataset](https://github.com/sumith1896/spoc)
**Paper Reference:** [Pseudo-code Generation (Arxiv 1906.04908)](https://arxiv.org/pdf/1906.04908)
**Approach:**

* Data cleaning and alignment of pseudo-code to code pairs
* Fine-tuned **GPT-2** with causal LM objective
* Evaluated using **BLEU**, **CodeBLEU**, and **Human Evaluation**
* Integrated with **Gradio UI** for real-time testing

**Deliverables:**
✅ Preprocessing and tokenization scripts
✅ Fine-tuning code
✅ Evaluation metrics (BLEU, CodeBLEU)

---

### **3. Encoder–Decoder Model: T5 / BART — Text Summarization**

**Task:** Generate concise summaries from lengthy text passages.
**Dataset:** [CNN/DailyMail Dataset (Kaggle)](https://www.kaggle.com/datasets/gowrishankarp/newspaper-text-summarization-cnn-dailymail)
**Approach:**

* Preprocessing of article–summary pairs
* Fine-tuned **T5-base** and **BART-large** for abstractive summarization
* Evaluated using **ROUGE-1**, **ROUGE-2**, and **ROUGE-L**
* Qualitative comparison of generated vs reference summaries

**Deliverables:**
✅ Dataset preprocessing script
✅ Model fine-tuning notebook
✅ Evaluation metrics (ROUGE)
✅ Example summaries

---

## ⚙️ Technologies Used

| Category           | Tools/Libraries                           |
| ------------------ | ----------------------------------------- |
| Framework          | PyTorch, Hugging Face Transformers        |
| Data Processing    | Pandas, NumPy                             |
| Visualization      | Matplotlib, Seaborn                       |
| Deployment         | Streamlit / Gradio                        |
| Evaluation Metrics | scikit-learn, NLTK, ROUGE, BLEU, CodeBLEU |

---

## 📈 Evaluation Summary

| Model Type                    | Task                     | Main Metric     | Result                                    |
| ----------------------------- | ------------------------ | --------------- | ----------------------------------------- |
| **BERT (Encoder-only)**       | Sentiment Classification | Accuracy / F1   | High accuracy on feedback dataset         |
| **GPT-2 (Decoder-only)**      | Code Generation          | BLEU / CodeBLEU | Generated syntactically valid Python code |
| **T5/BART (Encoder–Decoder)** | Text Summarization       | ROUGE Scores    | Generated concise, coherent summaries     |

---

## 💡 Key Insights

* **BERT** excelled in short-text classification tasks.
* **GPT-2** effectively learned structure–code translation but required careful prompt tuning.
* **T5/BART** models produced strong abstractive summaries with minimal factual loss.
* Transformer architecture selection should depend on task type and data nature.

---

## 🌐 Deployment

A simple **Streamlit/Gradio interface** was built for:

* Real-time feedback classification
* Pseudo-code to Python generation
* News article summarization


