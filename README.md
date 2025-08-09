#  IMDB Sentiment Analysis

A machine learning project that classifies IMDB movie reviews as **Positive** or **Negative** using text preprocessing, TF-IDF, and multiple classifiers.

---

##  Dataset
- **Source:** [IMDB Dataset of 50K Movie Reviews](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)
- 50,000 labeled reviews (25K positive, 25K negative)

---

##  Tech Stack
- **Language:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn, NLTK, Matplotlib, Seaborn

---

##  How to Run
1. Clone this repository  
   ```bash
   git clone https://github.com/yourusername/IMDB-Sentiment-Analysis.git
   cd IMDB-Sentiment-Analysis
   ```
2. Install dependencies  
   ```bash
   pip install -r requirements.txt
   ```
3. Download the dataset from Kaggle and place `IMDB Dataset.csv` in the project folder  
4. Open the notebook and run all cells

---

##  Results
- Compared Logistic Regression, Naive Bayes, SVM, and Random Forest  
- **Best Accuracy:** ~ 89% (Logistic Regression)  
- Includes confusion matrix and classification report

---

##  Sample Prediction
```python
predict_sentiment("The movie was amazing, I loved every second!")
# Output: Positive
```

---

##  Acknowledgement
Dataset by [lakshmi25npathi on Kaggle](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)
