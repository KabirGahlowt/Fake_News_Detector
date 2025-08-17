📰 Fake News Detection using Machine Learning

This project implements **Fake News Detection** using three machine learning models:  
- **Naive Bayes**  
- **Logistic Regression**  
- **Decision Tree**  

The models are trained on a dataset of news articles and classify each article as **Fake** or **True**.  
Performance is evaluated using **accuracy, precision, recall, F1-score**, and **confusion matrices**.

---

## 📂 Dataset
 
- `Fake.csv` → Fake news articles  
- `True.csv` → Genuine news articles  
- `Link` → https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset
Both are combined into a single dataset with an additional target column:
- `fake` → Fake News  
- `true` → True News  

---

## ⚙️ Features
- Preprocessing:
  - Lowercasing
  - Stopword removal
  - Punctuation removal
- Text vectorization with **CountVectorizer + TF-IDF**
- Trained with three ML classifiers
- Evaluation:
  - Accuracy score
  - Precision, Recall, F1-score
  - Confusion matrix (heatmaps)
- Graphical analysis using **Matplotlib & Seaborn**

---

## 🚀 Models Used
1. **Naive Bayes (MultinomialNB)**  
2. **Logistic Regression**  
3. **Decision Tree Classifier**

---

## 📊 Results
### Accuracy Comparison
- Logistic Regression → **~99%**  
- Naive Bayes → **~95%**  
- Decision Tree → **~90–93%**  

### Confusion Matrices
The project generates **heatmaps** for confusion matrices of all three models.  

### Metrics Visualization
Bar charts for:
- Accuracy
- Precision
- Recall
- F1-score



## 📦 Requirements
Install dependencies before running the project:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn nltk
