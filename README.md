# 📱 SMS Spam Detection using TensorFlow & Python

> Built and compared **3 deep learning architectures** to classify SMS messages as spam or ham.  
> Best model achieves **99.3% accuracy** using Google's Universal Sentence Encoder.

---

## 🎯 Project Overview

Spam messages are everywhere — and detecting them accurately is a classic NLP problem.  
In this project, I didn't just build *one* model. I built **three** — each more powerful than the last — and compared them head to head using real-world metrics.

| Model | Architecture | Accuracy | F1-Score |
|-------|-------------|----------|----------|
| Model 1 | Dense Embedding | ~97.1% | ~0.924 |
| Model 2 | Bidirectional LSTM | ~98.2% | ~0.950 |
| Model 3 | Transfer Learning (USE) | ~99.3% | ~0.982 |

---

## 🗂️ Project Structure

```
sms-spam-detection-tensorflow/
│
├── spam.csv                  # Dataset (5,574 SMS messages)
├── sms_spam_detection.ipynb  # Main Jupyter Notebook
├── requirements.txt          # All dependencies
└── README.md                 # You are here!
```

---

## 🧠 Models Built

### Model 1 — Dense Embedding
- Raw text → TextVectorization → Embedding → GlobalAveragePooling → Dense
- Learns word patterns **from scratch**
- Fast to train, solid baseline

### Model 2 — Bidirectional LSTM
- Reads the sentence **forward AND backward**
- Captures word order and context
- Significantly better recall than Model 1

### Model 3 — Transfer Learning (Universal Sentence Encoder)
- Uses **Google's pre-trained USE** (trained on billions of sentences)
- Frozen weights — only the classification head is trained
- Best accuracy, least training time 🏆

---

## 📊 Evaluation Metrics

All models evaluated on the same held-out test set (20% of data):

- **Accuracy** — Overall correct predictions
- **Precision** — Of all spam predicted, how many were actually spam?
- **Recall** — Of all actual spam, how many did we catch? *(most important!)*
- **F1-Score** — Harmonic mean of Precision & Recall

> ⚠️ **Why Recall matters most here?**  
> Missing a spam message (False Negative) is more dangerous than a false alarm.  
> A scam link in your inbox is worse than a legit email in spam folder.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.x | Core language |
| TensorFlow / Keras | Model building & training |
| TensorFlow Hub | Pre-trained USE model |
| Scikit-learn | Train/test split & metrics |
| Pandas | Data loading & manipulation |
| NumPy | Array operations |
| Matplotlib | Results visualization |

---

## 🚀 How to Run

**1. Clone the repository**
```bash
git clone https://github.com/yourusername/sms-spam-detection-tensorflow.git
cd sms-spam-detection-tensorflow
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Open the notebook**
```bash
jupyter notebook sms_spam_detection.ipynb
```

**4. Run all cells** — Models will train and results will be displayed automatically!

> 💡 **Tip:** For fastest results, run on **Google Colab** with GPU enabled.  
> Runtime → Change runtime type → GPU

---

## 📈 Results Visualization

The notebook includes a **line graph** comparing all 3 models across all 4 metrics — making it easy to see exactly where Transfer Learning pulls ahead.

---

## 📦 Dataset

- **Source:** [UCI SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)
- **Size:** 5,574 SMS messages
- **Split:** 80% Train / 20% Test
- **Classes:** `ham` (normal) and `spam`
- **Class distribution:** ~87% ham, ~13% spam

---

## 💡 Key Learnings

- `TextVectorization` — converting raw text to integer sequences
- `Embedding` layers — giving words actual semantic meaning
- `Bidirectional LSTM` — reading context from both directions
- `Transfer Learning` — leveraging Google's pre-trained knowledge
- Why **Recall > Accuracy** in imbalanced classification problems

---

## 🙋‍♂️ Author

**Vikky Kumar**  
Aspiring ML Engineer | Python & Deep Learning Enthusiast  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/your-profile)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat&logo=github)](https://github.com/yourusername)

---

## ⭐ If you found this useful...

Give the repo a **star** ⭐ — it helps others find it and means a lot!

---

*Built with 💻 and a lot of curiosity.*
